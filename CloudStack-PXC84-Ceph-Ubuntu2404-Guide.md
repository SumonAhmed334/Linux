# CloudStack 4.23 + Percona XtraDB Cluster 8.4 + Ceph on Three Ubuntu 24.04 VMs

**Environment-specific implementation guide — updated 17 December 2026**

This guide is based on the supplied CloudStack/Ceph guide and the actual three-node lab configuration discussed in this conversation. It replaces the old MariaDB Galera section with **Percona XtraDB Cluster (PXC) 8.4** and uses the current IP plan.

> **Important status note:** The existing MariaDB Galera cluster has been stopped on all three nodes and Keepalived has been disabled. The MariaDB data directories and backups were preserved. PXC package installation/download is in progress on `csnode2`; do not start MariaDB again or delete the old data/backups. Follow the migration checkpoints in order.

---

## 1. Target architecture

### 1.1 Nodes and IP addresses

| Node | Hostname | ens18 — management/DB | ens19 — CloudStack host network | ens20 — Ceph network |
|---|---|---:|---:|---:|
| 1 | `csnode1.lab.local` | `192.168.102.60/28` | `100.96.0.60/24` | `100.97.0.60/24` |
| 2 | `csnode2.lab.local` | `192.168.102.61/28` | `100.96.0.61/24` | `100.97.0.61/24` |
| 3 | `csnode3.lab.local` | `192.168.102.62/28` | `100.96.0.62/24` | `100.97.0.62/24` |

| Purpose | Address / range |
|---|---|
| Management/DB subnet | `192.168.102.48/28` |
| Default gateway | `192.168.102.49` |
| PXC + Keepalived DB VIP | `192.168.102.59/28` |
| CloudStack host network | `100.96.0.0/24` |
| Ceph storage network | `100.97.0.0/24` |
| CloudStack Management UI (current management node) | `192.168.102.60:8080` |

**Do not use the old guide's addresses** (`192.168.102.1`, `.50`, `.51`, `.55`, or `/24` management subnet). They do not match this lab.

### 1.2 Interface roles

- `ens18`: OS management access, default route, PXC client access and DB VIP.
- `ens19`: CloudStack/KVM host-management network (`100.96.0.0/24`).
- `ens20`: Ceph public/storage network (`100.97.0.0/24`). In this design, Ceph public and cluster traffic share this dedicated Ceph network unless a separate Ceph cluster network is deliberately added.
- No default gateway should be configured on `ens19` or `ens20`.
- Keep the existing Proxmox bridges and guest NIC attachment. Do not replace the working netplan configuration with the old guide's bond/VLAN example.

### 1.3 Software roles

| Component | Placement |
|---|---|
| CloudStack Management Server 4.23 | `csnode1` initially (already installed) |
| PXC 8.4 database | All three nodes |
| Keepalived DB VIP | All three nodes, one active owner |
| KVM + CloudStack Agent | All three nodes |
| Temporary NFS primary/secondary storage | `csnode1` |
| Ceph MON/MGR/OSD | All three nodes |
| Ceph RBD | CloudStack primary storage |
| CephFS/NFS-Ganesha | Optional secondary storage phase after Ceph is healthy |

This is a lab/PoC topology. Apache CloudStack documents MySQL 8.4 support, but does not explicitly certify every PXC/Galera deployment topology. Validate the exact PXC combination before production use.

---

## 2. Existing storage and backup layout

### 2.1 Disks

Current known layout:

- `/dev/sda`: OS disk, 100 GB.
- `/dev/sdb`: 150 GB raw disk reserved for Ceph OSD.
- `/dev/sdc`: 150 GB raw disk reserved for Ceph OSD.
- `csnode1` `/dev/sdd`: 75 GB temporary NFS disk, ext4, mounted at `/export`.

**Never format `/dev/sdb` or `/dev/sdc` during the PXC or CloudStack phases.** They are reserved for Ceph OSDs.

### 2.2 MariaDB backup locations

Verified backups exist:

- Local: `/root/mariadb-backup/mysql-datadir/` on each node.
- Central NFS:
  - `/export/secondary/mariadb-backups/csnode1/`
  - `/mnt/nfs-secondary/mariadb-backups/csnode2/`
  - `/mnt/nfs-secondary/mariadb-backups/csnode3/`

The backup copies were checksum-dry-run compared and each was approximately 242 MB.

Keep both local and NFS copies until PXC and CloudStack have been fully validated. Do not restore the MariaDB `mysql` system database into PXC. This is a fresh PXC data-directory initialization, not an in-place MariaDB datadir conversion.

---

## 3. Pre-flight checks — all three nodes

Run as root on each node.

### 3.1 Confirm hostname and interfaces

```bash
hostname -f
ip -br address
ip route
```

Expected node addresses:

- csnode1: `192.168.102.60`, `100.96.0.60`, `100.97.0.60`
- csnode2: `192.168.102.61`, `100.96.0.61`, `100.97.0.61`
- csnode3: `192.168.102.62`, `100.96.0.62`, `100.97.0.62`

Only `ens18` should carry the default route through `192.168.102.49`.

### 3.2 Configure host resolution

On all nodes, ensure `/etc/hosts` contains:

