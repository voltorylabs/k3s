# Dynamic HA K3s Cluster Deployment (Ansible)

Idempotent Ansible playbook for deploying a dynamically scaled, highly available **K3s** Kubernetes cluster across heterogeneous Debian/Ubuntu machines (e.g., SSD-backed mini PCs and older laptops), complete with **kube-vip**, **MetalLB**, and **Longhorn** storage.

## Architecture & Dynamic Rules

### Control-Plane Quorum & VIP Adaptation
Before modifying any host, the playbook validates the `[control_plane]` inventory group:

| `[control_plane]` Count | Behavior |
| :--- | :--- |
| **0 or Even (2, 4, …)** | **Fails immediately** with an actionable error instructing you to move a host to `[workers]` or add another control-plane node. |
| **1 (Single-Server)** | Deploys single-node K3s server without `--cluster-init` or `kube-vip`. Workers and local `kubeconfig` connect directly to that host's static IP. |
| **3, 5, … (Odd HA)** | Initializes `control_plane[0]` with `--cluster-init` (embedded etcd), deploys **kube-vip** (ARP + leader election) on the configured VIP, joins remaining `control_plane` nodes serially via the VIP, and points all workers and local `kubeconfig` to the VIP. |

### Heterogeneous Hardware Adaptation
- **Network Interfaces**: Primary NIC is auto-detected per host via `ansible_default_ipv4.interface` (with optional per-host override `k3s_network_interface`). When control-plane nodes have differing NIC names, `kube-vip` omits a fixed `vip_interface` so each control-plane node binds its own default-route interface.
- **Laptop Lid Handling**: Checks `/sys/class/power_supply/BAT*`. If present, sets `HandleLidSwitch=ignore`, `HandleLidSwitchExternalPower=ignore`, and `HandleLidSwitchDocked=ignore` in `/etc/systemd/logind.conf` and restarts `systemd-logind`.
- **Disk Type Detection & Longhorn SSD Preference**:
  - Inspects `/sys/block/*/queue/rotational` (prioritizing the root filesystem's backing physical device and falling back across physical disks) to label nodes `disk-type=ssd` or `disk-type=hdd`.
  - Longhorn default replica count is capped at `min(2, total_nodes)`.
  - When mixed SSD and HDD nodes exist:
    - If `ssd_nodes >= longhorn_default_replica_count`, the default `longhorn` StorageClass uses `ssd` node/disk selectors (`longhorn-any` is also created for optional HDD usage).
    - If `ssd_nodes < longhorn_default_replica_count`, the default `longhorn` StorageClass remains unpinned so all replicas can schedule, while `longhorn-ssd` is created for SSD-pinned volumes.

---

## Project Layout

```text
.
├── ansible.cfg
├── inventory.ini.example
├── group_vars/
│   └── all.yml
├── site.yml
└── roles/
    ├── common/           # OS prep, swapoff, packages, lid switch, disk/NIC detection
    ├── k3s_server/       # Control-plane K3s server + kube-vip (HA mode)
    ├── k3s_agent/        # Worker K3s agent join + hardware labels
    └── cluster_addons/   # Labels/annotations, Helm, MetalLB, Longhorn, kubeconfig, health checks
```

---

## Prerequisites

1. **Control Machine (local)**:
   - Ansible (`ansible-core >= 2.14`, uses only `ansible.builtin` modules — no external collections required).
   - `openssl` (used if auto-generating `.k3s_token`).
   - SSH key-based access to all target nodes with passwordless `sudo` (or pass `--ask-become-pass`).
2. **Target Nodes**:
   - Debian or Ubuntu Linux with static LAN IP addresses configured.
   - Internet access (to download K3s, Helm, container images, and apt packages).
   - An unused static IP on the same L2 subnet for `k3s_control_plane_vip` (when `control_plane >= 3`) and a free range for `metallb_ip_pool`.

---

## Quick Start

1. **Create your inventory from the template**:
   ```bash
   cp inventory.ini.example inventory.ini
   ```
   Edit `inventory.ini` with your mini PCs under `[control_plane]` and laptops/extra nodes under `[workers]`.

2. **Configure network and cluster variables** in [`group_vars/all.yml`](group_vars/all.yml):
   ```yaml
   k3s_control_plane_vip: "192.168.1.100"
   metallb_ip_pool: "192.168.1.200-192.168.1.220"
   ```

3. **Provide a K3s cluster token (optional)**:
   - Export via environment variable:
     ```bash
     export K3S_TOKEN="my-strong-cluster-secret"
     ```
   - Or store encrypted in `group_vars/all.yml` using `ansible-vault`.
   - Or leave unset: the playbook reads `/var/lib/rancher/k3s/server/node-token` if the cluster already exists, or generates and persists a random token in `.k3s_token` (`0600`) for idempotent re-runs.

4. **Run the playbook**:
   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```

5. **Use your cluster locally**:
   ```bash
   export KUBECONFIG=./kubeconfig
   kubectl get nodes -o wide --show-labels
   kubectl get sc
   ```

---

## Idempotency & Day-2 Operations

- **Safe Re-runs**: Re-running `ansible-playbook -i inventory.ini site.yml` skips already-installed binaries, leaves disabled swap/fstab untouched, preserves the existing cluster token, converges node labels/annotations, and runs `helm upgrade --install` cleanly.
- **Adding Worker Nodes**: Add new hosts under `[workers]` in `inventory.ini` and re-run `site.yml` (or `--tags validate,base,token,workers,addons`).
- **Targeted Tags**:
  - `validate` — Quorum & variable checks only
  - `base` / `common` — OS prep & hardware detection
  - `control_plane` — K3s servers & `kube-vip`
  - `workers` — K3s agents
  - `addons` / `metallb` / `longhorn` / `kubeconfig` / `verify` — Addons, kubeconfig fetch, and readiness assertions
