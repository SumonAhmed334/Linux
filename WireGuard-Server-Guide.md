# WireGuard VPN Server with WireGuard-UI — Installation, Configuration & Troubleshooting

> Built from the real setup on host **`test`** (Ubuntu, `ens18` = `103.7.248.6/28`, `wg0` = `172.16.1.1/24`) and the Tecmint WireGuard-UI tutorial.
> Replace the example values with your own where marked.

| Item | Value used in this guide |
|---|---|
| Server hostname | `test` |
| Public interface | `ens18` |
| Public IP | `103.7.248.6/28` |
| WireGuard interface | `wg0` |
| Tunnel subnet | `172.16.1.0/24` |
| Server tunnel IP | `172.16.1.1/24` |
| First client (MikroTik `SDNF-OLT-DIS-RTR-2`) | `172.16.1.2/32` |
| WireGuard port | `51820/udp` |
| WireGuard-UI | `v0.6.2` in `/opt/wireguard-ui`, port `5000/tcp` |

---

## Table of contents

1. [Architecture](#1-architecture)
2. [Base OS preparation](#2-base-os-preparation)
3. [Install WireGuard](#3-install-wireguard)
4. [Enable IP forwarding](#4-enable-ip-forwarding)
5. [Firewall (UFW) and NAT](#5-firewall-ufw-and-nat)
6. [Install WireGuard-UI](#6-install-wireguard-ui)
7. [Configure the server in WireGuard-UI](#7-configure-the-server-in-wireguard-ui)
8. [Bring up wg0 and enable on boot](#8-bring-up-wg0-and-enable-on-boot)
9. [Auto-apply UI changes (wgui.path / wgui.service)](#9-auto-apply-ui-changes-wguipath--wguiservice)
10. [Add clients](#10-add-clients)
11. [MikroTik (RouterOS v7) client](#11-mikrotik-routeros-v7-client)
12. [HTTPS for WireGuard-UI (Nginx + Let's Encrypt)](#12-https-for-wireguard-ui-nginx--lets-encrypt)
13. [Verification checklist](#13-verification-checklist)
14. [Troubleshooting](#14-troubleshooting)
15. [Lessons learned from this server](#15-lessons-learned-from-this-server)
16. [Command cheat sheet](#16-command-cheat-sheet)

---

## 1. Architecture

```
  Clients (laptop / phone / MikroTik)                 Server "test"
  ┌──────────────────────────┐   UDP 51820    ┌──────────────────────────────┐
  │ wg0  172.16.1.x/32       │ ─────────────► │ ens18  103.7.248.6           │
  │ Endpoint 103.7.248.6:51820│  encrypted     │ wg0    172.16.1.1/24         │
  └──────────────────────────┘                │ wireguard-ui  :5000 (→ nginx)│
                                              │ NAT: 172.16.1.0/24 → ens18   │
                                              └──────────────────────────────┘
```

* **WireGuard (kernel)** does the tunnel. **`wg-quick@wg0`** brings the interface up from `/etc/wireguard/wg0.conf`.
* **WireGuard-UI** only *writes* `/etc/wireguard/wg0.conf`. It does **not** reload the interface by itself — that is what `wgui.path` (section 9) is for.

---

## 2. Base OS preparation

```bash
# Users
passwd test
adduser sumon
usermod -aG sudo sumon

# Static IP (netplan)
vim /etc/netplan/50-cloud-init.yaml
netplan apply
ping -c3 8.8.8.8

# Updates & timezone
apt update && apt upgrade -y
timedatectl set-timezone Asia/Dhaka
timedatectl
```

Example netplan (adjust gateway/DNS):

```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses: [103.7.248.6/28]
      routes:
        - to: default
          via: 103.7.248.1        # <-- your real gateway
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

> Tip: use `netplan try` instead of `netplan apply` on a remote box — it rolls back automatically if you lose SSH.

---

## 3. Install WireGuard

```bash
apt install wireguard -y
modinfo wireguard | head -3     # kernel module present (kernel >= 5.6)
wg --version
```

---

## 4. Enable IP forwarding

Required if clients must reach anything **beyond** the server (internet or LAN behind it).

```bash
vim /etc/sysctl.conf
#   net.ipv4.ip_forward=1        <-- uncomment / add
sysctl -p
sysctl net.ipv4.ip_forward       # must print = 1
```

> `sysctl -w net.ipv4.ip_forward=1` only works until reboot. The line in `sysctl.conf` makes it permanent.

---

## 5. Firewall (UFW) and NAT

### 5.1 Find the public interface

```bash
ip route | grep default
# default via 103.7.248.x dev ens18 ...   → interface is ens18
```

### 5.2 Allow ports

```bash
ufw allow 22/tcp
ufw allow 51820/udp
ufw allow 5000/tcp      # remove later once Nginx/HTTPS is in place (section 12)
```

### 5.3 NAT (masquerade) in `/etc/ufw/before.rules`

Put this block **at the very top**, after the header comments and **before** `*filter`:

```
# NAT table rules for WireGuard
*nat
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -s 172.16.1.0/24 -o ens18 -j MASQUERADE
COMMIT
```

Common mistakes (these caused the repeated `vim before.rules` / `ufw reload` loop in the history):

* Block placed **after** `*filter` → UFW fails to load.
* Missing `COMMIT` → `ERROR: problem running ufw-init`.
* Subnet in the rule (`10.0.0.0/24` from the tutorial) does **not match** your real tunnel subnet (`172.16.1.0/24`).
* Interface `eth0` instead of `ens18`.

### 5.4 Allow forwarding through UFW

UFW drops forwarded traffic by default. Pick one:

```bash
# Option A – global
vim /etc/default/ufw
#   DEFAULT_FORWARD_POLICY="ACCEPT"

# Option B – tight, per-interface (recommended)
ufw route allow in on wg0 out on ens18
ufw route allow in on ens18 out on wg0
```

### 5.5 Apply and verify

```bash
ufw enable
ufw reload
ufw status verbose
iptables -t nat -L POSTROUTING -nv | grep 172.16.1
```

If `ufw reload` errors, check the exact line:

```bash
ufw --dry-run reload 2>&1 | tail
journalctl -u ufw --no-pager | tail -20
```

---

## 6. Install WireGuard-UI

```bash
mkdir -p /opt/wireguard-ui
cd /opt/wireguard-ui
wget https://github.com/ngoduykhanh/wireguard-ui/releases/download/v0.6.2/wireguard-ui-v0.6.2-linux-amd64.tar.gz
tar -xzf wireguard-ui-v0.6.2-linux-amd64.tar.gz
chmod +x wireguard-ui
```

Generate a session secret:

```bash
openssl rand -hex 32
```

`/etc/systemd/system/wireguard-ui.service`:

```ini
[Unit]
Description=WireGuard UI
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/wireguard-ui
Environment="BIND_ADDRESS=0.0.0.0:5000"          # change to 127.0.0.1:5000 after HTTPS
Environment="SESSION_SECRET=<output of openssl rand -hex 32>"
Environment="WGUI_USERNAME=admin"
Environment="WGUI_PASSWORD=<strong-password>"
ExecStart=/opt/wireguard-ui/wireguard-ui
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now wireguard-ui
systemctl status wireguard-ui --no-pager
ss -ltnp | grep 5000
```

* Data (users, clients, server settings) is stored in `/opt/wireguard-ui/db/` — **back this folder up**.
* `WGUI_USERNAME/WGUI_PASSWORD` only seed the first login; afterwards change the password in the UI.
* Default login if not set: `admin / admin` — change it immediately.

Open: `http://103.7.248.6:5000`

---

## 7. Configure the server in WireGuard-UI

**WireGuard Server** page:

| Field | Value |
|---|---|
| Server Interface Addresses | `172.16.1.1/24` (the **tunnel** IP — never the public IP) |
| Listen Port | `51820` |
| Post Up Script | see below |
| Post Down Script | see below |

> Note: the tutorial says "set the Interface Name to 10.0.0.1/24" — that is a wording error. It is the **interface address**.

Post Up:

```bash
iptables -A FORWARD -i wg0 -j ACCEPT; iptables -A FORWARD -o wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -s 172.16.1.0/24 -o ens18 -j MASQUERADE
```

Post Down:

```bash
iptables -D FORWARD -i wg0 -j ACCEPT; iptables -D FORWARD -o wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -s 172.16.1.0/24 -o ens18 -j MASQUERADE
```

> You already have MASQUERADE in UFW `before.rules`. Having it in both places is harmless but duplicates the rule — keep **one** source of truth if you prefer clean `iptables` output.

**Global Settings** page:

| Field | Value |
|---|---|
| Endpoint Address | `103.7.248.6` (public IP or DNS name) |
| DNS Servers | e.g. `1.1.1.1` (only matters for full-tunnel clients) |
| MTU | `1420` (lower to `1380`/`1280` if PPPoE / slow pages) |
| Persistent Keepalive | `25` |
| Config File Path | `/etc/wireguard/wg0.conf` |

Click **Apply Config** → this writes `/etc/wireguard/wg0.conf`.

Check what was written:

```bash
cat /etc/wireguard/wg0.conf
grep -E '^Address|^ListenPort|AllowedIPs' /etc/wireguard/wg0.conf
```

---

## 8. Bring up wg0 and enable on boot

```bash
wg-quick up wg0                 # first time
systemctl enable wg-quick@wg0
```

From then on **always** manage it via systemd (mixing `wg-quick up` and `systemctl` confuses state):

```bash
systemctl restart wg-quick@wg0
systemctl status wg-quick@wg0 --no-pager
```

If the interface was started manually with `wg-quick up`, systemd shows it as failed ("wg0 already exists"). Fix:

```bash
wg-quick down wg0 && systemctl start wg-quick@wg0
systemctl is-active wg-quick@wg0
```

Check:

```bash
ip -br a show wg0              # wg0  UNKNOWN  172.16.1.1/24
ss -ulnp | grep 51820          # listening
wg show
```

---

## 9. Auto-apply UI changes (wgui.path / wgui.service)

WireGuard-UI only edits the file; this watcher reloads WireGuard when the file changes.

`/etc/systemd/system/wgui.service`:

```ini
[Unit]
Description=Reload WireGuard config
After=network.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'wg syncconf wg0 <(wg-quick strip wg0)'
```

`/etc/systemd/system/wgui.path`:

```ini
[Unit]
Description=Watch wg0.conf for changes

[Path]
PathModified=/etc/wireguard/wg0.conf

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now wgui.path
systemctl status wgui.path --no-pager
```

Test: add a dummy client in the UI → **Apply Config** → `journalctl -u wgui.service -n 5` shows a run, and `wg show` shows the new peer.

### ⚠️ Important limitation of `wg syncconf`

`wg syncconf` only syncs **keys, peers, AllowedIPs, ListenPort**. It does **not** change:

* `Address` (interface IP)
* `MTU`, `DNS`
* `PostUp` / `PostDown`

If you change any of those in the UI you must do a full restart:

```bash
systemctl restart wg-quick@wg0
```

This is exactly why `wg0` ended up holding `10.10.10.2/24` and `103.7.248.6/32` even after the config was fixed — the old addresses were never removed by `syncconf`.

Optional: make the watcher do a full restart instead (brief drop for all peers on every change):

```ini
ExecStart=/usr/bin/systemctl restart wg-quick@wg0.service
```

---

## 10. Add clients

UI → **Clients** → **New Client**:

| Field | Value |
|---|---|
| Name | e.g. `sdnf`, `laptop-sumon` |
| IP Allocation | Auto → `172.16.1.2/32` |
| Allowed IPs (client side) | `172.16.1.0/24` for **split tunnel** (only VPN network) · `0.0.0.0/0, ::/0` for **full tunnel** (all traffic) |
| Extra Allowed IPs (server side) | LAN behind the client, e.g. `192.168.88.0/24` (site-to-site) |
| Use server DNS | only for full-tunnel |

Submit → **Apply Config**.

Delivery:

* **Phone:** WireGuard app → `+` → *Scan from QR code*.
* **PC:** download `.conf` → WireGuard app → *Import tunnel(s) from file* → *Activate*.
* **Linux client:** copy to `/etc/wireguard/wg0.conf` → `systemctl enable --now wg-quick@wg0`.

> **Allowed IPs meaning:** on the **client** it decides *what to send into the tunnel*; on the **server** (peer entry) it decides *which source IPs are accepted from that peer and which destinations are routed to it*.

---

## 11. MikroTik (RouterOS v7) client

Take the values from the downloaded client profile (`.conf`):

```
[Interface]
PrivateKey = <CLIENT_PRIVATE_KEY>
Address    = 172.16.1.2/32

[Peer]
PublicKey    = <SERVER_PUBLIC_KEY>
PresharedKey = <PSK>             # if WireGuard-UI generated one
AllowedIPs   = 172.16.1.0/24
Endpoint     = 103.7.248.6:51820
PersistentKeepalive = 25
```

On the MikroTik:

```routeros
/interface wireguard
add name=wg0 private-key="<CLIENT_PRIVATE_KEY>" listen-port=13231 mtu=1420

/interface wireguard peers
add interface=wg0 public-key="<SERVER_PUBLIC_KEY>" preshared-key="<PSK>" \
    endpoint-address=103.7.248.6 endpoint-port=51820 \
    allowed-address=172.16.1.0/24 persistent-keepalive=25s

/ip address
add address=172.16.1.2/24 interface=wg0
```

Key points:

* `private-key` on the MikroTik = **client** private key from the profile (MikroTik's public key must then equal the client public key shown in the UI). Verify: `/interface wireguard print` → compare `public-key` with UI.
* `endpoint-port` = **server** port `51820`. `listen-port` = local MikroTik port (any).
* Use `/24` on the MikroTik address so `172.16.1.0/24` is a connected route (or add `/ip route add dst-address=172.16.1.0/24 gateway=wg0`).
* Allow WireGuard in the MikroTik firewall if `input` is restrictive.

Verify on MikroTik:

```routeros
/interface wireguard peers print detail     # last-handshake, rx/tx
/ping 172.16.1.1 count=5
```

### Adding more MikroTik routers

1. UI → New Client (e.g. `router-2` → `172.16.1.3/32`) → Apply Config.
2. Download profile → enter on the router as above, with its own private key.
3. `wg show` on the server → new peer with a recent handshake.

---

## 12. HTTPS for WireGuard-UI (Nginx + Let's Encrypt)

1. DNS `A` record: `vpn.yourdomain.com → 103.7.248.6`.
2. Install:

   ```bash
   apt install nginx certbot python3-certbot-nginx -y
   ufw allow 80/tcp
   ufw allow 443/tcp
   ```

3. `/etc/nginx/sites-available/wireguard-ui` (start with HTTP only, let certbot add TLS):

   ```nginx
   server {
       listen 80;
       listen [::]:80;
       server_name vpn.yourdomain.com;

       location / {
           proxy_pass http://127.0.0.1:5000;
           proxy_http_version 1.1;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```

   > The tutorial's version references certificate files **before** they exist, so `nginx -t` fails. Start with port 80 only, run certbot, and it will add the 443 block for you.

4. Enable and get the certificate:

   ```bash
   ln -s /etc/nginx/sites-available/wireguard-ui /etc/nginx/sites-enabled/
   nginx -t && systemctl reload nginx
   certbot --nginx -d vpn.yourdomain.com --redirect
   systemctl status certbot.timer
   certbot renew --dry-run
   ```

5. Lock WireGuard-UI to localhost:

   ```bash
   sed -i 's|BIND_ADDRESS=0.0.0.0:5000|BIND_ADDRESS=127.0.0.1:5000|' /etc/systemd/system/wireguard-ui.service
   systemctl daemon-reload && systemctl restart wireguard-ui
   ss -ltnp | grep 5000          # must show 127.0.0.1:5000
   ufw delete allow 5000/tcp
   ufw reload
   ```

6. Browse `https://vpn.yourdomain.com`.

---

## 13. Verification checklist

| # | Check | Command | Expected |
|---|---|---|---|
| 1 | Forwarding on | `sysctl net.ipv4.ip_forward` | `= 1` |
| 2 | UFW rules | `ufw status verbose` | 22, 51820/udp, 443 allowed |
| 3 | NAT rule | `iptables -t nat -L POSTROUTING -nv` | MASQUERADE 172.16.1.0/24 → ens18 |
| 4 | UI running | `systemctl is-active wireguard-ui` | `active` |
| 5 | wg0 service | `systemctl is-active wg-quick@wg0` | `active` |
| 6 | Enabled at boot | `systemctl is-enabled wg-quick@wg0 wgui.path` | `enabled` ×2 |
| 7 | Correct IP | `ip -br a show wg0` | **only** `172.16.1.1/24` |
| 8 | Listening | `ss -ulnp \| grep 51820` | `0.0.0.0:51820` |
| 9 | Peers & handshake | `wg show` | `latest handshake: … seconds ago` |
| 10 | Tunnel ping | `ping -c3 172.16.1.2` | replies |
| 11 | Survives reboot | `reboot`, then repeat 5–10 | all good |

---

## 14. Troubleshooting

Work **top-down**: packets arriving? → handshake? → addressing/routing? → forwarding/NAT?

### 14.1 Quick diagnostic block

```bash
systemctl status wg-quick@wg0 wireguard-ui wgui.path --no-pager
ip -br a
ip route
wg show
ss -ulnp | grep 51820
ufw status | grep 51820
cat /etc/wireguard/wg0.conf
journalctl -xeu wg-quick@wg0.service --no-pager | tail -40
```

### 14.2 Are packets reaching the server?

```bash
tcpdump -ni ens18 udp port 51820
```

| Result | Meaning | Action |
|---|---|---|
| Nothing at all | Packets not arriving | Client endpoint IP/port wrong · upstream firewall/ISP ACL · client not sending (MikroTik peer disabled, wrong endpoint) |
| Incoming only, no reply | Server silently drops | **Public key mismatch** (WireGuard never replies to unknown keys) · UFW blocking · wg0 down |
| In + out, but no handshake on client | Reply lost | NAT/firewall on client side · asymmetric routing on server |
| Handshake OK | Transport fine | Go to 14.4 |

Generate a test packet from outside: `echo test | nc -u -w1 103.7.248.6 51820` (it won't handshake, but it should show in `tcpdump`).

### 14.3 No handshake — key problems

```bash
wg show wg0 public-key                            # server public key
grep -A6 '^\[Peer\]' /etc/wireguard/wg0.conf      # peer keys the server expects
```

Rules:

* Client's `[Peer] PublicKey` = **server public key**.
* Server's `[Peer] PublicKey` for that client = **public key derived from the client's private key**.
* PresharedKey must be identical on both sides (or absent on both).

Derive a public key from a private key to compare:

```bash
echo '<CLIENT_PRIVATE_KEY>' | wg pubkey
```

Emergency fix of a wrong peer key in the file (then reload):

```bash
sed -i 's|^PublicKey = OLDKEY=|PublicKey = NEWKEY=|' /etc/wireguard/wg0.conf
wg syncconf wg0 <(wg-quick strip wg0)
```

> Prefer fixing it **in the UI** — manual edits get overwritten the next time someone clicks *Apply Config*.

### 14.4 Handshake OK but no ping

```bash
ip -br a show wg0        # correct tunnel IP? any extra/stale addresses?
wg show                  # allowed ips for the peer include its tunnel IP?
ip route | grep wg0      # 172.16.1.0/24 dev wg0
```

* **Wrong/extra address on wg0** (e.g. `10.10.10.2/24`, or the public IP `103.7.248.6/32`):

  ```bash
  systemctl restart wg-quick@wg0      # clean way, reapplies Address from file
  # or manually:
  ip addr del 10.10.10.2/24 dev wg0
  ip addr del 103.7.248.6/32 dev wg0
  ```

  Putting the public IP on `wg0` breaks routing to the server itself — never do it.

* **Client tunnel IP not in server-side AllowedIPs** → WireGuard drops the packet ("allowed ips" in `wg show` must include `172.16.1.2/32`).
* **Client AllowedIPs doesn't include server subnet** → client never sends into the tunnel.
* **Firewall on the client** (MikroTik input chain, Windows firewall) blocking ICMP.

### 14.5 Tunnel works but no internet / LAN beyond server

```bash
sysctl net.ipv4.ip_forward
iptables -t nat -L POSTROUTING -nv          # packet counters increase?
iptables -L FORWARD -nv
grep DEFAULT_FORWARD_POLICY /etc/default/ufw
tcpdump -ni ens18 host 8.8.8.8              # while client pings 8.8.8.8
```

* Source still `172.16.1.x` on `ens18` → NAT rule missing / wrong subnet / wrong interface.
* No packets on `ens18` at all → FORWARD chain drops (section 5.4).
* Ping by IP works, by name doesn't → DNS in client profile.
* Pages hang, small pings work → **MTU**; set `1380` or `1280` on both sides.

### 14.6 `wg-quick@wg0` fails to start

```bash
journalctl -xeu wg-quick@wg0.service --no-pager | tail -40
```

| Error | Cause | Fix |
|---|---|---|
| `wg0 already exists` | Started manually by `wg-quick up` | `wg-quick down wg0 && systemctl start wg-quick@wg0` |
| `RTNETLINK answers: File exists` | Duplicate address/route | Remove the conflicting address/route, restart |
| `Address already in use` (port) | Another wg interface/process on 51820 | `ss -ulnp \| grep 51820` |
| `Line unrecognized` | Typo in `wg0.conf` | Fix in UI and re-apply |
| PostUp command error | Bad iptables syntax / wrong interface | Test the command by hand |

### 14.7 UI changes not applied

```bash
systemctl status wgui.path --no-pager
journalctl -u wgui.service -n 20 --no-pager
stat /etc/wireguard/wg0.conf               # mtime updates on Apply?
```

* `wgui.path` not enabled → `systemctl enable --now wgui.path`.
* You changed Address/MTU/PostUp → needs `systemctl restart wg-quick@wg0` (see section 9).
* Watch out for stray characters when typing commands — e.g. `wg syncconf wg0 <(wg-quick strip wg0)~` or `systemctl ... --no-pager~` (trailing `~` from vim) will fail.

### 14.8 WireGuard-UI won't open

```bash
systemctl status wireguard-ui --no-pager
journalctl -u wireguard-ui -n 50 --no-pager
ss -ltnp | grep 5000
ps aux | grep '[w]ireguard-ui'
tr '\0' ' ' < /proc/$(pgrep -f wireguard-ui)/cmdline; echo
```

* Bound to `127.0.0.1` → only reachable via Nginx (expected after section 12).
* Port 5000 not allowed in UFW (before HTTPS).
* `db/` permissions or missing working directory.

### 14.9 Live monitoring

```bash
watch -n 2 wg show
wg show wg0 latest-handshakes
wg show wg0 transfer
```

A healthy peer with keepalive shows a handshake at most ~2 minutes old.

---

## 15. Lessons learned from this server

1. **Interface address = tunnel IP only.** wg0 at one point held `10.10.10.2/24` and `103.7.248.6/32`; it was fixed to `172.16.1.1/24`.
2. **`wg syncconf` ≠ restart.** It never removes old addresses; use `systemctl restart wg-quick@wg0` after Address changes.
3. **Wrong peer public key = silent drop.** `tcpdump` showed incoming packets but no replies until the peer key was corrected.
4. **Don't mix `wg-quick up` with `systemctl`.** Use systemd only after the first test.
5. **UFW `before.rules`:** NAT block before `*filter`, ends with `COMMIT`, correct subnet and interface.
6. **Add `wgui.path`** so the UI's *Apply Config* takes effect automatically.
7. **Always test with a reboot** — confirms `wg-quick@wg0`, `wireguard-ui`, `wgui.path` and sysctl all persist.

---

## 16. Command cheat sheet

```bash
# Status
wg show
ip -br a show wg0
systemctl status wg-quick@wg0 wireguard-ui wgui.path --no-pager

# Reload peers only (no drop)
wg syncconf wg0 <(wg-quick strip wg0)

# Full restart (address/MTU/PostUp changes)
systemctl restart wg-quick@wg0

# Packet capture
tcpdump -ni ens18 udp port 51820
tcpdump -ni wg0

# Keys
wg genkey | tee priv.key | wg pubkey > pub.key
wg show wg0 public-key
echo '<PRIVATE_KEY>' | wg pubkey

# Logs
journalctl -xeu wg-quick@wg0 --no-pager | tail -40
journalctl -u wireguard-ui -n 50 --no-pager
journalctl -u wgui.service -n 20 --no-pager

# Firewall / NAT
ufw status verbose
iptables -t nat -L POSTROUTING -nv
iptables -L FORWARD -nv

# Backup
tar czf wg-backup-$(date +%F).tgz /etc/wireguard /opt/wireguard-ui/db /etc/systemd/system/wireguard-ui.service /etc/systemd/system/wgui.*
```
