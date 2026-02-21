# RKE Cluster Setup with Ansible

Ansible automation to provision a two-node [RKE](https://github.com/rancher/rke) (Rancher Kubernetes Engine) cluster.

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
- Outbound internet access (to pull Docker images and GitHub binaries)

---

## Project Structure

```
rke-setup/
├── ansible.cfg                        # Ansible defaults
├── site.yml                           # Main playbook entry point
├── .gitignore
├── inventory/
│   └── hosts.ini                      # Node IPs and groups
├── group_vars/
│   └── all.yml                        # Tunable variables (versions, etc.)
└── roles/
    ├── prerequisites/
    │   └── tasks/main.yml             # Kernel modules, sysctl, swap disable
    ├── docker/
    │   ├── tasks/main.yml             # Docker CE install (pinned to 26.x)
    │   └── handlers/main.yml          # Restart Docker on config change
    └── rke/
        ├── tasks/main.yml             # RKE binary, cluster bootstrap, kubectl
        └── templates/
            └── cluster.yml.j2         # RKE cluster manifest (Jinja2)
```

---

## Configuration

All tunables are in [group_vars/all.yml](group_vars/all.yml):

| Variable | Default | Description |
|---|---|---|
| `rke_user` | `ngadmin` | SSH user on all nodes |
| `rke_version` | `v1.5.10` | RKE binary version |
| `kubernetes_version` | `v1.28.10-rancher1-1` | K8s version deployed by RKE |
| `network_plugin` | `canal` | CNI plugin (`canal`, `flannel`, `calico`) |
| `cluster_name` | `rke-cluster` | Cluster display name |
| `docker_version_string` | `5:26.1.4-...` | Pinned Docker CE version |
| `rke_cluster_dir` | `/home/ngadmin/rke` | Working directory on master |

To add or remove nodes, edit [inventory/hosts.ini](inventory/hosts.ini) and re-run the playbook.

---

## Usage

```bash
# Install Ansible (if not already installed)
pip3 install ansible

# Verify SSH connectivity
ansible rke_nodes -m ping

# Dry-run (no changes applied)
ansible-playbook site.yml --check

# Full deployment
ansible-playbook site.yml
```

After a successful run, `kubectl` is configured on the master at `~ngadmin/.kube/config`.

```bash
# Verify from the master node
ssh ngadmin@192.168.64.2 kubectl get nodes
```

---

## What Gets Installed

### On all nodes (`prerequisites` + `docker` roles)
- Required packages: `nfs-common`, `open-iscsi`, `curl`, etc.
- Kernel modules: `br_netfilter`, `overlay`, `ip_conntrack` (persisted via `/etc/modules-load.d/`)
- sysctl tuning for Kubernetes networking
- Swap disabled permanently
- Docker CE `26.1.4` (pinned and held — see compatibility note below)

### On the master only (`rke` role)
- `kubectl` (matching the K8s version)
- `rke` binary (architecture-aware: `amd64` or `arm64`)
- SSH key pair generated on master and distributed to all nodes
- `cluster.yml` rendered from template and `rke up` executed
- `~/.kube/config` configured for `ngadmin`

---

## Compatibility Notes

### Docker version pinned to 26.x

RKE v1.5.x embeds a Docker API **1.41** client. Docker **27+** raised the minimum accepted client API to **1.44**, making it incompatible with RKE v1.5.x. Ubuntu 24.04 (Noble) only ships Docker 26.x as the oldest available version, so Docker is pinned to `26.1.4` and the `--ignore-docker-version` flag is passed to `rke up` (RKE's own whitelist caps at 25.x, but the actual API interaction works fine).

If you switch to an OS that ships Docker 20.10.x or 24.x (e.g. Ubuntu 22.04), remove `--ignore-docker-version` and update `docker_version_string` accordingly.

### Architecture detection

Both the Docker repository URL and the RKE/kubectl binaries are selected dynamically based on `ansible_architecture` (`aarch64` → `arm64`, `x86_64` → `amd64`). No manual changes needed when running on either platform.

---

## Sensitive Files

The following files are excluded from version control via `.gitignore`:

| File | Contains |
|---|---|
| `kube_config_cluster.yml` | Cluster admin kubeconfig (credentials) |
| `cluster.rkestate` | Full cluster state including TLS certificates |
| `.vault_pass*` | Ansible vault password files |
| `secrets.yml` / `vault.yml` | Secret variable files |

Never commit these to source control.
