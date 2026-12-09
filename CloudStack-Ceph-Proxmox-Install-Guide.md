# CloudStack + Ceph on 3 Proxmox VMs — Complete Installation Guide

Target: 3 identical HCI nodes (csnode1-3). Each VM runs: CloudStack Management + MariaDB Galera + KVM agent + Ceph (MON/MGR/OSD).
OS: Ubuntu 22.04 LTS on every VM. CloudStack 4.20 (LTS). Ceph Squid via cephadm.

---

## 0. Read this first (important design notes)

1. **Nested virtualization.** CloudStack's KVM runs inside a Proxmox VM, so the Proxmox host must expose VT-x/AMD-V to the VM (CPU type `host`). Guest VMs inside CloudStack will be slower than bare metal. This is fine for lab/PoC; not for production.
2. **"Virtual router" / virtual NICs.** Two different things:
   - Proxmox side: the "virtual NICs" are `virtio` NICs attached to VLAN-aware Linux bridges (section 1). A router VM (VyOS) is only needed if you want inter-VLAN routing/gateway inside Proxmox (optional, section 1.4).
   - CloudStack side: the CloudStack *Virtual Router* is a system VM that CloudStack creates automatically for guest networks. You do not install it manually.
3. **Bonding inside VMs.** LACP (802.3ad) will NOT work from a VM to a Linux bridge (no LACP partner). Use `active-backup` inside the VM. Redundancy comes from attaching nic1/nic2 to bridges on different physical uplinks. Real throughput is limited by the physical 10G port, not the vNIC.
4. **No HAProxy for the VIPs in this guide.** CloudStack (8080, 8250) and MariaDB (3306) listen on 0.0.0.0, so HAProxy cannot bind the same ports on the VIP on the same host. Keepalived alone moves the VIP to a healthy node; this is simpler and works. (If you want HAProxy later, run it on separate ports/VMs.)
5. **Diagram corrections I applied:**
   - System VMs (SSVM/CPVM) get IPs from the *management* subnet (192.168.102.x), so pod range = `192.168.102.200-239` (the diagram shows 192.168.103.x there).
   - NFS-Ganesha VIP = `192.168.102.55` (as in the VIP box). VLAN 40 (192.168.105.0/24) stays reserved/unused for now.
   - RBD primary storage is accessed directly by KVM hosts over Ceph public (VLAN 30, 192.168.104.x).

### IP / VLAN plan

| Item | VLAN | Subnet | csnode1 | csnode2 | csnode3 |
|---|---|---|---|---|---|
| Management / API / DB | 10 | 192.168.102.0/24 | .60 | .61 | .62 |
| Public (VM public/VR/SSVM) | 20 | 192.168.103.0/24 | (CloudStack manages) | | |
| Ceph public | 30 | 192.168.104.0/24 | .60 | .61 | .62 |
| Storage (reserved) | 40 | 192.168.105.0/24 | .60 | .61 | .62 |
| Ceph cluster | 50 | 192.168.106.0/24 | .60 | .61 | .62 |
| Guest VLANs | 1000-1999 | CloudStack-managed | | | |

VIPs: Mgmt/UI/API `192.168.102.50`, DB `192.168.102.51`, NFS secondary `192.168.102.55`.
Gateway for 102.0/24: `192.168.102.1` (change to yours).

---

## 1. Proxmox side

### 1.1 Check nested virtualization (on every Proxmox host)

```bash
# Intel
cat /sys/module/kvm_intel/parameters/nested     # want Y or 1
# AMD
cat /sys/module/kvm_amd/parameters/nested       # want 1
```
If not enabled (Intel example):
```bash
echo "options kvm-intel nested=Y" > /etc/modprobe.d/kvm-intel.conf
# reboot host or: modprobe -r kvm_intel && modprobe kvm_intel
```

### 1.2 Bridges (VLAN-aware, trunk to VMs)

Create four bridges so each pair of vNICs goes over a different physical uplink.
`/etc/network/interfaces` on each Proxmox host (adapt NIC names; keep your existing mgmt config):