```text
127.0.0.1 localhost
192.168.102.60 csnode1.lab.local csnode1
192.168.102.61 csnode2.lab.local csnode2
192.168.102.62 csnode3.lab.local csnode3
192.168.102.59 db.lab.local db-vip
```

Test:

```bash
getent hosts csnode1.lab.local csnode2.lab.local csnode3.lab.local db.lab.local
```

### 3.3 Time synchronization

```bash
timedatectl
chronyc tracking
chronyc sources -v
```

All three nodes must have synchronized time.

### 3.4 Verify old MariaDB and Keepalived are stopped

The migration checkpoint already completed, but verify again:

```bash
systemctl is-active mariadb || true
systemctl is-active keepalived || true
pgrep -a mariadbd || echo "No MariaDB process"
ip -4 address show ens18
```

Expected: MariaDB inactive, Keepalived inactive, no `mariadbd` process, and no `192.168.102.59` VIP on any node.

### 3.5 Verify backups

```bash
du -sh /root/mariadb-backup/mysql-datadir
```

On csnode1:

```bash
du -sh /export/secondary/mariadb-backups/*
```

Do not proceed if a backup is missing or unexpectedly empty.

---

## 4. Firewall requirements

Allow node-to-node traffic between the three PXC nodes:

| Port | Protocol | Purpose |
|---:|---|---|
| 3306 | TCP | MySQL/PXC client and replication |
| 4444 | TCP | XtraBackup SST |
| 4567 | TCP and UDP | Galera replication |
| 4568 | TCP | IST |

Also allow:

- Keepalived VRRP: protocol 112 between nodes on `ens18` (or the interface carrying the DB VIP).
- Ceph traffic on `100.97.0.0/24`: MON/MGR/OSD ports as required by the deployed Ceph release; commonly TCP 3300, 6789, and OSD range 6800–7300.
- NFS: TCP 2049 from CloudStack hosts to the temporary NFS server.
- CloudStack/KVM ports must be opened according to the CloudStack 4.23 networking and agent requirements.

If UFW is enabled, inspect before changing:

```bash
ufw status verbose
```

Example PXC rules (run on all nodes; adapt only if firewall policy requires tighter source ranges):

```bash
ufw allow from 192.168.102.48/28 to any port 3306 proto tcp
ufw allow from 192.168.102.48/28 to any port 4444 proto tcp
ufw allow from 192.168.102.48/28 to any port 4567 proto tcp
ufw allow from 192.168.102.48/28 to any port 4567 proto udp
ufw allow from 192.168.102.48/28 to any port 4568 proto tcp
```

Do not enable UFW blindly over a remote SSH session. Ensure SSH is allowed first.

---

## 5. Install Percona XtraDB Cluster 8.4

### 5.1 Versions selected for this lab

The package versions checked in APT on all three nodes were:

```text
percona-xtradb-cluster = 1:8.4.13-13-1.noble
percona-xtrabackup-84  = 8.4.0-8-1.noble
```

Keep the same versions on all three nodes. Recheck availability before installation:

```bash
apt-cache policy percona-xtradb-cluster percona-xtrabackup-84
```

### 5.2 Percona repository

This was already configured on all three nodes. If rebuilding a node, use the official repository procedure:

```bash
apt update
apt install -y wget gnupg2 lsb-release curl
wget https://repo.percona.com/apt/percona-release_latest.generic_all.deb
dpkg -i percona-release_latest.generic_all.deb
apt update
percona-release setup pxc-84-lts
apt update
percona-release enable pxb-84-lts
apt update
```

Verify:

```bash
percona-release show
apt-cache policy percona-xtradb-cluster percona-xtrabackup-84
```

### 5.3 Download packages once, then distribute

Percona repository throughput in this lab was very low. To avoid downloading the same 227 MB package set independently on every node, use `csnode2` as a temporary package staging node.

On csnode2, let the currently running command finish:

```bash
apt-get --download-only install \
  percona-xtradb-cluster=1:8.4.13-13-1.noble \
  percona-xtrabackup-84=8.4.0-8-1.noble
```

This downloads packages into `/var/cache/apt/archives/`; it does **not** install PXC and does not remove MariaDB packages.

After it completes:

```bash
find /var/cache/apt/archives -maxdepth 1 -type f -name '*.deb' -printf '%f %s bytes\n'
du -sh /var/cache/apt/archives
```

Copy the downloaded `.deb` files to the existing NFS secondary share. Example on csnode2:

```bash
mkdir -p /mnt/nfs-secondary/pxc-8.4-packages
cp -av /var/cache/apt/archives/*.deb /mnt/nfs-secondary/pxc-8.4-packages/
```

If the NFS share is not mounted on csnode2, mount it using the already configured mount point and verify it before copying:

```bash
mountpoint /mnt/nfs-secondary
df -h /mnt/nfs-secondary
```

On csnode1 and csnode3, copy the staged files into a local directory:

```bash
mkdir -p /root/pxc-packages
cp -av /mnt/nfs-secondary/pxc-8.4-packages/*.deb /root/pxc-packages/
```

Verify the key package checksum on all nodes:

```bash
sha256sum /root/pxc-packages/percona-xtradb-cluster-client_8.4.13-13-1.noble_amd64.deb
```

Expected SHA256:

```text
df8861dd3ffa3bb9db33327cc2adc0552fa67c253be130f8212489ba390379a4
```

