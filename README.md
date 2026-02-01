# Kubernetes Cluster Setup Guide (Debian 12 / Ubuntu)

This guide details the steps to set up a production-ready Kubernetes cluster using `containerd` as the container runtime. This configuration avoids version compatibility issues common with legacy Docker adapters (`cri-dockerd`).

## 📋 Prerequisites (All Nodes)
Perform these steps on **every** node (Master and Workers).

### 1. Disable Swap
Kubernetes requires swap to be disabled.
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

### 2. Configure Network Modules
Enable the necessary kernel modules for container networking.
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Setup required sysctl params, these persist across reboots.
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system
```

### 3. Install Container Runtime (containerd)
We use `containerd` directly for stability and compatibility.

```bash
# Update package list and install containerd
sudo apt-get update
sudo apt-get install -y containerd

# Generate default configuration
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null

# CRITICAL: Enable SystemdCgroup
# This step prevents the "Container runtime network not ready" and "cgroup driver" errors
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart containerd
sudo systemctl restart containerd
sudo systemctl enable containerd
```

### 4. Install Kubernetes Tools
Install `kubelet`, `kubeadm`, and `kubectl`.

```bash
# Install dependencies
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# Download Kubernetes public signing key
# Note: Changing permissions to make it readable
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg --yes

# Add Kubernetes repository
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Update apt and install tools
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

---

## 🚀 Control Plane Setup (Master Node Only)
Perform these steps ONLY on the machine you want to be the master.

### 1. Initialize the Cluster
We explicitly define the pod network CIDR (required for Calico) and the CRI socket.

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --cri-socket=unix:///run/containerd/containerd.sock
```

### 2. Configure kubectl for the Admin User
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 3. Install Network Plugin (Calico)
This enables pods to communicate with each other.

```bash
# Install the Tigera Operator
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/tigera-operator.yaml

# Install Custom Resources (Configuration)
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.29.1/manifests/custom-resources.yaml
```

### 4. Verify Master Node
Wait a few minutes, then run:
```bash
kubectl get nodes
```
The status should basically change from `NotReady` to `Ready`.

---

## 👷 Worker Node Setup
To add a new worker node to the cluster:

### 1. Run Prerequisites
Complete all steps in the **"Prerequisites (All Nodes)"** section above on the worker machine.

### 2. Generate Join Command (On Master)
If you don't have the token from the initial setup, run this on the **Master Node** to get a new join command:

```bash
kubeadm token create --print-join-command
```

It will output something like:
`kubeadm join <MASTER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>`

### 3. Join the Cluster (On Worker)
Run the command generated in the previous step on the **Worker Node**.

**IMPORTANT:** Append the cri-socket flag to ensure it uses the correct runtime:
```bash
sudo <PASTE_YOUR_JOIN_COMMAND_HERE> --cri-socket=unix:///run/containerd/containerd.sock
```

### 4. Verify Connection (On Master)
Go back to the Master Node and check if the worker has joined:
```bash
kubectl get nodes
```

---

## 🛠️ Troubleshooting

**Issue: "The connection to the server localhost:8080 was refused"**
*   **Fix:** Ensure you ran the "Configure kubectl" steps correctly. Check permissions on `~/.kube/config`.

**Issue: Nodes stay "NotReady"**
*   **Fix:** Check if Calico pods are running: `kubectl get pods -n calico-system`. If they are crashing, ensure your firewall isn't blocking BGP (TCP 179) or IPIP (IP Protocol 4).

**Issue: "cri-dockerd" errors**
*   **Fix:** Do not use `cri-dockerd` unless you absolutely rely on legacy Docker-only features. The setup above uses `containerd` which is natively supported and much more stable.
# CKA
# CKA