```
auto vmbr1
iface vmbr1 inet manual
    bridge-ports enp65s0f0
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094

auto vmbr2
iface vmbr2 inet manual
    bridge-ports enp65s0f1
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094

auto vmbr3
iface vmbr3 inet manual
    bridge-ports enp66s0f0
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
    mtu 9000

auto vmbr4
iface vmbr4 inet manual
    bridge-ports enp66s0f1
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
    mtu 9000
```
Apply with `ifreload -a`. On the physical switch: trunk VLANs 10,20,30,40,50,1000-1999 on all four ports; MTU 9000 on the storage ports (vmbr3/vmbr4 uplinks).
If you have only two physical uplinks, use vmbr1/vmbr2 for nic1/nic2 and reuse vmbr1/vmbr2 for nic3/nic4 (keep MTU 9000 end-to-end then).

### 1.3 Create the 3 VMs

Download Ubuntu 22.04 server ISO to your ISO storage first. Run on the Proxmox node (repeat per node, change VMID/name; `<STORAGE>` = your VM storage, e.g. local-zfs):

```bash
VMID=201; NAME=csnode1; STORAGE=local-zfs
qm create $VMID --name $NAME --ostype l26 --machine q35 \
  --cpu host --sockets 1 --cores 16 --numa 1 \
  --memory 65536 --balloon 0 \
  --scsihw virtio-scsi-single \
  --scsi0 $STORAGE:150,iothread=1,discard=on,ssd=1 \
  --scsi1 $STORAGE:300,iothread=1,discard=on,ssd=1 \
  --scsi2 $STORAGE:300,iothread=1,discard=on,ssd=1 \
  --net0 virtio,bridge=vmbr1,firewall=0,queues=8 \
  --net1 virtio,bridge=vmbr2,firewall=0,queues=8 \
  --net2 virtio,bridge=vmbr3,firewall=0,queues=8,mtu=1 \
  --net3 virtio,bridge=vmbr4,firewall=0,queues=8,mtu=1 \
  --ide2 local:iso/ubuntu-22.04.5-live-server-amd64.iso,media=cdrom \
  --boot order='ide2;scsi0' --onboot 1 --agent enabled=1
qm start $VMID
```
Notes:
- `scsi0` = OS (150 GB). `scsi1`, `scsi2` = Ceph OSD disks (raw, never partition them).
- `mtu=1` makes the vNIC inherit the bridge MTU (9000 on vmbr3/4).
- `firewall=0` on all NICs: otherwise Proxmox's MAC filter breaks CloudStack bridged VMs and VRRP.
- Sizing (lab minimum): 16 vCPU / 64 GB RAM per VM. Below 48 GB RAM, Ceph + CloudStack + Galera will be tight.
- Ideally put the 3 VMs on 3 different Proxmox nodes (anti-affinity) and keep OSD disks on different physical disks.

Install Ubuntu: hostname `csnode1`, OpenSSH server, a single admin user. Do not bother with static IP in the installer; we set netplan next.

### 1.4 (Optional) Virtual router VM for inter-VLAN gateway

Only if you have no physical router/L3 switch for these VLANs. VyOS VM with a trunk NIC on vmbr1:

```
set interfaces ethernet eth0 vif 10  address 192.168.102.1/24
set interfaces ethernet eth0 vif 20  address 192.168.103.1/24
set interfaces ethernet eth0 vif 30  address 192.168.104.1/24
set interfaces ethernet eth1 address <upstream-IP>/24
set nat source rule 100 outbound-interface name eth1
set nat source rule 100 source address 192.168.0.0/16
set nat source rule 100 translation address masquerade
set protocols static route 0.0.0.0/0 next-hop <upstream-gw>
commit; save
```
Ceph cluster VLAN 50 and storage VLAN 40 stay non-routed (L2 only).

---

## 2. OS preparation (all 3 VMs)

### 2.1 Packages, time, hostnames

```bash
sudo -i
apt update && apt -y full-upgrade
apt -y install chrony vim curl wget gnupg lsb-release net-tools bridge-utils vlan ifenslave \
    qemu-guest-agent nfs-common cpu-checker lvm2 python3 podman    # podman for cephadm (or docker.io)
systemctl enable --now chrony qemu-guest-agent

hostnamectl set-hostname csnode1       # csnode2 / csnode3 on the others
cat >> /etc/hosts <<'EOF'
192.168.102.60 csnode1
192.168.102.61 csnode2
192.168.102.62 csnode3
192.168.104.60 csnode1-ceph
192.168.104.61 csnode2-ceph
192.168.104.62 csnode3-ceph
EOF
```
Time must be in sync on all nodes (Ceph and Galera break with skew): `chronyc sources`.