The checksum is already verified for the copy downloaded on csnode2. Verify the copied file too.

> APT's download-only operation may include dependency packages in its cache. Do not copy only the main PXC package; copy the complete `.deb` set downloaded by the successful APT transaction.

### 5.4 Install on all three nodes

Before installing, confirm MariaDB and Keepalived are stopped on all three nodes. Keepalived remains disabled during this migration.

To prevent an automatic standalone MySQL start before cluster configuration, mask the service on each node:

```bash
systemctl mask mysql.service
```

Then install the locally staged package set. On each node:

```bash
apt install -y /root/pxc-packages/*.deb
```

If APT reports a missing dependency, do not use `dpkg --force`. Check the missing package and download that dependency through the configured Percona/Ubuntu repositories, then retry.

### 5.5 Verify installed packages

```bash
dpkg -l | grep -E 'percona-xtradb-cluster|percona-xtrabackup-84'
xtrabackup --version
ls -l /usr/lib/galera4/libgalera_smm.so
systemctl is-active mysql || true
```

The `mysql` service must remain stopped at this stage. Do not run `apt autoremove`.

---

## 6. Prepare a clean PXC data directory

The old MariaDB datadir must not be reused by PXC.

On each node, verify the service is stopped:

```bash
systemctl stop mysql 2>/dev/null || true
systemctl stop mariadb 2>/dev/null || true
pgrep -a mariadbd || true
pgrep -a mysqld || true
```

Inspect the current directory and available space:

```bash
du -sh /var/lib/mysql 2>/dev/null || true
df -h /
ls -ld /var/lib/mysql
```

Preserve the old directory by renaming it. Do not delete it:

```bash
mv /var/lib/mysql /var/lib/mysql.mariadb-preserved
install -d -o mysql -g mysql -m 750 /var/lib/mysql
```

If `/var/lib/mysql.mariadb-preserved` already exists, stop and inspect rather than overwriting it.

Verify:

```bash
ls -ld /var/lib/mysql /var/lib/mysql.mariadb-preserved
stat -c '%U:%G %a %n' /var/lib/mysql
```

Expected new directory ownership: `mysql:mysql`.

Keep the separate `/root/mariadb-backup` and NFS backups unchanged.

---

## 7. Configure PXC 8.4 on all three nodes

### 7.1 Inspect MySQL include structure first

```bash
grep -R 'includedir\|!include' /etc/mysql/my.cnf
find /etc/mysql -maxdepth 3 -type f -name '*.cnf' -print
```

On Ubuntu/Percona packages, `/etc/mysql/my.cnf` commonly includes `/etc/mysql/conf.d/` and `/etc/mysql/mysql.conf.d/`. Use a file in a directory that is actually included.

Create `/etc/mysql/conf.d/90-pxc-cluster.cnf` only if `/etc/mysql/conf.d/` is included. Otherwise place the file in an included directory such as `/etc/mysql/mysql.conf.d/`.

### 7.2 Common cluster configuration

Use the following common configuration on all nodes. The `wsrep_node_name` and `wsrep_node_address` values must be unique per node.

```ini
[mysqld]
bind-address = 0.0.0.0
port = 3306

# InnoDB / binary logging
default_storage_engine = InnoDB
binlog_format = ROW
innodb_autoinc_lock_mode = 2
innodb_rollback_on_timeout = 1
innodb_lock_wait_timeout = 600
max_connections = 1000
log_bin = mysql-bin

# Galera / PXC
wsrep_on = ON
wsrep_provider = /usr/lib/galera4/libgalera_smm.so
wsrep_cluster_name = cs-pxc
wsrep_cluster_address = gcomm://192.168.102.60,192.168.102.61,192.168.102.62
wsrep_sst_method = xtrabackup-v2

# PXC strict mode
pxc_strict_mode = ENFORCING
```

Append the appropriate node-specific values:

**csnode1**
```ini
server-id = 101
wsrep_node_name = csnode1
wsrep_node_address = 192.168.102.60
```

**csnode2**
```ini
server-id = 102
wsrep_node_name = csnode2
wsrep_node_address = 192.168.102.61
```

**csnode3**
```ini
server-id = 103
wsrep_node_name = csnode3
wsrep_node_address = 192.168.102.62
```

A convenient method is to create the common file and a separate node-specific file, both under an included directory. Ensure no duplicate conflicting `wsrep_*` values exist in package defaults or old MariaDB configuration files.

### 7.3 PXC encryption

PXC 8.4 enables cluster traffic encryption by default (`pxc-encrypt-cluster-traffic`). Do not disable it just to make the cluster start. Inspect the installed package's generated/default configuration and certificate files on all nodes:

```bash
grep -RniE 'pxc-encrypt-cluster-traffic|ssl-ca|ssl-cert|ssl-key' /etc/mysql
find /etc/mysql -maxdepth 3 -type f \( -name '*.pem' -o -name '*.crt' -o -name '*.key' \) -ls
```

The certificates must be available to the MySQL process and the SST process on every node. Do not place certificates inside `/var/lib/mysql`, because SST replaces the joiner's data directory. Use the package-provided certificate setup or follow Percona's PXC 8.4 certificate procedure consistently across all three nodes.

### 7.4 Validate configuration before starting

```bash
mysqld --validate-config
```

If this option is not accepted by the installed binary, inspect the service journal and package documentation rather than starting an unvalidated cluster.

