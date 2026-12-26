# Ansible Kubernetes Cluster Provisioner

Portable Ansible project to build a **three-node kubeadm Kubernetes lab** on Ubuntu 22.04 LTS:
one control-plane node and two workers. Hostnames are set from inventory names.

> **Important version note:** Kubernetes minor releases are short-lived. This starter project uses an explicit version allow-list rather than silently selecting an arbitrary "latest" release. Before running, confirm that the selected minor is still supported and that its `pkgs.k8s.io` repository exists. Keep kubeadm, kubelet and kubectl on a compatible patch level. See the official release and package documentation linked below.

## Kubernetes version selection

Choose one of the three currently supported minor branches in `inventory/group_vars/all/main.yml`:

| Choice | Why choose it? |
|---|---|
| `1.36` | Oldest currently supported branch; useful starting point for practicing sequential upgrades. |
| `1.37` | Middle branch; useful for practicing a one-minor upgrade. |
| `1.38` | Newest supported branch; best for a fresh lab on the current release. |

As of **26 December 2026**, Kubernetes maintains the three most recent minor branches: 1.36, 1.37 and 1.38. This list changes as new minor releases arrive. The preflight playbook intentionally validates the allow-list; update it when refreshing the project against the official release schedule.

Example: to deploy 1.36, use:

```yaml
kubernetes_version: "1.36"
kubernetes_apt_channel: "v1.36"
```

Both settings must match. The playbook installs the latest available patch in that minor's official `pkgs.k8s.io` channel. It does not pin an old patch release. `kubeadm`, `kubelet`, and `kubectl` are held after installation to prevent unattended version drift.

**Upgrade practice:** Kubernetes upgrades must proceed one minor version at a time. For example, build 1.36, then upgrade to 1.37, then 1.38. Do not skip a minor version. Use the official kubeadm upgrade guide and version-skew policy; changing the install variable and rerunning `site.yml` is not an upgrade procedure.

Official references:
- https://kubernetes.io/releases/
- https://kubernetes.io/releases/version-skew-policy/
- https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/

## Requirements

- Three Ubuntu Server 22.04 LTS VMs.
- At least 2 vCPU and 4 GB RAM per VM; 15 GB free root disk recommended (more for workloads).
- Static/reserved IP addresses and bidirectional node-to-node connectivity.
- SSH account with passwordless sudo, or credentials stored in Ansible Vault.
- Ansible Core 2.10.8 or newer (compatibility depends on the installed collections).
- The Kubernetes package installation task omits `allow_downgrade` for compatibility with older Ansible versions.
- Outbound internet from VMs to Ubuntu and Kubernetes package repositories and the Calico manifest host.
- sshpass is required on the Ansible controller. It is not required on Kubernetes nodes. It is not needed when using SSH public-key authentication. If you are on ubuntu or RHEL you may use below commands.


## Controller Setup

Ansible runs on the **controller machine** (the machine from which you execute the playbooks). Ansible does not need to be installed on the Kubernetes nodes.

The following commands are installation examples for Ubuntu 22.04/24.04 and RHEL 9/10 controllers. The Kubernetes managed nodes in this project are Ubuntu Server 22.04 LTS.

### 1. Install Git and Ansible

**Ubuntu 22.04 / Ubuntu 24.04**

Install Git, Python and the Ansible package from the official Ansible PPA:

```bash
sudo apt update
sudo apt install -y git python3 python3-pip software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
```

**RHEL 9 / RHEL 10**

Ensure the system is registered and the required BaseOS and AppStream repositories are enabled.

```bash
sudo dnf install -y git python3 python3-pip ansible-core
```

> Note: The Ansible version provided by distribution repositories can vary. Check the installed version and the project's compatibility requirements before proceeding.

### 2. Verify the installation

```bash
git --version
python3 --version
ansible --version
ansible-galaxy --version
```

### 3. Clone the repository

```bash
git clone https://github.com/rhcayadav/ansible-kubernetes-cluster.git
cd ansible-kubernetes-cluster
```

Run the remaining commands from the repository root directory.

### 4. Install the required Ansible collections

```bash
ansible-galaxy collection install -r requirements.yml
```

### 5. Optional: Install sshpass

If you use password-based SSH authentication instead of SSH keys, install `sshpass` on the controller.

Ubuntu:

```bash
sudo apt install -y sshpass
```

On RHEL 9/10, install `sshpass` from an approved repository that provides it, such as EPEL where applicable.

SSH key authentication does not require `sshpass`.



This is a **single-control-plane lab**, not an HA or production-ready design. A 4 GB master can be tight; 8 GB is preferable.

## Quick start

1. Clone the repository and install the collection:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. Edit `inventory/hosts.yml`. The inventory hostnames become the Linux hostnames. Replace sample IPs and SSH users.

3. Edit `inventory/group_vars/all/main.yml`. Pick an eligible Kubernetes minor. Ensure `control_plane_endpoint` is the master's reachable IP or a DNS name resolving from every node.

4. Authentication:
   - Preferred: set up SSH public-key authentication and omit passwords.
   - Password option: copy `inventory/group_vars/all/vault.yml.example` to `inventory/group_vars/all/vault.yml`, edit it, then encrypt it:

     ```bash
     ansible-vault encrypt inventory/group_vars/all/vault.yml
     ```

   Never commit an unencrypted credentials file or Vault password.

5. Test access and preflight:

   ```bash
   ansible all -m ping --ask-vault-pass
   ansible-playbook playbooks/preflight.yml  --ask-vault-pass
   ```

   For SSH-key auth without a vault file, omit `--ask-vault-pass`.

6. Deploy:

   ```bash
   ansible-playbook playbooks/site.yml --ask-vault-pass
   ```

   For SSH-key auth without a vault file, omit `--ask-vault-pass`.

7. Verify on the control plane:

   ```bash
   ssh <ssh-user>@<control-plane-ip> 'sudo kubectl get nodes -o wide'
   ssh <ssh-user>@<control-plane-ip> 'sudo kubectl get pods -A'
   ```

## Local kubeconfig

For convenient local kubectl use, securely copy `/etc/kubernetes/admin.conf` from the control-plane to your controller and save it as `.kube/config` (the directory is gitignored). Treat this file as a cluster-admin credential. Do not publish it or commit it.

## Network ports

Ensure your VM firewall / security group permits the Kubernetes control-plane and node traffic. At minimum, allow TCP 6443 from cluster nodes to the API server, TCP 10250 between control-plane and nodes, and the Calico networking ports appropriate to the selected Calico mode. Consult the Calico requirements for the chosen release. Do not expose the API server publicly.

## Re-running and upgrades

The deployment is designed to be mostly idempotent, but changing the Kubernetes minor is **not** a simple variable flip. Use the official kubeadm upgrade procedure:
1. Back up important manifests and etcd data.
2. Upgrade the control plane with `kubeadm upgrade plan` and `kubeadm upgrade apply`.
3. Upgrade kubelet/kubectl packages on the control plane.
4. Upgrade workers one at a time using `kubectl drain`, package upgrades, kubeadm/kubelet steps, and `kubectl uncordon`.
5. Follow the official version-skew policy and never skip minor versions.

This project holds kube packages to avoid unattended version drift. A dedicated upgrade playbook is a sensible next enhancement; do not use `site.yml` as an upgrade mechanism.

## Reset (DESTRUCTIVE)

The reset playbook removes Kubernetes node state. Review it before running. It prompts for `RESET` per host:

```bash
ansible-playbook playbooks/reset-cluster.yml  --ask-vault-pass
```

It does not uninstall containerd or Kubernetes packages, and it does not erase application data outside the listed Kubernetes directories. Back up anything important first.

## Design / customization

- `roles/common`: OS preparation, swap, modules and sysctl.
- `roles/hostname`: hostname and `/etc/hosts`.
- `roles/containerd`: containerd runtime and systemd cgroups.
- `roles/kubernetes`: official `pkgs.k8s.io` apt repo and Kubernetes packages.
- `roles/control_plane`: kubeadm init and join-token generation.
- `roles/network_plugin`: Calico deployment.
- `roles/worker`: worker join.
- `playbooks/preflight.yml`: OS, CPU, memory and disk checks.

## Security notes

- Use a dedicated non-root SSH account and sudo.
- Prefer SSH keys; use Ansible Vault for passwords.
- Do not paste VM passwords into GitHub, chat, inventory plaintext, or issue trackers.
- `admin.conf` is cluster-admin access. Protect it like a password.
- Review manifests and upstream URLs before applying them.