Check nested KVM works:
```bash
egrep -c '(vmx|svm)' /proc/cpuinfo   # > 0
kvm-ok                               # "KVM acceleration can be used"
```

### 2.2 Networking (netplan)

Find real NIC names: `ip -br link` (typically `ens18 ens19 ens20 ens21` or `enp6s18...`). Match order: net0, net1 = CloudStack pair; net2, net3 = storage pair.

`/etc/netplan/00-cloudstack.yaml` on csnode1 (change last octets .61/.62 for others):

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18: {}
    ens19: {}
    ens20: {mtu: 9000}
    ens21: {mtu: 9000}
  bonds:
    bond0:                       # CloudStack traffic (nic1+nic2)
      interfaces: [ens18, ens19]
      parameters:
        mode: active-backup
        primary: ens18
        mii-monitor-interval: 100
    bond1:                       # Ceph/storage traffic (nic3+nic4)
      interfaces: [ens20, ens21]
      mtu: 9000
      parameters:
        mode: active-backup
        primary: ens20
        mii-monitor-interval: 100
  vlans:
    bond0.10: {id: 10, link: bond0}
    bond1.30: {id: 30, link: bond1, mtu: 9000, addresses: [192.168.104.60/24]}
    bond1.40: {id: 40, link: bond1, mtu: 9000, addresses: [192.168.105.60/24]}
    bond1.50: {id: 50, link: bond1, mtu: 9000, addresses: [192.168.106.60/24]}
  bridges:
    cloudbr0:                    # management bridge
      interfaces: [bond0.10]
      addresses: [192.168.102.60/24]
      routes:
        - {to: default, via: 192.168.102.1}
      nameservers: {addresses: [192.168.102.1, 8.8.8.8]}
      parameters: {stp: false, forward-delay: 0}
    cloudbr1:                    # public + guest trunk (CloudStack adds VLAN sub-interfaces)
      interfaces: [bond0]
      parameters: {stp: false, forward-delay: 0}