---

## 8. Bootstrap the first PXC node

Only one node may bootstrap a new cluster.

### 8.1 Unmask and start csnode1 in bootstrap mode

On csnode1:

```bash
systemctl unmask mysql.service
systemctl start mysql@bootstrap.service
systemctl status mysql@bootstrap.service --no-pager
```

Check logs if it does not start:

```bash
journalctl -u mysql@bootstrap.service -n 100 --no-pager
```

Do not bootstrap csnode2 or csnode3.

### 8.2 Connect and verify

```bash
mysql -uroot -p
```

Then:

```sql
SHOW GLOBAL STATUS LIKE 'wsrep_cluster_size';
SHOW GLOBAL STATUS LIKE 'wsrep_cluster_status';
SHOW GLOBAL STATUS LIKE 'wsrep_local_state_comment';
SHOW GLOBAL STATUS LIKE 'wsrep_ready';
SHOW GLOBAL STATUS LIKE 'wsrep_connected';
```

Expected on csnode1 before adding other nodes:

```text
wsrep_cluster_size          1
wsrep_cluster_status        Primary
wsrep_local_state_comment   Synced
wsrep_ready                 ON
wsrep_connected             ON
```

Do not proceed until all values are correct.

---

## 9. Configure the XtraBackup SST account

On csnode1, create a dedicated SST account. Use a strong unique password and do not paste it into shared logs.

```sql
CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'REPLACE_WITH_STRONG_SST_PASSWORD';
GRANT PROCESS, RELOAD, LOCK TABLES, REPLICATION CLIENT ON *.* TO 'sstuser'@'localhost';
FLUSH PRIVILEGES;
```

Add the matching SST credentials to the PXC configuration on all nodes:

```ini
wsrep_sst_auth = sstuser:REPLACE_WITH_STRONG_SST_PASSWORD
```

Protect the configuration file:

```bash
chown root:root /etc/mysql/conf.d/90-pxc-cluster.cnf
chmod 600 /etc/mysql/conf.d/90-pxc-cluster.cnf
```

If the file is in another included directory, adjust the path accordingly. Keep the same SST username and password on all three nodes.

Restarting the bootstrap node is not required merely to create the account if the SST configuration is already loaded, but ensure the SST auth option is active before joining the other nodes. Avoid exposing the password in terminal recordings or tickets.

---

## 10. Join csnode2 and csnode3

### 10.1 Join csnode2

On csnode2:

```bash
systemctl unmask mysql.service
systemctl start mysql
systemctl status mysql --no-pager
journalctl -u mysql -n 100 --no-pager
```

The node should connect to the existing cluster and receive SST if its datadir is empty.

On csnode1, verify:

```bash
mysql -uroot -p -e "SHOW GLOBAL STATUS LIKE 'wsrep_cluster_size';"
```

Expected cluster size: `2`.

On csnode2, verify `wsrep_local_state_comment = Synced`, `wsrep_ready = ON`, and cluster status `Primary`.

### 10.2 Join csnode3

On csnode3:

```bash
systemctl unmask mysql.service
systemctl start mysql
systemctl status mysql --no-pager
journalctl -u mysql -n 100 --no-pager
```

Wait for SST/IST to finish.

### 10.3 Final PXC verification on all nodes

Run on each node:

```bash
mysql -uroot -p -e "
SHOW GLOBAL STATUS WHERE Variable_name IN
('wsrep_cluster_size','wsrep_cluster_status','wsrep_local_state_comment',
 'wsrep_ready','wsrep_connected','wsrep_incoming_addresses');
"
```

Expected on all three nodes:

- `wsrep_cluster_size = 3`
- `wsrep_cluster_status = Primary`
- `wsrep_local_state_comment = Synced`
- `wsrep_ready = ON`
- `wsrep_connected = ON`

Also verify:

```bash
ss -lntup | grep -E ':(3306|4444|4567|4568)\b'
```

Some SST/IST ports may not listen continuously while the cluster is idle. Validate actual node-to-node connectivity and check logs during SST.

### 10.4 Replication test

On csnode1:

```sql
CREATE DATABASE pxc_test;
CREATE TABLE pxc_test.replication_test (
  id INT PRIMARY KEY,
  note VARCHAR(100)
);
INSERT INTO pxc_test.replication_test VALUES (1, 'PXC replication OK');
```

On csnode2 and csnode3:

```sql
SELECT * FROM pxc_test.replication_test;
```

Then remove the test database from csnode1:

```sql
DROP DATABASE pxc_test;
```

Verify it disappears on the other nodes.

---

## 11. Configure Keepalived DB VIP 192.168.102.59

Keepalived remained disabled during PXC migration. Do not re-enable the old MariaDB-specific health-check script.

### 11.1 Create a protected MySQL client file

On each node, create `/root/.my.cnf` with the PXC root credentials:

```ini
[client]
user=root
password=REPLACE_WITH_PXC_ROOT_PASSWORD
host=127.0.0.1
```

Protect it:

```bash
chown root:root /root/.my.cnf
chmod 600 /root/.my.cnf
```

Test:

```bash
mysql --defaults-extra-file=/root/.my.cnf -Nse "SELECT VERSION();"
```

### 11.2 PXC health-check script

On all three nodes:

