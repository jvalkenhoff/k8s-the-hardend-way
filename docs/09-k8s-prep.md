Install:
```
apt install socat conntrack ipset kmod -y
```
## 9.1 Verify basic kubeadm prerequisites
### Swap
```bash
swapon --show
```

Expected:
```text
No output
```

The default kubelet behavior is to fail when swap is enabled unless it is explicitly configured to tolerate swap. We are keeping swap disabled rather than weakening that behavior.

### IPv4 forwarding
```bash
sysctl net.ipv4.ip_forward
```

Expected:
```text
net.ipv4.ip_forward = 1
```

### Runtime
```bash
systemctl is-active containerd
```

Expected:
```text
active
```

---
## 9.2 Configure the Kubernetes signing key
Debian 12 already provides `/etc/apt/keyriapt updatengs`, but create it normally if necessary:
```bash
install -d -o root -g root -m 0755 /etc/apt/keyrings
```

Install the Kubernetes repository signing key:
```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Ensure the keyring is readable by APT:
```bash
chmod 0644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

The key URL and `signed-by` keyring model are the upstream Kubernetes v1.35 installation method.

---

## 9.3 Configure the k8s v1.35 repository
Create:
```bash
cat > /etc/apt/sources.list.d/kubernetes.list <<'EOF'
deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /
EOF
```

Protect it:
```bash
chown root:root /etc/apt/sources.list.d/kubernetes.list && chmod 0644 /etc/apt/sources.list.d/kubernetes.list
```

Update APT:
```bash
apt update
```

Confirm that the repository offers Kubernetes `1.35.8`:
```bash
apt-cache madison kubeadm kubelet kubectl
```

For this build, the expected Debian package version is:
```text
1.35.8-1.1
```

---
## 9.4 Install Kubernetes v1.35.8

On the `controlplane`, install:
```bash
apt install -y cri-tools kubelet="1.35.8-1.1" kubeadm="1.35.8-1.1" kubectl="1.35.8-1.1"
```

For every worker node, do **not** install `kubectl`:
```bash
apt install -y cri-tools kubelet="1.35.8-1.1" kubeadm="1.35.8-1.1"
```

Confirm the Kubernetes binaries:
```bash
kubeadm version
kubelet --version

### controlplane only ###
kubectl version --client
```

The three Kubernetes binaries must report:
```text
v1.35.8
```

---
## 9.5 Runtime integration
Because we explicitly installed `cri-tools`, configure `crictl` on **both nodes**.

Create:
```bash
cat > /etc/crictl.yaml <<'EOF'
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

Protect it:
```bash
chown root:root /etc/crictl.yaml && chmod 0644 /etc/crictl.yaml
```

Then confirm the crictl binary:
```bash
crictl version
```

Must return:
```text
v2.3.5
```