```
```bash
chmod 600 /etc/netplan/*.yaml
netplan try        # accept if you still have SSH
# verify
ip -br a
ping -c2 -M do -s 8972 192.168.104.61     # jumbo frame test (after csnode2 is configured)
```
If you did the installer with a different netplan file, remove it so there is no conflict.

### 2.3 Root SSH between nodes (needed by cephadm)

```bash
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
systemctl restart ssh
ssh-keygen -t ed25519 -N '' -f /root/.ssh/id_ed25519      # on csnode1 only
```
(The Ceph key is copied in step 3.)

### 2.4 Kernel tuning (all nodes)

```bash
cat > /etc/sysctl.d/90-cs.conf <<'EOF'
net.ipv4.ip_nonlocal_bind = 1
net.ipv4.conf.all.arp_ignore = 0
vm.swappiness = 10
net.core.rmem_max = 134217728
net.core.wmem_max = 134217728
EOF
sysctl --system
swapoff -a; sed -i '/ swap /s/^/#/' /etc/fstab      # Ceph/DB nodes: no swap
```

---

## 3. Ceph cluster (cephadm)

### 3.1 Install (all 3 nodes)

```bash
apt -y install cephadm
cephadm add-repo --release squid
cephadm install ceph-common
cephadm version
```

### 3.2 Bootstrap (csnode1 only)

```bash
cephadm bootstrap \
  --mon-ip 192.168.104.60 \
  --cluster-network 192.168.106.0/24 \
  --initial-dashboard-user admin \
  --initial-dashboard-password 'ChangeMe#2026' \
  --dashboard-password-noupdate
```
Dashboard: `https://192.168.102.60:8443` (reachable only if routed; otherwise via 192.168.104.60).

### 3.3 Add hosts

```bash
ssh-copy-id -f -i /etc/ceph/ceph.pub root@csnode2
ssh-copy-id -f -i /etc/ceph/ceph.pub root@csnode3
ceph orch host add csnode2 192.168.104.61 --labels _admin
ceph orch host add csnode3 192.168.104.62 --labels _admin

ceph config set mon public_network 192.168.104.0/24
ceph orch apply mon --placement="3 csnode1 csnode2 csnode3"
ceph orch apply mgr --placement="3 csnode1 csnode2 csnode3"
ceph orch host ls
```

### 3.4 OSDs

```bash
ceph orch device ls                       # scsi1/scsi2 (sdb, sdc) must show Available=Yes
ceph orch apply osd --all-available-devices
# Wait, then:
ceph -s            # expect 3 mon, 3 mgr, 6 osd, HEALTH_OK
ceph osd tree
```
If a VM disk is reported "not available" (leftover data): `ceph orch device zap csnode1 /dev/sdb --force`.
If devices are reported as HDD and you want SSD class: `ceph osd crush set-device-class ssd osd.N` (first `ceph osd crush rm-device-class osd.N`).

### 3.5 Pool for CloudStack primary storage (RBD)

```bash
ceph osd pool create cloudstack
ceph osd pool set cloudstack size 3
ceph osd pool set cloudstack min_size 2
ceph osd pool application enable cloudstack rbd
rbd pool init cloudstack

ceph auth get-or-create client.cloudstack \
  mon 'profile rbd' osd 'profile rbd pool=cloudstack' mgr 'profile rbd pool=cloudstack'
ceph auth get-key client.cloudstack ; echo     # save this: needed in CloudStack
```

### 3.6 CephFS + NFS-Ganesha for secondary storage

```bash
ceph fs volume create cephfs
ceph orch ls                                   # wait for mds to be running

ceph nfs cluster create cs-nfs "3 csnode1 csnode2 csnode3" --ingress --virtual_ip 192.168.102.55/24
ceph nfs export create cephfs --cluster-id cs-nfs --pseudo-path /secondary --fsname cephfs --path /
ceph nfs export ls cs-nfs
```
Test from any node:
```bash
mkdir -p /mnt/secondary
mount -t nfs 192.168.102.55:/secondary /mnt/secondary && touch /mnt/secondary/t && rm /mnt/secondary/t
```
Note: ingress for NFS is handled by cephadm's own HAProxy+Keepalived containers (ports 2049 front-end). The export must allow root (cephadm default squash is none; check with `ceph nfs export get cs-nfs /secondary`). Restrict to the management subnet later with a `clients` block.

---

## 4. MariaDB Galera (all 3 nodes)

### 4.1 Install

```bash
apt -y install mariadb-server galera-4 rsync
systemctl stop mariadb
```

### 4.2 Config — `/etc/mysql/mariadb.conf.d/60-cloudstack-galera.cnf`

```ini
[mysqld]
bind-address = 0.0.0.0
binlog_format = ROW
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2
innodb_rollback_on_timeout = 1
innodb_lock_wait_timeout = 600
innodb_buffer_pool_size = 4G
max_connections = 1000
log-bin = mysql-bin
server-id = 1                       # 2 and 3 on the others (unique)

wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name = cs-galera
wsrep_cluster_address = gcomm://192.168.102.60,192.168.102.61,192.168.102.62
wsrep_node_address = 192.168.102.60          # per node
wsrep_node_name = csnode1                    # per node
wsrep_sst_method = rsync
```

### 4.3 Bootstrap

```bash
# csnode1 only
galera_new_cluster
# csnode2, then csnode3
systemctl start mariadb
# verify (any node)
mysql -e "show status like 'wsrep_cluster_size'"        # 3
mysql -e "show status like 'wsrep_local_state_comment'" # Synced
```
Secure + create root remote access for CloudStack setup:
```bash
mysql_secure_installation
mysql -uroot -e "CREATE USER 'root'@'192.168.102.%' IDENTIFIED BY 'RootDBpass'; \
  GRANT ALL ON *.* TO 'root'@'192.168.102.%' WITH GRANT OPTION; FLUSH PRIVILEGES;"
```
(Run once on any node; Galera replicates it.)

### 4.4 Keepalived for DB VIP 192.168.102.51 (single writer)

```bash
apt -y install keepalived
cat > /usr/local/bin/chk_galera.sh <<'EOF'
#!/bin/bash
S=$(mysql -N -e "show status like 'wsrep_local_state'" 2>/dev/null | awk '{print $2}')
[ "$S" = "4" ] && exit 0 || exit 1
EOF
chmod +x /usr/local/bin/chk_galera.sh
```
`/etc/keepalived/keepalived.conf` (csnode1; use state BACKUP + priority 100 / 90 on node2/3, change `unicast_src_ip` per node):

```
global_defs { script_user root
              enable_script_security }
vrrp_script chk_galera { script "/usr/local/bin/chk_galera.sh"
                         interval 3
                         fall 2
                         rise 2 }
vrrp_instance VI_DB {
    state BACKUP
    interface cloudbr0
    virtual_router_id 51
    priority 150
    advert_int 1
    nopreempt
    authentication { auth_type PASS
                     auth_pass dbvip51 }
    unicast_src_ip 192.168.102.60
    unicast_peer { 192.168.102.61
                   192.168.102.62 }
    virtual_ipaddress { 192.168.102.51/24 dev cloudbr0 }
    track_script { chk_galera }
}
```
```bash
systemctl enable --now keepalived
ip a show cloudbr0 | grep 192.168.102.51      # on csnode1
```
The `nopreempt` prevents DB writer flapping.

---

## 5. CloudStack management servers (all 3 nodes)

### 5.1 Repo + packages

```bash
mkdir -p /etc/apt/keyrings
wget -qO- http://download.cloudstack.org/release.asc | gpg --dearmor > /etc/apt/keyrings/cloudstack.gpg
echo "deb [signed-by=/etc/apt/keyrings/cloudstack.gpg] http://download.cloudstack.org/ubuntu jammy 4.20" \
  > /etc/apt/sources.list.d/cloudstack.list
apt update
apt -y install cloudstack-management cloudstack-usage cloudstack-agent \
               qemu-kvm libvirt-daemon-system libvirt-clients qemu-block-extra
systemctl disable --now cloudstack-management cloudstack-usage cloudstack-agent 2>/dev/null
```
(Check https://download.cloudstack.org/ubuntu/dists/jammy/ for the newest 4.20.x / 4.21 branch name before installing.)

### 5.2 Mgmt VIP 192.168.102.50 (Keepalived, all nodes)

Append to `/etc/keepalived/keepalived.conf`:

```
vrrp_script chk_cs { script "/usr/bin/curl -sf -o /dev/null http://127.0.0.1:8080/client/"
                     interval 5
                     fall 3
                     rise 2 }
vrrp_instance VI_MGMT {
    state BACKUP
    interface cloudbr0
    virtual_router_id 50
    priority 150               # node2=100 node3=90
    advert_int 1
    authentication { auth_type PASS
                     auth_pass mgmt50 }
    unicast_src_ip 192.168.102.60
    unicast_peer { 192.168.102.61
                   192.168.102.62 }
    virtual_ipaddress { 192.168.102.50/24 dev cloudbr0 }
    track_script { chk_cs }
}
```
`systemctl restart keepalived`. (The VIP stays on the highest priority node until CloudStack comes up in step 5.4, then check script passes. Until then, add `fall`-tolerant behaviour by temporarily commenting `track_script` if the VIP flaps during initial setup.)

### 5.3 Initialise database (csnode1 only)

```bash
cloudstack-setup-databases cloud:CloudDBpass@192.168.102.51 \
    --deploy-as=root:RootDBpass -i 192.168.102.60
```
Copy the encryption key so every management server can decrypt DB passwords:
```bash
scp /etc/cloudstack/management/key root@csnode2:/etc/cloudstack/management/key
scp /etc/cloudstack/management/key root@csnode3:/etc/cloudstack/management/key
```
On csnode1 now:
```bash
cloudstack-setup-management
tail -f /var/log/cloudstack/management/management-server.log     # wait for startup
```
On csnode2 and csnode3 (no `--deploy-as`; the DB already exists):
```bash
cloudstack-setup-databases cloud:CloudDBpass@192.168.102.51 -i 192.168.102.61     # .62 on node3
cloudstack-setup-management
```
Verify the cluster: UI → Infrastructure → Management Servers should list 3 nodes. Then `systemctl enable cloudstack-management`.

### 5.4 First login

`http://192.168.102.50:8080/client` — user `admin`, password `password` (change immediately).
Set global settings (Global Settings → search):
- `host` = `192.168.102.50`  (agents and SSVM will connect to the VIP)
- `secstorage.allowed.internal.sites` = `192.168.102.0/24`
Restart management on all three nodes after changing `host`.

### 5.5 System VM template (into secondary storage)

Mount secondary storage and seed the template (get the exact 4.20 KVM template URL from https://download.cloudstack.org/systemvm/4.20/):
```bash
mount -t nfs 192.168.102.55:/secondary /mnt/secondary
/usr/share/cloudstack-common/scripts/storage/secondary/cloud-install-sys-tmplt \
    -m /mnt/secondary -h kvm -F \
    -u https://download.cloudstack.org/systemvm/4.20/<systemvmtemplate-kvm-file>.qcow2.bz2
umount /mnt/secondary
```
If you skip this, the zone wizard will try to download it from the internet instead (both mgmt and SSVM need internet access).

---

## 6. KVM agent preparation (all 3 nodes)

### 6.1 libvirt for CloudStack

```bash
sed -i 's/^#\?listen_tls.*/listen_tls = 0/;s/^#\?listen_tcp.*/listen_tcp = 1/;s/^#\?tcp_port.*/tcp_port = "16509"/;s/^#\?auth_tcp.*/auth_tcp = "none"/;s/^#\?mdns_adv.*/mdns_adv = 0/' /etc/libvirt/libvirtd.conf
grep -q LIBVIRTD_ARGS /etc/default/libvirtd && sed -i 's/^#\?LIBVIRTD_ARGS.*/LIBVIRTD_ARGS="--listen"/' /etc/default/libvirtd || echo 'LIBVIRTD_ARGS="--listen"' >> /etc/default/libvirtd