```bash
cat > /usr/local/bin/chk_pxc.sh <<'EOF'
#!/bin/bash
set -e

MYSQL="/usr/bin/mysql --defaults-extra-file=/root/.my.cnf --connect-timeout=2 -Nse"

READY=$($MYSQL "SHOW GLOBAL STATUS LIKE 'wsrep_ready'" | awk '{print $2}')
CLUSTER=$($MYSQL "SHOW GLOBAL STATUS LIKE 'wsrep_cluster_status'" | awk '{print $2}')
STATE=$($MYSQL "SHOW GLOBAL STATUS LIKE 'wsrep_local_state_comment'" | awk '{print $2}')

[ "$READY" = "ON" ] &&
[ "$CLUSTER" = "Primary" ] &&
[ "$STATE" = "Synced" ]
EOF

chmod 750 /usr/local/bin/chk_pxc.sh
chown root:root /usr/local/bin/chk_pxc.sh
/usr/local/bin/chk_pxc.sh && echo "PXC HEALTHY" || echo "PXC NOT HEALTHY"
```

### 11.3 Keepalived configuration

Use `ens18` and VIP `192.168.102.59/28`. Configure the same VRID and authentication on all nodes, but change source IP, peer list, and priority.

Example csnode1:

```conf
global_defs {
    script_user root
    enable_script_security
}

vrrp_script chk_pxc {
    script "/usr/local/bin/chk_pxc.sh"
    interval 3
    fall 2
    rise 2
}

vrrp_instance VI_DB {
    state BACKUP
    interface ens18
    virtual_router_id 59
    priority 150
    advert_int 1
    nopreempt

    authentication {
        auth_type PASS
        auth_pass CHANGE_TO_A_PRIVATE_VRRP_SECRET
    }

    unicast_src_ip 192.168.102.60
    unicast_peer {
        192.168.102.61
        192.168.102.62
    }

    virtual_ipaddress {
        192.168.102.59/28 dev ens18
    }

    track_script {
        chk_pxc
    }
}
```

Node-specific settings:

| Node | `unicast_src_ip` | Peers | Priority |
|---|---|---|---:|
| csnode1 | `192.168.102.60` | `.61`, `.62` | 150 |
| csnode2 | `192.168.102.61` | `.60`, `.62` | 100 |
| csnode3 | `192.168.102.62` | `.60`, `.61` | 90 |

Use the same private `auth_pass` on all nodes. Keep the password within Keepalived's supported length/format.

Validate configuration:

```bash
keepalived --config-test
```

Then enable Keepalived on all three nodes:

```bash
systemctl enable --now keepalived
```

Verify VIP ownership:

```bash
ip -4 address show dev ens18
```

Only one node should own `192.168.102.59/28`.

### 11.4 VIP failover test

From a separate machine or node, test:

```bash
ping -c 3 192.168.102.59
mysql -h 192.168.102.59 -uroot -p -e "SELECT VERSION();"
```

Stop Keepalived on the current VIP owner:

```bash
systemctl stop keepalived
```

Verify the VIP moves to another healthy node. Re-enable it afterward:

```bash
systemctl start keepalived
```

Do not test failover by stopping MySQL until the basic VIP test is successful.

---

## 12. Temporary NFS storage

The existing temporary NFS service on csnode1 is retained for initial CloudStack zone creation.

### 12.1 Verify csnode1 NFS server

```bash
systemctl status nfs-server --no-pager
exportfs -v
df -h /export
```

Expected exports:

```text
/export/primary
/export/secondary
```

The existing export permissions are scoped to `192.168.102.48/28`.

### 12.2 Verify mounts on csnode2 and csnode3

```bash
mountpoint /mnt/nfs-primary
mountpoint /mnt/nfs-secondary
df -h /mnt/nfs-primary /mnt/nfs-secondary
```

Test write access from each node:

```bash
touch /mnt/nfs-secondary/$(hostname)-nfs-test
ls -l /mnt/nfs-secondary/$(hostname)-nfs-test
rm -f /mnt/nfs-secondary/$(hostname)-nfs-test
```

Do not remove the NFS disk or exports until CloudStack primary and secondary storage have been migrated to Ceph and validated.

---

## 13. CloudStack 4.23 Management Server

CloudStack Management 4.23 is already installed on csnode1. The database setup and management initialization have not yet been completed.

### 13.1 Verify installation

On csnode1:

```bash
dpkg -l | grep cloudstack-management
java -version
systemctl status cloudstack-management --no-pager
```

Keep CloudStack Management stopped until the PXC cluster and DB VIP are healthy:

```bash
systemctl stop cloudstack-management
```

### 13.2 Confirm CloudStack repository

The existing repository on csnode1 is:

```text
deb https://download.cloudstack.org/ubuntu noble 4.23
```

Verify:

```bash
cat /etc/apt/sources.list.d/cloudstack.list
apt-cache policy cloudstack-management
```

Do not replace the Noble repository with the old guide's Jammy/4.20 repository.

### 13.3 Create CloudStack database account

Connect to PXC through the DB VIP:

```bash
mysql -h 192.168.102.59 -uroot -p
```

Create the CloudStack application user with a strong password. Use the CloudStack setup utility's documented database-creation flow where possible; do not manually create the CloudStack schema.

Before setup, verify the VIP points to the healthy PXC cluster:

```bash
mysql -h 192.168.102.59 -uroot -p -e "
SHOW GLOBAL STATUS LIKE 'wsrep_cluster_size';
SHOW GLOBAL STATUS LIKE 'wsrep_ready';
"
```

### 13.4 Initialize CloudStack database

On csnode1, use the CloudStack setup utility. Replace placeholders with strong passwords; do not reuse the example values:

```bash
cloudstack-setup-databases 'cloud:REPLACE_CLOUD_DB_PASSWORD@192.168.102.59' \
  --deploy-as='root:REPLACE_PXC_ROOT_PASSWORD' \
  -i 192.168.102.60
```

If the installed utility's `--help` shows different syntax, follow the installed 4.23 utility's help output and the official 4.23 documentation.

After success, verify the databases through the VIP:

```bash
mysql -h 192.168.102.59 -uroot -p -e "SHOW DATABASES;"
```

Expected application databases include `cloud` and `cloud_usage`, in addition to system schemas.

### 13.5 Initialize and start Management Server

```bash
cloudstack-setup-management
systemctl enable --now cloudstack-management
systemctl status cloudstack-management --no-pager
```

Check logs:

```bash
tail -n 100 /var/log/cloudstack/management/management-server.log
```

Open:

```text
http://192.168.102.60:8080/client
```

The initial default login must be changed immediately after first login.

### 13.6 Verify database configuration

Inspect, but do not publish passwords:

```bash
grep -E '^(db\.cloud\.host|db\.cloud\.port|db\.cloud\.name|db\.usage\.host|db\.usage\.name)' \
  /etc/cloudstack/management/db.properties
```

The database host should point to `192.168.102.59`, not `localhost`.

---

## 14. KVM and CloudStack Agent on all three nodes

**Important networking checkpoint:** The current interfaces identify `ens19` as the CloudStack host network and `ens20` as Ceph storage. CloudStack Advanced Zone networking also needs public and guest traffic bridges/VLANs. Their VLAN IDs, gateway, and address ranges have not been specified in the current IP plan. Do not blindly enslave `ens18` or overwrite netplan. First confirm the public/guest VLAN trunk design on the Proxmox bridges and switch.

### 14.1 Install KVM and agent packages

On all three nodes:

```bash
apt update
apt install -y qemu-kvm libvirt-daemon-system libvirt-clients \
  cloudstack-agent qemu-utils
```

Check nested virtualization:

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
kvm-ok
```

The Proxmox VM CPU type must expose virtualization extensions (normally CPU type `host`).

### 14.2 Verify libvirt

```bash
systemctl enable --now libvirtd
virsh -c qemu:///system list
```

Use the exact libvirt configuration recommended by the CloudStack 4.23 KVM guide for the installed Ubuntu release. Do not apply old libvirt socket-masking or AppArmor-disabling commands without checking the current package/service layout.

### 14.3 CloudStack host network

The CloudStack private/management traffic network is `100.96.0.0/24` on `ens19`. The CloudStack agent's `host`/management address must be consistent with the actual management-server-to-host routing and the CloudStack traffic label configuration.

Before adding hosts in the UI, confirm:

```bash
ip route get 100.96.0.60
ip route get 100.96.0.61
ip route get 100.96.0.62
```

Do not set the database VIP as the KVM host IP. The DB VIP is only for database clients.

---

## 15. Create CloudStack Zone and temporary storage

Create an Advanced Zone only after the KVM bridge and public/guest VLAN plan is finalized.

High-level sequence:

1. Create the zone and select KVM.
2. Configure the management/private traffic label using the agreed `100.96.0.0/24` host network/bridge.
3. Configure public traffic on the explicitly designated public bridge/VLAN.
4. Configure guest traffic on the explicitly designated guest bridge/VLAN range.
5. Add the three KVM hosts using their CloudStack host-network addresses, not the DB VIP.
6. Add temporary primary NFS storage:
   - Server: `192.168.102.60`
   - Export: `/export/primary`
7. Add temporary secondary NFS storage:
   - Server: `192.168.102.60`
   - Export: `/export/secondary`
8. Wait for the Secondary Storage VM and Console Proxy VM to reach Running/Up.
9. Deploy a small test VM and verify guest networking.

Do not guess public gateway, VLAN IDs, guest VLAN range, pod system IP range, or bridge names. Those values must match the actual Proxmox/switch VLAN configuration.

---

## 16. Ceph deployment on the dedicated storage network

Proceed only after PXC, CloudStack management, KVM hosts, and temporary NFS storage are working.

### 16.1 Ceph prerequisites

On all nodes:

```bash
apt update
apt install -y podman chrony
chronyc tracking
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Confirm `/dev/sdb` and `/dev/sdc` are the intended raw OSD disks on each node. Never select the OS disk or csnode1's NFS disk.

The Ceph network is:

```text
100.97.0.0/24
csnode1 100.97.0.60
csnode2 100.97.0.61
csnode3 100.97.0.62
```

Check direct connectivity:

```bash
ping -c 3 100.97.0.61
ping -c 3 100.97.0.62
```

### 16.2 Install cephadm

Use the Ceph release selected for Ubuntu 24.04 and supported by the installed cephadm repository. The old guide used Squid; confirm current Ceph lifecycle/support before choosing the release.

