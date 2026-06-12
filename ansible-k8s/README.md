# Ansible Kubernetes Cluster

This directory contains the Ansible inventory and playbook used to provision a basic Kubernetes cluster with `kubeadm`.

The current playbook performs these main steps:

- Prepares all Kubernetes nodes.
- Disables swap and configures the required kernel/sysctl settings.
- Installs `containerd` as the container runtime.
- Installs `kubelet`, `kubeadm`, and `kubectl`.
- Initializes the control plane with `kubeadm init`.
- Installs the Calico CNI.
- Joins worker nodes to the cluster.

## Structure

```text
ansible-k8s/
├── ansible.cfg
├── hosts.ini
├── playbook.yaml
└── README.md
```

## Ansible Configuration

The `ansible.cfg` file sets local defaults for this directory:

```ini
[defaults]
inventory = hosts.ini
host_key_checking = False
retry_files_enabled = False
interpreter_python = auto_silent

[ssh_connection]
pipelining = True
```

This allows you to run the playbook from inside this directory without passing `-i hosts.ini` every time.

## Inventory

The `hosts.ini` file defines the nodes in the cluster:

- `k8s_control_plane`: the master/control plane node.
- `k8s_workers`: the worker nodes.
- `k8s_all`: a combined group containing both the control plane and workers.

Example:

```ini
[k8s_control_plane]
master ansible_host=192.168.1.1

[k8s_workers]
worker1 ansible_host=192.168.1.2
worker2 ansible_host=192.168.1.3
worker3 ansible_host=192.168.1.4
```

Before running the playbook, update the IP addresses, SSH user, and authentication method in `hosts.ini` for your environment.

Using SSH keys is recommended instead of storing passwords directly in the inventory.

## Requirements

The machine running Ansible needs:

- Ansible.
- SSH access to all nodes.
- `root` access or a user with `sudo` privileges.

The Kubernetes nodes need:

- Ubuntu/Debian with `apt`.
- Internet access to download packages and the Calico manifest.
- Stable hostnames and IP addresses.
- Swap must be allowed to be disabled.

## Important Variables

In `playbook.yaml`:

```yaml
pod_network_cidr: "192.168.0.0/16"
k8s_version: "1.35"
```

Notes:

- `pod_network_cidr` matches the default Calico configuration.
- `k8s_version` is used to add the Kubernetes repository from `pkgs.k8s.io`.

## Usage

From this directory:

```bash
cd ansible/ansible-k8s
ansible-playbook playbook.yaml
```

Or from the repository root:

```bash
ANSIBLE_CONFIG=ansible/ansible-k8s/ansible.cfg ansible-playbook ansible/ansible-k8s/playbook.yaml
```

You can also run from the repository root by passing the inventory explicitly:

```bash
ansible-playbook -i ansible/ansible-k8s/hosts.ini ansible/ansible-k8s/playbook.yaml
```

## Verify The Cluster

SSH into the control plane node and run:

```bash
kubectl get nodes
kubectl get pods -A
```

The cluster is healthy when:

- All nodes are in the `Ready` state.
- System pods in the `kube-system` namespace are running normally.
- Calico pods are not in `CrashLoopBackOff` or `Pending`.

## Re-running The Playbook

Some tasks in the playbook are idempotent, for example:

- `kubeadm init` does not run again if `/etc/kubernetes/admin.conf` already exists.
- Workers do not join again if `/etc/kubernetes/kubelet.conf` already exists.

However, some `shell` tasks may still overwrite repository or keyring files. Review carefully before re-running this playbook on an active cluster.

## Reset Cluster

This playbook does not include a cluster reset task. To rebuild from scratch, run the following commands manually on each node:

```bash
kubeadm reset -f
rm -rf /etc/kubernetes /var/lib/etcd /var/lib/kubelet /root/.kube
systemctl restart containerd
```

Then run the playbook again.

## Security Notes

- Do not commit real passwords in `hosts.ini`.
- Use SSH keys or Ansible Vault for sensitive values.
- Run this playbook only in a lab environment or in an environment with controlled network access.