systemctl mask libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd-tls.socket libvirtd-tcp.socket
echo 'vnc_listen = "0.0.0.0"' >> /etc/libvirt/qemu.conf
systemctl restart libvirtd

# AppArmor: let libvirt manage VMs
ln -sf /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable/ 2>/dev/null
ln -sf /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper /etc/apparmor.d/disable/ 2>/dev/null
apparmor_parser -R /etc/apparmor.d/usr.sbin.libvirtd 2>/dev/null
apparmor_parser -R /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper 2>/dev/null
```
Test: `virsh -c qemu+tcp://127.0.0.1/system list` and `virsh pool-list`.
Test RBD support: `qemu-img --help | grep -i rbd` should list `rbd`.

### 6.2 Agent properties

`/etc/cloudstack/agent/agent.properties`:
```
host=192.168.102.50
guest.network.device=cloudbr1
private.network.device=cloudbr0
public.network.device=cloudbr1
```
Do not start the agent yet — the UI "Add Host" step configures and starts it. (You can `systemctl enable cloudstack-agent`.)

Quick check that each host can reach Ceph: `ceph -s` (works because ceph-common + admin keyring are present) and that `192.168.104.x` is reachable on every node.

---

## 7. Create the zone (UI wizard — Advanced zone)

Infrastructure → Zones → Add Zone → **Advanced**.

