## 12. CephFS + Proxmox VE (shared filesystem)

This section describes how to integrate **CephFS** with Proxmox VE when using an **external cephadm-managed Ceph cluster**.

Unlike RBD (block storage for VM disks), **CephFS provides a shared POSIX filesystem** that can be mounted on all Proxmox nodes simultaneously.

Typical use cases:

* ISO images (`iso`)
* VM templates (`vztmpl`)
* snippets
* LXC root filesystems (`rootdir`)
* shared data between nodes

---

## 12.1 CephFS prerequisites (on Ceph cluster)

All actions in this subsection are performed **on Ceph nodes**.

Ensure that:

* CephFS is already created
* at least one active MDS exists

Check status:

```bash
cephadm shell
ceph fs status
```

Expected:

* 1 active MDS
* 1 or more standby MDS

---

## 12.2 Create a dedicated CephFS client (on Ceph)

Create a restricted client for Proxmox CephFS access:

```bash
ceph auth get-or-create client.proxmox-cephfs \
  mon 'allow r fsname=cephfs' \
  mds 'allow rw fsname=cephfs' \
  osd 'allow rw pool=cephfs_data'
```

Why:

* avoids using `client.admin`
* limits access strictly to CephFS
* follows least-privilege model

Save the generated key.

---

## 12.3 CephFS configuration on Proxmox

### 12.3.1 Ceph config

Reuse the existing `/etc/ceph/ceph.conf` used for RBD.

No additional changes are required.

---

### 12.3.2 CephFS client keyring

```bash
cat > /etc/ceph/ceph.client.proxmox-cephfs.keyring <<EOF
[client.proxmox-cephfs]
key = <KEY_FROM_CEPH>
EOF

chmod 600 /etc/ceph/ceph.client.proxmox-cephfs.keyring
```

---

## 12.4 Adding CephFS storage to Proxmox

Add CephFS storage via CLI (recommended):

```bash
pvesm add cephfs cephfs-shared \
  --monhost "10.101.2.120 10.101.2.121 10.101.2.122" \
  --username proxmox-cephfs \
  --keyring /etc/ceph/ceph.client.proxmox-cephfs.keyring \
  --fs-name cephfs \
  --content iso,vztmpl,snippets,rootdir
```

Why CLI:

* avoids UI ambiguity
* explicit auth handling
* deterministic configuration

---

## 12.5 Validation

```bash
pvesm status
```

Expected:

```
cephfs-shared   cephfs   active
```

Test:

* upload ISO
* create template
* verify visibility from another Proxmox node

---

## 12.6 CephFS vs RBD in Proxmox

| Feature           | RBD          | CephFS |
| ----------------- | ------------ | ------ |
| VM disks          | ✅            | ❌      |
| Live migration    | ✅            | ❌      |
| Shared filesystem | ❌            | ✅      |
| ISO/templates     | ❌            | ✅      |
| LXC rootfs        | ⚠️ (limited) | ✅      |

Use both together for a complete storage setup.

---

## 13. Final notes

* RBD and CephFS serve different purposes
* both should coexist in production
* Proxmox remains a client-only consumer
* Ceph administration stays outside Proxmox

This separation provides a clean, scalable, and supportable architecture.