Install cephadm and ceph-common using the official Ceph documentation for that release. Do not copy old package commands without checking the repository and release.

### 16.3 Bootstrap Ceph on csnode1

Use the Ceph storage-network address for the MON:

```bash
cephadm bootstrap --mon-ip 100.97.0.60
```

Set dashboard credentials securely using the supported cephadm options or post-bootstrap dashboard commands. Do not put a reusable production password in shell history.

Dashboard address is normally:

```text
https://100.97.0.60:8443
```

### 16.4 Add the other hosts

Configure root SSH key access from csnode1 to csnode2 and csnode3, then:

```bash
ceph orch host add csnode2 100.97.0.61
ceph orch host add csnode3 100.97.0.62
```

Apply three MONs and managers on the Ceph network:

```bash
ceph config set mon public_network 100.97.0.0/24
ceph orch apply mon --placement="3 csnode1 csnode2 csnode3"
ceph orch apply mgr --placement="3 csnode1 csnode2 csnode3"
```

### 16.5 OSDs — select only the intended disks

First inspect:

```bash
ceph orch device ls
```

Do not use `--all-available-devices` until you have confirmed that only the intended OSD disks are listed as available. Prefer an explicit OSD drive-group specification that selects `/dev/sdb` and `/dev/sdc` on each node.

After deployment:

```bash
ceph -s
ceph osd tree
ceph orch ps
```

Do not proceed until all expected OSDs are `up` and `in` and the cluster health is understood.

### 16.6 Create the CloudStack RBD pool

Example pool name:

```bash
ceph osd pool create cloudstack
ceph osd pool set cloudstack size 3
ceph osd pool set cloudstack min_size 2
ceph osd pool application enable cloudstack rbd
rbd pool init cloudstack
```

Create a restricted Ceph client for CloudStack:

```bash
ceph auth get-or-create client.cloudstack \
  mon 'profile rbd' \
  osd 'profile rbd pool=cloudstack' \
  mgr 'profile rbd pool=cloudstack'
```

Retrieve and securely store the client key:

```bash
ceph auth get-key client.cloudstack
```

Do not paste the key into public logs or chat.

### 16.7 Add RBD primary storage in CloudStack

In the CloudStack UI, add primary storage with the values required by the CloudStack 4.23 Ceph/RBD integration:

- Protocol: RBD
- Pool: `cloudstack`
- Monitor: `100.97.0.60` (and other monitor endpoints as required by the UI/version)
- Ceph user: `cloudstack`
- Secret: the key for `client.cloudstack`

Confirm the storage state is Up before moving workloads.

---

## 17. Optional CephFS and NFS-Ganesha secondary storage

This is a later phase. Keep the existing NFS secondary store until CephFS/NFS-Ganesha is tested.

1. Create a CephFS filesystem and verify MDS availability.
2. Deploy NFS-Ganesha using the Ceph release's supported orchestration workflow.
3. If using an ingress VIP, choose an unused address in the correct subnet and ensure it does not overlap with the DB VIP `192.168.102.59`.
4. Test NFS mount, read, write, and delete from every CloudStack host.
5. Add the new secondary image store in CloudStack.
6. Migrate templates, ISOs, snapshots, and other secondary-storage content using the supported CloudStack migration workflow.
7. Keep the old NFS share until all content and System VMs are verified on the new store.

Do not reuse the old guide's `192.168.102.55` VIP without checking that it belongs to the correct subnet and is reserved in the actual network plan.

---

## 18. Move CloudStack workloads from temporary NFS to Ceph

### 18.1 Primary storage

1. Add Ceph RBD primary storage and wait for state Up.
2. Deploy a new test VM/volume on RBD.
3. Verify the RBD image exists in the `cloudstack` pool.
4. Migrate existing data volumes using CloudStack's supported volume migration operation, or redeploy disposable lab VMs.
5. Put the old NFS primary store into maintenance only after no required volumes remain.
6. Recreate System VMs only using the documented CloudStack workflow and after confirming the new primary/secondary storage is available.
7. Remove the temporary NFS primary store only when CloudStack confirms it is unused.

### 18.2 Secondary storage

1. Add the CephFS/NFS-Ganesha export as a new secondary image store.
2. Migrate data with the CloudStack-supported secondary storage migration procedure/API for the installed version.
3. Verify templates, ISOs, snapshots, and System VM templates.
4. Keep the old NFS secondary store until verification is complete.
5. Remove the temporary NFS service/disk only at the end.

---

## 19. Acceptance tests

### PXC

On all nodes:

```bash
mysql -uroot -p -e "
SHOW GLOBAL STATUS WHERE Variable_name IN
('wsrep_cluster_size','wsrep_cluster_status','wsrep_local_state_comment','wsrep_ready');
"
```

Expected: cluster size 3, Primary, Synced, Ready ON.

### DB VIP

```bash
ip -4 address show ens18
mysql -h 192.168.102.59 -uroot -p -e "SELECT VERSION();"
```

Only one node owns the VIP. Failover must move the VIP to another healthy PXC node.

### CloudStack

- Management UI loads.
- All intended KVM hosts show Up.
- System VMs reach Running/Up.
- Test VM deploys and receives the expected guest networking.
- Primary and secondary storage show Up.

### Ceph

```bash
ceph -s
ceph osd tree
rbd ls -p cloudstack
```