1. **Zone:** name `zone1`, DNS1 `8.8.8.8`, internal DNS `192.168.102.1`, Hypervisor **KVM**, Guest CIDR `10.1.1.0/24`.
2. **Physical network + traffic types (single physical network `Physical Network 1`):**
   - Management → traffic label `cloudbr0`
   - Public → traffic label `cloudbr1`
   - Guest → traffic label `cloudbr1`, isolation **VLAN**
   - (Storage network: skip — Ceph is reached directly by hosts; NFS goes through management.)
3. **Public traffic IP range:** gateway `192.168.103.1`, netmask `255.255.255.0`, **VLAN 20**, range `192.168.103.100–192.168.103.199`.
4. **Pod:** name `pod1`, gateway `192.168.102.1`, netmask `255.255.255.0`, reserved system IPs `192.168.102.200–192.168.102.239`.
5. **Guest VLAN range:** `1000–1999`.
6. **Cluster:** name `cluster1`, hypervisor KVM.
7. **Host (add csnode1; others later):** IP `192.168.102.60`, user `root`, password (temporary root password or enable SSH key auth), tags blank.
   - Requires `PermitRootLogin yes` (or password auth for root) during the add; revert afterwards.
8. **Primary storage:**
   - Name `ceph-rbd`, scope **Zone** (or Cluster), protocol **RBD**
   - RADOS Monitor: `192.168.104.60`
   - RADOS Pool: `cloudstack`
   - RADOS User: `cloudstack`
   - RADOS Secret: *(output of `ceph auth get-key client.cloudstack`)*
