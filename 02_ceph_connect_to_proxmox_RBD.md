## 1. Architecture overview

This document describes a **clean separation model**:

* **Ceph cluster** — deployed and managed via `cephadm`
* **Proxmox VE** — hypervisor, using Ceph only as a storage backend

Key principles:

* Proxmox does **not** run Ceph daemons
* Proxmox does **not** manage Ceph
* Proxmox acts as a **restricted RBD client**

This architecture is widely used in production environments.

---

## 2. Why NOT to use Proxmox-built Ceph

Proxmox provides a built-in Ceph installer (`pveceph`), which assumes:

* Ceph daemons run directly on Proxmox nodes
* Proxmox owns MON / OSD / MGR lifecycle

This guide intentionally avoids `pveceph` because:

* `cephadm` is the upstream-recommended deployment method
* Ceph lifecycle is independent from hypervisors
* upgrades and troubleshooting are safer

> ⚠️ **Never click** "Install Ceph" in Proxmox UI when using an external cluster.

---

## 3. Ceph cluster assumptions

The Ceph cluster is already deployed via `cephadm` and provides:

* 3 MON quorum
* initialized RBD pool
* `msgr2` enabled (default)

Example MON addresses:

```
10.101.2.120
10.101.2.121
10.101.2.122
```

---

## 4. Creating a Proxmox RBD client (on Ceph)

All administrative actions are performed **on a Ceph node**.

```bash
cephadm shell
```

Create a dedicated restricted client:

```bash
ceph auth get-or-create client.proxmox \
  mon 'profile rbd' \
  osd 'profile rbd pool=rbd'
```

Save:

* generated key
* cluster FSID (`ceph fsid`)

> **Why:** Proxmox must never use `client.admin`. Least privilege is mandatory.

---

## 5. Preparing Proxmox VE (clean state)

### 5.1 Ensure Proxmox does NOT run Ceph

```bash
pveceph status
```

Expected:

```
no ceph cluster configured
```

If Proxmox previously had Ceph installed, it must be fully purged first.

---

### 5.2 Install only Ceph client tools

```bash
apt update
apt install -y ceph-common
```

Do NOT install Ceph daemons on Proxmox.

---

## 6. Ceph configuration on Proxmox

### 6.1 /etc/ceph/ceph.conf

```ini
[global]
fsid = <FSID_FROM_CEPH>
mon_host = [v2:10.101.2.120:3300,v1:10.101.2.120:6789] \
           [v2:10.101.2.121:3300,v1:10.101.2.121:6789] \
           [v2:10.101.2.122:3300,v1:10.101.2.122:6789]

auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required  = cephx
```

> **Critical:** missing `v2:` prefixes may cause `handle_auth_bad_method` errors.

---

### 6.2 Proxmox client keyring

```bash
cat > /etc/ceph/ceph.client.proxmox.keyring <<EOF
[client.proxmox]
key = <KEY_FROM_CEPH>
EOF

chmod 600 /etc/ceph/ceph.client.proxmox.keyring
```

---

### 6.3 Connectivity test (MANDATORY)

```bash
ceph -s --id proxmox
```

This command must succeed before continuing.

---

## 7. Adding RBD storage to Proxmox

Remove any broken attempts:

```bash
pvesm remove ceph-rbd
```

Add storage:

```bash
pvesm add rbd ceph-rbd \
  --monhost "10.101.2.120 10.101.2.121 10.101.2.122" \
  --pool rbd \
  --username proxmox \
  --keyring /etc/ceph/ceph.client.proxmox.keyring \
  --content images,rootdir \
  --krbd 0
```

Why this matters:

* `--krbd 0` → librbd (recommended)
* explicit keyring avoids admin fallback

---

## 8. Validation

```bash
pvesm status
```

Expected:

```
ceph-rbd   rbd   active
```

```bash
rbd ls rbd --id proxmox
```

Test VM creation and live migration.

---

## 9. Why Proxmox Ceph UI is empty

Proxmox shows:

> "Ceph is not installed on this node"

This is expected when using an external cephadm cluster.

Do NOT attempt to fix this by installing Ceph via Proxmox UI.

---

## 10. Monitoring responsibilities

### Ceph nodes

```bash
cephadm shell
ceph -s
ceph osd tree
ceph osd perf
ceph health detail
```

### Proxmox nodes

```bash
ceph -s --id proxmox
rbd ls rbd --id proxmox
```

---

## 11. Common mistakes

* copying `client.admin` keyring to Proxmox
* running `pveceph init`
* installing Ceph via Proxmox UI
* using kernel RBD
* missing `v2:` in mon_host

---

## 12. Final notes

If Proxmox uses a restricted RBD client and Ceph is managed via `cephadm`, the setup is production-ready.