All intended OSDs are up/in and the RBD pool is usable.

### Recovery

Test one node at a time, not multiple nodes simultaneously:

1. Place the KVM host in maintenance if workloads are running.
2. Stop/reboot one node.
3. Confirm PXC returns to cluster size 3 and Synced.
4. Confirm Keepalived VIP is available.
5. Confirm Ceph health returns to the expected state.
6. Repeat with the next node.

A three-node Galera/PXC cluster requires quorum. Losing two of three nodes normally removes Primary Component availability; plan maintenance accordingly.

---

## 20. Troubleshooting quick reference

### PXC service fails

```bash
systemctl status mysql --no-pager
journalctl -u mysql -n 200 --no-pager
grep -RniE 'wsrep|sst|ssl|error' /var/log/mysql 2>/dev/null | tail -n 100
```

### PXC cluster state

```bash
mysql -uroot -p -e "
SHOW GLOBAL STATUS LIKE 'wsrep_cluster_size';
SHOW GLOBAL STATUS LIKE 'wsrep_cluster_status';
SHOW GLOBAL STATUS LIKE 'wsrep_local_state_comment';
SHOW GLOBAL STATUS LIKE 'wsrep_ready';
"
```

### SST failure

Check:

- TCP 4444 and 4568 between nodes.
- TCP/UDP 4567 between nodes.
- `xtrabackup --version`.
- `wsrep_sst_method=xtrabackup-v2`.
- `wsrep_sst_auth` matches on all nodes.
- SST user privileges.
- Certificate access and PXC encryption configuration.
- `journalctl -u mysql` and MySQL error log.

### DB VIP missing

```bash
systemctl status keepalived --no-pager
journalctl -u keepalived -n 100 --no-pager
/usr/local/bin/chk_pxc.sh
ip -4 address show ens18
```

### CloudStack database connection error

```bash
mysql -h 192.168.102.59 -uroot -p -e "SELECT VERSION();"
grep -E '^(db\.cloud\.host|db\.cloud\.port|db\.cloud\.name)' /etc/cloudstack/management/db.properties
tail -n 100 /var/log/cloudstack/management/management-server.log
```

### Ceph host/network issue

```bash
ip -br address
ip route
ping -c 3 100.97.0.61
ceph -s
ceph orch host ls
ceph orch device ls
```

---

## 21. Critical do-not-do list

- Do not start MariaDB again after PXC package replacement begins.
- Do not run `apt autoremove` during this migration.
- Do not delete `/root/mariadb-backup` or NFS backups until final validation and an independent backup exists.
- Do not copy MariaDB's `mysql` system schema into PXC.
- Do not bootstrap more than one PXC node at the same time.
- Do not start csnode2/csnode3 before csnode1 has a healthy Primary component.
- Do not expose SST, database, Ceph, or dashboard passwords in shared logs.
- Do not format `/dev/sdb` or `/dev/sdc` until the Ceph OSD phase and disk identity checks.
- Do not overwrite netplan or change the existing interfaces without console access and a verified rollback.
- Do not invent CloudStack public/guest VLANs, gateway, pod range, or bridge names. Confirm the actual network design first.
- Do not remove temporary NFS until CloudStack confirms all required data has moved to Ceph.

---

## 22. Official documentation

Use the documentation matching the exact software release installed:

- Percona XtraDB Cluster 8.4 — Ubuntu/Debian installation: https://docs.percona.com/percona-xtradb-cluster/8.4/apt.html
- Percona XtraDB Cluster 8.4 — configure Ubuntu nodes: https://docs.percona.com/percona-xtradb-cluster/8.4/configure-cluster-ubuntu.html
- Percona XtraDB Cluster 8.4 — official documentation index: https://docs.percona.com/percona-xtradb-cluster/8.4/
- Apache CloudStack 4.23 Installation Guide: https://docs.cloudstack.apache.org/en/latest/installguide/
- Apache CloudStack 4.23 KVM host guide: https://docs.cloudstack.apache.org/en/latest/installguide/hypervisor/kvm.html
- Ceph documentation: https://docs.ceph.com/

---

## 23. Recommended execution order for the current lab

1. Finish the package-only download on csnode2.
2. Copy the complete package cache to the NFS staging directory.
3. Verify package checksums on csnode1 and csnode3.
4. Install PXC packages on all three nodes while MySQL remains masked.
5. Preserve/rename the old MariaDB datadirs and create clean PXC datadirs.
6. Configure PXC consistently and verify encryption/certificate setup.
7. Bootstrap csnode1 only.
8. Join csnode2, then csnode3; verify cluster size 3.
9. Configure a PXC-specific Keepalived health check and restore DB VIP `.59`.
10. Verify temporary NFS.
11. Initialize CloudStack 4.23 database through DB VIP `.59` and start Management Server on csnode1.
12. Finalize CloudStack KVM bridge/public/guest VLAN design before adding hosts and creating the zone.
13. Deploy Ceph using `100.97.0.0/24`.
14. Add Ceph RBD primary storage and optionally CephFS/NFS-Ganesha secondary storage.
15. Migrate from temporary NFS only after Ceph storage is verified.

**Checkpoint rule:** Complete and verify each numbered stage before moving to the next. If a command produces an error, stop at that stage and inspect the logs; do not continue with later stages.