9. **Secondary storage:** provider **NFS**, server `192.168.102.55`, path `/secondary`.
10. Launch zone → enable. Watch `/var/log/cloudstack/management/management-server.log` and the system VMs (Infrastructure → System VMs: SSVM and CPVM must reach **Running** / agent state **Up**).

Add csnode2 and csnode3: Infrastructure → Hosts → Add Host (same cluster, IPs `.61`, `.62`).

### 7.1 Post-zone checks

```bash
# On a KVM host
virsh list --all                  # s-xx-VM and v-xx-VM running
virsh pool-list                   # RBD pool defined by CloudStack
ceph df ; rbd ls -p cloudstack
```
Register an ISO/template (e.g. an Ubuntu cloud image qcow2) and deploy a test instance; confirm an RBD image appears in `rbd ls -p cloudstack`.

---

## 8. Failover and acceptance tests

| Test | How | Expected |
|---|---|---|
| UI VIP failover | `systemctl stop keepalived` on VIP owner, or power off the VM | VIP `.50` moves, UI reachable in < 10 s, SSVM/CPVM agents reconnect |
| DB writer failover | stop MariaDB on the node holding `.51` | VIP `.51` moves (chk_galera fails), cluster size 2, CloudStack keeps working |
| Ceph one node down | power off csnode3 | `ceph -s` HEALTH_WARN, I/O continues (2/3 MON, size 3 min_size 2) |
| Two nodes down | power off 2 | Galera quorum lost, Ceph MON quorum lost, I/O stops — expected |
| Bond failover | `ip link set ens18 down` in a VM | traffic continues on ens19 |
| Jumbo frames | `ping -M do -s 8972 192.168.104.61` | replies |

Rolling maintenance (one node at a time): migrate/stop VMs from the node (CloudStack: Prepare for maintenance) → `ceph osd set noout` → patch/reboot → wait for Galera `Synced` and `HEALTH_OK` → `ceph osd unset noout` → next node.

---

## 9. Troubleshooting cheat sheet

- **Host won't add / agent disconnected:** `journalctl -u cloudstack-agent -f`, `/var/log/cloudstack/agent/agent.log`; confirm `host=` is the VIP and TCP 8250 reachable; libvirt TCP listen on 16509.
- **SSVM stuck / no secondary storage:** SSVM must reach `192.168.102.55:2049`; mount NFS from a host first. If mounts fail with NFSv4/Ganesha, check export squash and `ceph nfs export get`.
- **Bridge VMs have no network in Proxmox VMs:** NIC `firewall=0`, bridge VLAN-aware with `bridge-vids 2-4094`, switch trunks carry the VLAN.
- **VRRP flapping / split brain:** ensure `firewall=0`, no MAC filtering, same `virtual_router_id`/password, unicast peers correct.
- **Ceph HEALTH_WARN clock skew:** `chronyc tracking` on all nodes.
- **Galera node won't join:** ensure only one node was bootstrapped, `rsync` installed, ports 3306/4567/4568/4444 open, `/var/lib/mysql/grastate.dat` `safe_to_bootstrap` for full-cluster restarts (`galera_new_cluster` on the most advanced node).
- **RBD primary storage add fails:** check `ceph auth get client.cloudstack` caps, monitor IP reachable from the host over `bond1.30`, pool name matches; `qemu-img` has rbd.
- **Management servers disagree:** `/etc/cloudstack/management/key` must be identical on all three.
- **Nested VM very slow or won't start:** confirm `cpu host` in Proxmox, `kvm-ok` inside the VM; avoid memory ballooning.

---

## 10. Build order summary

1. Proxmox bridges + 3 VMs (section 1)
2. OS prep, bonds/VLANs/bridges, chrony, jumbo test (section 2)
3. Ceph cluster + pools + CephFS/NFS (section 3)
4. Galera + DB VIP (section 4)
5. CloudStack management ×3 + mgmt VIP + sysVM template (section 5)
6. libvirt/KVM agent prep (section 6)
7. Zone wizard: primary RBD, secondary NFS (section 7)
8. Failover tests (section 8)
