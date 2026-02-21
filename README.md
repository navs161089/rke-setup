# RKE2 Cluster Setup with Ansible

Ansible automation to provision a two-node [RKE2](https://github.com/rancher/rke2) (Rancher Kubernetes Engine 2) cluster.
Compatible with **Rancher v2.13.2** (Kubernetes v1.32+).

> Migrated from RKE1 (EOL July 2025). RKE2 bundles its own containerd — no Docker installation required.

| Role | IP |
|---|---|
| Control plane + etcd | `192.168.64.2` |
| Worker | `192.168.64.3` |

---

## Prerequisites

### On the Ansible controller (your local machine)
- Ansible ≥ 2.15 (`pip3 install ansible`)
- SSH key already authorised on both nodes (passwordless login)
- `ngadmin` user has passwordless `sudo` on both nodes

### On the nodes
- Ubuntu 24.04 LTS (Noble) — aarch64 or amd64
- Outbound internet access (to pull RKE2 install script and images)

---

## Project Structure

```
rke-updated/
├── ansible.cfg                          # Ansible defaults
├── site.yml                             # Main playbook entry point (3 plays)
├── .gitignore
├── inventory/
│   └── hosts.ini                        # Node IPs and groups
├── group_vars/
│   └── all.yml                          # Tunable variables (versions, CIDRs, etc.)
└── roles/
    ├── prerequisites/
    │   └── tasks/main.yml               # Kernel modules, sysctl, swap disable
    ├── rke2_server/
    │   ├── tasks/main.yml               # RKE2 server install, start, kubeconfig
    │   └── templates/
    │       └── config.yaml.j2           # /etc/rancher/rke2/config.yaml (server)
    └── rke2_agent/
        ├── tasks/main.yml               # RKE2 agent install and join
        └── templates/
            └── config.yaml.j2           # /etc/rancher/rke2/config.yaml (agent)
```

---

## Configuration

All tunables are in [group_vars/all.yml](group_vars/all.yml):

| Variable | Default | Description |
|---|---|---|
| `rke2_user` | `ngadmin` | SSH user on all nodes |
| `rke2_version` | `v1.32.6+rke2r1` | RKE2 version (sets Kubernetes version) |
| `network_plugin` | `canal` | CNI plugin (`canal`, `calico`, `cilium`) |
| `cluster_name` | `rke2-cluster` | Cluster display name |
| `cluster_cidr` | `10.42.0.0/16` | Pod network CIDR |
| `service_cidr` | `10.43.0.0/16` | Service network CIDR |
| `rke2_config_dir` | `/etc/rancher/rke2` | RKE2 config directory on nodes |
| `rke2_data_dir` | `/var/lib/rancher/rke2` | RKE2 data directory on nodes |

To add or remove nodes, edit [inventory/hosts.ini](inventory/hosts.ini) and re-run the playbook.

---

## Usage

```bash
# Install Ansible (if not already installed)
pip3 install ansible

# Verify SSH connectivity
ansible rke2_nodes -m ping

# Dry-run (no changes applied)
ansible-playbook site.yml --check

# Full deployment
ansible-playbook site.yml
```

After a successful run, `kubectl` is configured on the master at `~ngadmin/.kube/config`
and the RKE2 kubectl binary is available at `/var/lib/rancher/rke2/bin/kubectl`.

```bash
# Verify from the master node
ssh ngadmin@192.168.64.2 kubectl get nodes
```

---

## What Gets Installed

### On all nodes (`prerequisites` role)
- Required packages: `nfs-common`, `open-iscsi`, `iptables`, `curl`, etc.
- Kernel modules: `br_netfilter`, `overlay`, `nf_conntrack` (persisted via `/etc/modules-load.d/rke2.conf`)
- sysctl tuning for Kubernetes networking (`/etc/sysctl.d/rke2.conf`)
- Swap disabled permanently

### On the master only (`rke2_server` role)
- RKE2 server binary installed via official install script
- `/etc/rancher/rke2/config.yaml` rendered from template
- `rke2-server` systemd service enabled and started
- Node join token read from `/var/lib/rancher/rke2/server/node-token`
- `~/.kube/config` configured for `ngadmin`
- RKE2 bin directory added to `PATH`

### On workers (`rke2_agent` role)
- RKE2 agent binary installed via official install script
- `/etc/rancher/rke2/config.yaml` rendered with server address and join token
- `rke2-agent` systemd service enabled and started

---

## How the Node Join Token Is Shared

The `rke2_server` role reads the token from the master and stores it as an Ansible host
fact (`rke2_node_token`). The `rke2_agent` role retrieves it via `hostvars` in the agent
config template — no manual token copying required.

---

## Key Differences from RKE1

| | RKE1 (old) | RKE2 (this repo) |
|---|---|---|
| Container runtime | Docker CE (separate install) | Bundled containerd |
| Kubernetes | v1.28.10 | v1.32.x |
| Rancher support | EOL — unsupported in Rancher v2.12+ | Supported in Rancher v2.13.2 |
| Install method | `rke up` | systemd services via install script |
| Kubeconfig location | `~/rke/kube_config_cluster.yml` | `/etc/rancher/rke2/rke2.yaml` |
| API server port | 6443 | 6443 |
| Agent join port | N/A | 9345 |

---

## Sensitive Files

The following files are excluded from version control via `.gitignore`:

| File | Contains |
|---|---|
| `rke2.yaml` / `*.kubeconfig` | Cluster admin kubeconfig (credentials) |
| `.vault_pass*` | Ansible vault password files |
| `secrets.yml` / `vault.yml` | Secret variable files |

Never commit these to source control.
