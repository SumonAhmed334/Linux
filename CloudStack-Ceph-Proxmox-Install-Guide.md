# CloudStack + Ceph on 3 Proxmox VMs — Phased Guide (v3, single IP per node)

**Order of work**
- **Phase 1:** CloudStack Management + MariaDB Galera + KVM Agent — fully installed and working first, on *temporary* NFS storage (csnode1).
- **Phase 2:** Ceph (RBD primary + CephFS/NFS-Ganesha secondary), then move CloudStack from the temporary NFS to Ceph.

Nodes: csnode1, csnode2, csnode3 (Proxmox VMs). OS: Ubuntu 22.04 LTS. CloudStack 4.20 (LTS). Ceph Squid via cephadm.

**Everything (CloudStack, DB, Ceph, NFS) uses ONE IP per node:**
`csnode1 = 192.168.102.60`, `csnode2 = 192.168.102.61`, `csnode3 = 192.168.102.62`.

---

## 0. Design notes

1. **Nested virtualization:** KVM runs inside Proxmox VMs → VM CPU type must be `host`. Guest VMs are slower than on bare metal. Lab/PoC only.
2. **Single network, single IP per node.** Ceph public and cluster traffic share the management network (192.168.102.0/24). Consequence: only **2 NICs per VM** are needed (one bond, `bond0`). The old nic3/nic4 (`bond1`) are removed — a second bond cannot carry traffic for a subnet that already lives on `bond0`. Ceph traffic and CloudStack traffic therefore share the same bond; this is fine for a lab.
3. **"Virtual router":** Proxmox side = virtio NICs on VLAN-aware bridges. CloudStack's own Virtual Router is a system VM created automatically — never installed by hand.
4. **Bonding in VMs:** `active-backup` (LACP does not work from a VM to a Linux bridge). Redundancy = nic1/nic2 on bridges mapped to different physical uplinks.
5. **VIPs by Keepalived only (no HAProxy):** CloudStack/MariaDB listen on 0.0.0.0, so HAProxy cannot bind the same ports on the VIP on the same host.
6. **Ceph OSD disks are attached now but left untouched until Phase 2.**
7. **Temporary NFS in Phase 1:** a CloudStack zone needs primary + secondary storage to start. csnode1 serves both over plain NFS until Ceph is ready (single point of failure, temporary).

### IP / VLAN plan

| Item | VLAN | Subnet | csnode1 | csnode2 | csnode3 |
|---|---|---|---|---|---|
| Management / API / DB / Ceph / NFS | 10 | 192.168.102.0/24 | .60 | .61 | .62 |
| Public (VM public / VR / SSVM) | 20 | 192.168.103.0/24 | CloudStack-managed | | |
| Guest VLANs | 1000-1999 | CloudStack-managed | | | |

VIPs: Mgmt/UI/API `192.168.102.50`, DB `192.168.102.51`, NFS-Ganesha secondary (Phase 2) `192.168.102.55`.
Gateway for 102.0/24: `192.168.102.1` (change to yours).
Ports in use on each node (no clashes): CloudStack 8080/8250/9090, MariaDB 3306/4567, Ceph MON 3300/6789, MGR dashboard 8443, OSD 6800-7300, NFS 2049.

---

# PHASE 1 — CloudStack + Database + KVM Agent

## 1. Proxmox side

### 1.1 Nested virtualization (every Proxmox host)
```bash
cat /sys/module/kvm_intel/parameters/nested     # Intel: Y or 1
cat /sys/module/kvm_amd/parameters/nested       # AMD: 1
# enable if needed (Intel):
echo "options kvm-intel nested=Y" > /etc/modprobe.d/kvm-intel.conf
# reboot host or: modprobe -r kvm_intel && modprobe kvm_intel
```

