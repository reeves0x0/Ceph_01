# Ceph 3-node cluster on Debian 13 (cephadm)

> Best practices: RBD for VM + CephFS for shared storage
> Deployment via **cephadm** with containerized daemons (Podman)

---

## Architecture

* 3 × Debian 13 nodes
* 3 × MON (quorum)
* 2 × MGR
* OSD layout per node:

  * `/dev/sdb` → RBD (VM storage)
  * `/dev/sdc` → CephFS (shared storage)
* Replication: **size=3**, **min_size=2**
* Failure domain: **host**
* Network: single subnet `10.101.2.0/24`

---

## Nodes

| Hostname | IP           |
| -------- | ------------ |
| ceph-01  | 10.101.2.120 |
| ceph-02  | 10.101.2.121 |
| ceph-03  | 10.101.2.122 |

---

## 1. Prepare all nodes

```bash
hostnamectl set-hostname ceph-0X
apt update
apt install -y chrony lvm2 curl ca-certificates openssh-server podman
systemctl enable --now chrony

timedatectl
```

Ensure passwordless SSH from `ceph-01` to other nodes.

---

## 2. Bootstrap cluster (ceph-01)

> Recommended release: **reef** (stable).
> `squid` is bleeding-edge and suitable for labs only.

```bash
curl -L https://github.com/ceph/ceph/raw/main/src/cephadm/cephadm -o cephadm
chmod +x cephadm
mv cephadm /usr/local/bin/

cephadm bootstrap --mon-ip 10.101.2.120
```

```bash
cephadm shell
ceph -s
```

---

## 3. Add hosts to cluster

```bash
scp /etc/ceph/ceph.pub root@ceph-02:/root/
scp /etc/ceph/ceph.pub root@ceph-03:/root/

ssh-copy-id -f -i /etc/ceph/ceph.pub root@10.101.2.121
ssh-copy-id -f -i /etc/ceph/ceph.pub root@10.101.2.122
```

```bash
ceph orch host add ceph-02 10.101.2.121
ceph orch host add ceph-03 10.101.2.122
ceph orch host ls
```

---

## 4. MON and MGR placement

```bash
ceph orch apply mon --placement="3 ceph-01 ceph-02 ceph-03"
ceph orch apply mgr --placement="2 ceph-01 ceph-02"

ceph quorum_status
```

---

## 5. OSD deployment

> Disks must be **empty**, **unmounted**, and **without partitions**.

```bash
ceph orch device ls
```

### RBD disks

```bash
ceph orch daemon add osd ceph-01:/dev/sdb
ceph orch daemon add osd ceph-02:/dev/sdb
ceph orch daemon add osd ceph-03:/dev/sdb
```

### CephFS disks

```bash
ceph orch daemon add osd ceph-01:/dev/sdc
ceph orch daemon add osd ceph-02:/dev/sdc
ceph orch daemon add osd ceph-03:/dev/sdc
```

```bash
ceph osd tree
```

---

## 6. Device classes and CRUSH rules

> Device class alone is only a label. Separate CRUSH rules are mandatory.

### Remove default HDD class

```bash
for i in {0..5}; do ceph osd crush rm-device-class osd.$i; done
```

### Assign classes

```bash
ceph osd crush set-device-class rbd osd.0
ceph osd crush set-device-class rbd osd.1
ceph osd crush set-device-class rbd osd.2

ceph osd crush set-device-class fs osd.3
ceph osd crush set-device-class fs osd.4
ceph osd crush set-device-class fs osd.5
```

### Create CRUSH rules (failure-domain = host)

```bash
ceph osd crush rule create-replicated replicated_rbd default host rbd
ceph osd crush rule create-replicated replicated_fs default host fs
```

---

## 7. RBD pool (VM storage)

```bash
ceph osd pool create rbd 32
ceph osd pool application enable rbd rbd
ceph osd pool set rbd crush_rule replicated_rbd
ceph osd pool set rbd size 3
ceph osd pool set rbd min_size 2

rbd pool init rbd
```

---

## 8. CephFS (shared storage)

```bash
ceph osd pool create cephfs_metadata 32
ceph osd pool create cephfs_data 64

ceph osd pool application enable cephfs_metadata cephfs
ceph osd pool application enable cephfs_data cephfs

ceph osd pool set cephfs_metadata crush_rule replicated_fs
ceph osd pool set cephfs_data crush_rule replicated_fs

ceph osd pool set cephfs_metadata size 3
ceph osd pool set cephfs_data size 3
ceph osd pool set cephfs_metadata min_size 2
ceph osd pool set cephfs_data min_size 2
```

```bash
ceph fs new cephfs cephfs_metadata cephfs_data
```

### MDS deployment

```bash
ceph orch apply mds cephfs --placement="2 ceph-01 ceph-02"
```

```bash
ceph fs status
```

---

## 9. Client authentication

### RBD client

```bash
ceph auth get-or-create client.vm \
  mon 'profile rbd' \
  osd 'profile rbd pool=rbd'
```

### CephFS client

```bash
ceph auth get-or-create client.cephfs \
  mon 'allow r fsname=cephfs' \
  osd 'allow rw pool=cephfs_data' \
  mds 'allow rw'
```

---

## 10. Dashboard

```bash
ceph mgr module enable dashboard
ceph dashboard create-self-signed-cert
ceph dashboard set-login-credentials admin -i admin_dashboard.txt
```

Access:

```
https://10.101.2.120:8443
```

Optional binding:

```bash
ceph config set mgr mgr/dashboard/server_addr 0.0.0.0
ceph config set mgr mgr/dashboard/server_port 8443
ceph mgr restart
```

---

## 11. Autoscaler (recommended)

```bash
ceph mgr module enable pg_autoscaler
ceph osd pool set rbd pg_autoscale_mode on
ceph osd pool set cephfs_data pg_autoscale_mode on
ceph osd pool set cephfs_metadata pg_autoscale_mode on
```

---

## Next

* Proxmox VE integration (RBD)
* Kubernetes CSI (RBD + CephFS)
* Performance tuning
* Failure & recovery scenarios

---

**Status:** production-ready baseline