### 1.2 Bridges (VLAN-aware trunks)
Two bridges, each on a different physical uplink. `/etc/network/interfaces` on each Proxmox host (adapt NIC names):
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
```
`ifreload -a`. Physical switch: trunk VLANs 10, 20, 1000-1999 on both ports. (If you have only one uplink, use vmbr1 for both NICs; you lose NIC redundancy.)

### 1.3 Create the 3 VMs
```bash
VMID=201; NAME=csnode1; STORAGE=local-zfs      # 202/csnode2, 203/csnode3
qm create $VMID --name $NAME --ostype l26 --machine q35 \
  --cpu host --sockets 1 --cores 16 --numa 1 \
  --memory 65536 --balloon 0 \
  --scsihw virtio-scsi-single \
  --scsi0 $STORAGE:150,iothread=1,discard=on,ssd=1 \
  --scsi1 $STORAGE:300,iothread=1,discard=on,ssd=1 \
  --scsi2 $STORAGE:300,iothread=1,discard=on,ssd=1 \
  --net0 virtio,bridge=vmbr1,firewall=0,queues=8 \
  --net1 virtio,bridge=vmbr2,firewall=0,queues=8 \
  --ide2 local:iso/ubuntu-22.04.5-live-server-amd64.iso,media=cdrom \
  --boot order='ide2;scsi0' --onboot 1 --agent enabled=1
# csnode1 only: extra disk for temporary NFS (Phase 1 primary + secondary)
qm set 201 --scsi3 $STORAGE:200,iothread=1,discard=on,ssd=1
qm start $VMID
```
- `scsi0` = OS. `scsi1`/`scsi2` = future Ceph OSDs (leave raw). `scsi3` (csnode1 only) = temporary NFS data.
- `firewall=0` is mandatory (MAC filter breaks CloudStack bridged VMs and VRRP).
- Min sizing: 16 vCPU / 64 GB RAM per VM. Spread the 3 VMs over 3 Proxmox nodes if possible.

Install Ubuntu: hostname `csnodeN`, OpenSSH server. Configure the final static IP via netplan in 2.2 (the installer IP can be temporary DHCP).

## 2. OS preparation (all 3 VMs)

### 2.1 Packages, time, hosts
```bash
sudo -i
apt update && apt -y full-upgrade
apt -y install chrony vim curl wget gnupg lsb-release net-tools bridge-utils vlan ifenslave \
    qemu-guest-agent nfs-common cpu-checker lvm2 python3
systemctl enable --now chrony qemu-guest-agent

hostnamectl set-hostname csnode1            # csnode2 / csnode3
cat >> /etc/hosts <<'EOF'
192.168.102.60 csnode1
192.168.102.61 csnode2
192.168.102.62 csnode3
EOF
chronyc sources
egrep -c '(vmx|svm)' /proc/cpuinfo ; kvm-ok      # nested KVM check
```

### 2.2 Networking (netplan)
`ip -br link` shows real names (net0, net1 = ens18, ens19 usually). `/etc/netplan/00-cloudstack.yaml` on csnode1 (change .60 to .61 / .62 on the others):
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18: {}
    ens19: {}
  bonds:
    bond0:
      interfaces: [ens18, ens19]
      parameters: {mode: active-backup, primary: ens18, mii-monitor-interval: 100}
  vlans:
    bond0.10: {id: 10, link: bond0}
  bridges:
    cloudbr0:                    # management + Ceph + NFS + DB (IP lives here)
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
netplan try
ip -br a
ping -c2 192.168.102.61 ; ping -c2 192.168.102.62
```
If VLAN 10 is the *untagged/native* VLAN on your switch port (no tag for 192.168.102.0/24), tell me and I will give a variant without `bond0.10`.

### 2.3 Kernel tuning, no swap
```bash
cat > /etc/sysctl.d/90-cs.conf <<'EOF'
net.ipv4.ip_nonlocal_bind = 1
vm.swappiness = 10
net.core.rmem_max = 134217728
net.core.wmem_max = 134217728
EOF
sysctl --system
swapoff -a; sed -i '/ swap /s/^/#/' /etc/fstab
```

## 3. MariaDB Galera (all 3 nodes)

### 3.1 Install
```bash
apt -y install mariadb-server galera-4 rsync
systemctl stop mariadb
```

### 3.2 `/etc/mysql/mariadb.conf.d/60-cloudstack-galera.cnf`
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
server-id = 1                       # 2, 3 on the others

wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name = cs-galera
wsrep_cluster_address = gcomm://192.168.102.60,192.168.102.61,192.168.102.62
wsrep_node_address = 192.168.102.60          # per node
wsrep_node_name = csnode1                    # per node
wsrep_sst_method = rsync
```

### 3.3 Bootstrap
```bash
# csnode1
galera_new_cluster
# csnode2, then csnode3
systemctl start mariadb
# verify
mysql -e "show status like 'wsrep_cluster_size'"          # 3
mysql -e "show status like 'wsrep_local_state_comment'"   # Synced
```
```bash
mysql_secure_installation
mysql -uroot -e "CREATE USER 'root'@'192.168.102.%' IDENTIFIED BY 'RootDBpass'; \
  GRANT ALL ON *.* TO 'root'@'192.168.102.%' WITH GRANT OPTION; FLUSH PRIVILEGES;"
systemctl enable mariadb          # all nodes
```

### 3.4 DB VIP 192.168.102.51 (Keepalived)
```bash
apt -y install keepalived
cat > /usr/local/bin/chk_galera.sh <<'EOF'
#!/bin/bash
S=$(mysql -N -e "show status like 'wsrep_local_state'" 2>/dev/null | awk '{print $2}')
[ "$S" = "4" ] && exit 0 || exit 1
EOF
chmod +x /usr/local/bin/chk_galera.sh
```
`/etc/keepalived/keepalived.conf` (csnode1; node2 priority 100, node3 priority 90, change `unicast_src_ip`):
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
ip a show cloudbr0 | grep 192.168.102.51
```

## 4. Temporary NFS on csnode1 (primary + secondary for Phase 1)

```bash
# csnode1 only. scsi3 is normally /dev/sdd; CHECK with lsblk. NEVER touch the 300G sdb/sdc (future OSDs).
lsblk
mkfs.ext4 /dev/sdd
mkdir -p /export
echo "UUID=$(blkid -s UUID -o value /dev/sdd) /export ext4 defaults,nofail 0 2" >> /etc/fstab
mount -a
mkdir -p /export/primary /export/secondary

apt -y install nfs-kernel-server
cat >> /etc/exports <<'EOF'
/export/primary   192.168.102.0/24(rw,async,no_root_squash,no_subtree_check)
/export/secondary 192.168.102.0/24(rw,async,no_root_squash,no_subtree_check)
EOF
exportfs -ra
systemctl enable --now nfs-server
showmount -e 192.168.102.60
```
Test from csnode2: `mount -t nfs 192.168.102.60:/export/secondary /mnt && touch /mnt/t && rm /mnt/t && umount /mnt`.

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
(Check https://download.cloudstack.org/ubuntu/dists/jammy/ for the newest branch before installing.)

### 5.2 Management VIP 192.168.102.50
Append to `/etc/keepalived/keepalived.conf` on all nodes:
```
vrrp_script chk_cs { script "/usr/bin/curl -sf -o /dev/null http://127.0.0.1:8080/client/"
                     interval 5
                     fall 3
                     rise 2 }
vrrp_instance VI_MGMT {
    state BACKUP
    interface cloudbr0
    virtual_router_id 50
    priority 150                  # node2=100, node3=90
    advert_int 1
    authentication { auth_type PASS
                     auth_pass mgmt50 }
    unicast_src_ip 192.168.102.60 # per node
    unicast_peer { 192.168.102.61
                   192.168.102.62 }
    virtual_ipaddress { 192.168.102.50/24 dev cloudbr0 }
    track_script { chk_cs }
}
```
`systemctl restart keepalived`. While CloudStack is not up yet the check fails: comment out `track_script { chk_cs }` for now and enable it after 5.4.

### 5.3 Initialise database and start management
csnode1:
```bash
cloudstack-setup-databases cloud:CloudDBpass@192.168.102.51 \
    --deploy-as=root:RootDBpass -i 192.168.102.60
scp /etc/cloudstack/management/key root@csnode2:/etc/cloudstack/management/key
scp /etc/cloudstack/management/key root@csnode3:/etc/cloudstack/management/key
cloudstack-setup-management
tail -f /var/log/cloudstack/management/management-server.log
```
(For scp, temporarily allow root SSH password login or use `ssh-copy-id`.)
csnode2 / csnode3 (no `--deploy-as`):
```bash
cloudstack-setup-databases cloud:CloudDBpass@192.168.102.51 -i 192.168.102.61     # .62 on node3
cloudstack-setup-management
```
`systemctl enable cloudstack-management` on all.

### 5.4 First login and global settings
`http://192.168.102.50:8080/client` — `admin` / `password` (change now). Enable the `chk_cs` track script in keepalived and restart it.
Global Settings:
- `host` = `192.168.102.50`
- `secstorage.allowed.internal.sites` = `192.168.102.0/24`

Restart `cloudstack-management` on all three after changing `host`.

### 5.5 System VM template into temporary secondary storage
Get the exact KVM template URL from https://download.cloudstack.org/systemvm/4.20/ :
```bash
mount -t nfs 192.168.102.60:/export/secondary /mnt
/usr/share/cloudstack-common/scripts/storage/secondary/cloud-install-sys-tmplt \
    -m /mnt -h kvm -F \
    -u https://download.cloudstack.org/systemvm/4.20/<systemvmtemplate-kvm-file>.qcow2.bz2
umount /mnt
```

## 6. KVM agent preparation (all 3 nodes)

```bash
sed -i 's/^#\?listen_tls.*/listen_tls = 0/;s/^#\?listen_tcp.*/listen_tcp = 1/;s/^#\?tcp_port.*/tcp_port = "16509"/;s/^#\?auth_tcp.*/auth_tcp = "none"/;s/^#\?mdns_adv.*/mdns_adv = 0/' /etc/libvirt/libvirtd.conf
grep -q LIBVIRTD_ARGS /etc/default/libvirtd && sed -i 's/^#\?LIBVIRTD_ARGS.*/LIBVIRTD_ARGS="--listen"/' /etc/default/libvirtd || echo 'LIBVIRTD_ARGS="--listen"' >> /etc/default/libvirtd
systemctl mask libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd-tls.socket libvirtd-tcp.socket
echo 'vnc_listen = "0.0.0.0"' >> /etc/libvirt/qemu.conf
systemctl restart libvirtd
ln -sf /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable/ 2>/dev/null
ln -sf /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper /etc/apparmor.d/disable/ 2>/dev/null
apparmor_parser -R /etc/apparmor.d/usr.sbin.libvirtd 2>/dev/null
apparmor_parser -R /etc/apparmor.d/usr.lib.libvirt.virt-aa-helper 2>/dev/null
virsh -c qemu+tcp://127.0.0.1/system list
systemctl enable cloudstack-agent
```
`/etc/cloudstack/agent/agent.properties`:
```
host=192.168.102.50
guest.network.device=cloudbr1
private.network.device=cloudbr0
public.network.device=cloudbr1
```
Do not start the agent manually; the UI "Add Host" configures it.

## 7. Create the zone (Advanced zone, temporary NFS storage)

Infrastructure → Zones → Add Zone → **Advanced**.
1. **Zone:** `zone1`, DNS1 `8.8.8.8`, internal DNS `192.168.102.1`, hypervisor **KVM**, guest CIDR `10.1.1.0/24`.
2. **Physical network traffic labels:** Management `cloudbr0`; Public `cloudbr1`; Guest `cloudbr1` (isolation **VLAN**). No Storage network.
3. **Public IP range:** gateway `192.168.103.1`, netmask `255.255.255.0`, **VLAN 20**, `192.168.103.100–199`.
4. **Pod:** `pod1`, gateway `192.168.102.1`, netmask `255.255.255.0`, system IPs `192.168.102.200–239`.
5. **Guest VLAN range:** `1000–1999`.
6. **Cluster:** `cluster1`, KVM.
7. **Host:** csnode1 `192.168.102.60`, user `root` (temporary root SSH password). Then add csnode2 `.61` and csnode3 `.62` (Infrastructure → Hosts → Add Host).
8. **Primary storage (temporary):** name `tmp-nfs-primary`, scope Zone, protocol **NFS**, server `192.168.102.60`, path `/export/primary`.
9. **Secondary storage (temporary):** NFS, `192.168.102.60`, `/export/secondary`.
10. Launch and enable the zone. Wait for SSVM and CPVM to reach **Running / Up** (Infrastructure → System VMs).

### 7.1 Phase 1 acceptance checks
- All 3 hosts **Up**, all 3 management servers listed.
- Register an Ubuntu cloud-image template; deploy a test instance on a guest network (VR must start).
- Stop keepalived on the VIP owner → `.50` moves, UI back in < 10 s, agents reconnect. Stop MariaDB on the `.51` owner → VIP moves, CloudStack continues.
- Reboot one node → `wsrep_cluster_size` back to 3, host back **Up**.

**Phase 1 ends here. Take Proxmox snapshots of the 3 VMs before Phase 2.**

---

# PHASE 2 — Ceph, then move CloudStack to Ceph

## 8. Install Ceph (cephadm) — same IPs, same network

### 8.1 Prerequisites (all 3 nodes)
```bash
apt -y install podman
lsblk            # sdb and sdc (300G) must be raw: no partitions, no filesystem
chronyc tracking
```
Root SSH: `sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config && systemctl restart ssh`; `ssh-keygen -t ed25519 -N '' -f /root/.ssh/id_ed25519` on csnode1.

### 8.2 Install cephadm (all nodes)
```bash
apt -y install cephadm
cephadm add-repo --release squid
cephadm install ceph-common
```

### 8.3 Bootstrap (csnode1)
No separate cluster network: Ceph public and cluster traffic both use 192.168.102.0/24.
```bash
cephadm bootstrap \
  --mon-ip 192.168.102.60 \
  --initial-dashboard-user admin \
  --initial-dashboard-password 'ChangeMe#2026' \
  --dashboard-password-noupdate
```
Dashboard: `https://192.168.102.60:8443`.

### 8.4 Add hosts, MON/MGR, OSDs
```bash
ssh-copy-id -f -i /etc/ceph/ceph.pub root@csnode2
ssh-copy-id -f -i /etc/ceph/ceph.pub root@csnode3
ceph orch host add csnode2 192.168.102.61 --labels _admin
ceph orch host add csnode3 192.168.102.62 --labels _admin
ceph config set mon public_network 192.168.102.0/24
ceph orch apply mon --placement="3 csnode1 csnode2 csnode3"
ceph orch apply mgr --placement="3 csnode1 csnode2 csnode3"

ceph orch device ls            # sdb/sdc Available = Yes (csnode1 sdd is mounted NFS: must not be available)
ceph orch apply osd --all-available-devices
ceph -s                        # 3 mon, 3 mgr, 6 osd, HEALTH_OK
ceph osd tree
```
Only sdb/sdc must become OSDs. If Ceph tries sdd, use an explicit OSD spec instead of `--all-available-devices`. Wipe a leftover disk with `ceph orch device zap csnodeN /dev/sdX --force`.

### 8.5 RBD pool and CloudStack user
```bash
ceph osd pool create cloudstack
ceph osd pool set cloudstack size 3
ceph osd pool set cloudstack min_size 2
ceph osd pool application enable cloudstack rbd
rbd pool init cloudstack
ceph auth get-or-create client.cloudstack \
  mon 'profile rbd' osd 'profile rbd pool=cloudstack' mgr 'profile rbd pool=cloudstack'
ceph auth get-key client.cloudstack ; echo        # save the key
```
Verify KVM hosts support RBD: `qemu-img --help | grep -i rbd`.

### 8.6 CephFS + NFS-Ganesha (secondary storage, VIP 192.168.102.55)
The temporary kernel NFS on csnode1 already uses port 2049 on all addresses of csnode1. To avoid a port clash while you still migrate data, run Ganesha (and its ingress) on **csnode2 and csnode3 only**:
```bash
ceph fs volume create cephfs
ceph orch ls                                      # wait for mds
ceph nfs cluster create cs-nfs "2 csnode2 csnode3" --ingress --virtual_ip 192.168.102.55/24
ceph nfs export create cephfs --cluster-id cs-nfs --pseudo-path /secondary --fsname cephfs --path /
ceph nfs export get cs-nfs /secondary             # squash should be none (root allowed)
mkdir -p /mnt/t && mount -t nfs 192.168.102.55:/secondary /mnt/t && touch /mnt/t/x && rm /mnt/t/x && umount /mnt/t
```

## 9. Move CloudStack to Ceph

### 9.1 Primary storage: add Ceph RBD
Infrastructure → Primary Storage → Add: scope Zone, protocol **RBD**, name `ceph-rbd`, RADOS monitor `192.168.102.60`, pool `cloudstack`, user `cloudstack`, secret = key from 8.5. Confirm state **Up** and `rbd ls -p cloudstack` works.

### 9.2 Move workloads off the temporary NFS primary
1. Test: deploy a new instance on `ceph-rbd` (use storage tags to force it, or put `tmp-nfs-primary` into maintenance later).
2. Existing user VMs: stop, then Storage → Volumes → **Migrate volume** to `ceph-rbd` (or redeploy from template if they are test VMs).
3. System VMs: put `tmp-nfs-primary` into **Maintenance**; destroy the SSVM and CPVM, and restart/recreate network VRs (Restart network with cleanup). They are recreated on `ceph-rbd`.
4. When nothing remains on `tmp-nfs-primary`, delete it.

### 9.3 Secondary storage: move to Ganesha
1. Infrastructure → Secondary Storage → **Add Image Store**: NFS, `192.168.102.55`, `/secondary`.
2. Migrate data from the old store to the new one (UI: Secondary storage → Migrate data, or API `migrateSecondaryStorageData` with `srcpool=<old store id>` and `destpools=<new store id>`).
3. Set the old store read-only until migration completes, then delete it. Confirm templates/ISOs/snapshots show on the new store; re-seed the system VM template into `/secondary` if the SSVM cannot start.

### 9.4 Remove the temporary NFS on csnode1
```bash
systemctl disable --now nfs-server          # csnode1
sed -i '/\/export/d' /etc/exports ; exportfs -ra
# unmount /export, remove its fstab line, and detach scsi3 later in Proxmox
```

## 10. Final acceptance tests

| Test | How | Expected |
|---|---|---|
| UI VIP failover | stop keepalived on VIP owner | `.50` moves, UI < 10 s |
| DB failover | stop MariaDB on `.51` owner | `.51` moves, CloudStack continues |
| Ceph 1 node down | power off csnode3 | HEALTH_WARN, I/O continues |
| 2 nodes down | power off 2 | Galera + MON quorum lost, I/O stops (expected) |
| Bond failover | `ip link set ens18 down` | traffic continues on ens19 |
| VM on RBD | deploy VM, `rbd ls -p cloudstack` | image present |

Rolling maintenance (one node at a time): Prepare host for maintenance (CloudStack) → `ceph osd set noout` → patch/reboot → wait for Galera `Synced` + `HEALTH_OK` → `ceph osd unset noout` → next node.

## 11. Troubleshooting

- **Agent disconnected:** `journalctl -u cloudstack-agent -f`; `host=` must be the VIP; TCP 8250 and libvirt 16509 reachable.
- **SSVM no secondary storage:** SSVM must reach the NFS server (`.60` in Phase 1, `.55` in Phase 2); mount it manually from a host first.
- **No VM network in nested setup:** NIC `firewall=0`, bridge `bridge-vids 2-4094`, switch trunks carry VLANs 10, 20, 1000-1999.
- **VRRP flapping:** no MAC filter, same `virtual_router_id`/password, correct unicast peers.
- **Ceph clock skew:** `chronyc tracking`.
- **Galera node won't join:** only one node bootstrapped; ports 3306/4567/4568/4444 open; after a full outage run `galera_new_cluster` on the node with `safe_to_bootstrap: 1`.
- **RBD primary add fails:** check key caps, monitor `192.168.102.60` reachable from the host, pool name, `qemu-img` rbd support.
- **Management servers disagree:** `/etc/cloudstack/management/key` must be identical on all 3.
- **Slow Ceph while VMs run:** everything shares one bond; this is the expected trade-off of the single-network design.
- **OSD picks wrong disk:** use an explicit OSD spec for sdb/sdc only.

## 12. Order summary

Phase 1: Proxmox bridges + VMs (2 NICs) → OS + bond0/VLAN10/bridges → Galera + DB VIP → temporary NFS → CloudStack mgmt ×3 + mgmt VIP → KVM agent prep → zone on NFS → tests (snapshot VMs).
Phase 2: Ceph install on same IPs → RBD pool + CephFS/NFS (on node2/3) → add RBD primary → move VMs/system VMs → move secondary storage → remove temporary NFS → final tests.
