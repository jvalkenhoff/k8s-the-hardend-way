## 17.1 Preflight

Falco will run directly on the Kubernetes hosts through systemd.

Install it on:

```
controlplane
node01
node02
```

No additional host firewall ports are required.

Check the kernel:

```
uname -r
```

---

## 17.2 Add Falco repository

> [!NOTE]  
> Perform this on all three nodes.

Install the repository key:

```
curl -fsSL https://falco.org/repo/falcosecurity-packages.asc |
  gpg --dearmor -o /usr/share/keyrings/falco-archive-keyring.gpg
```

Protect it:

```
chmod 0644 /usr/share/keyrings/falco-archive-keyring.gpg
```

Create the repository:

```
cat > /etc/apt/sources.list.d/falcosecurity.list <<'EOF'
deb [signed-by=/usr/share/keyrings/falco-archive-keyring.gpg] https://download.falco.org/packages/deb stable main
EOF
```

Update:

```
apt update
```

Check the available version:

```
apt-cache madison falco
```

The current release should contain:

```
0.45.0
```

---

## 17.3 Install Falco

Install Falco using the modern eBPF driver:

```
FALCO_DRIVER_CHOICE=modern_ebpf apt install -y falco
```

The DEB package installs the systemd configuration and enables the modern eBPF service.

Check:

```
falco --version
systemctl status falco --no-pager
```

Falco should report:

```
0.45.0
```

Verify that the modern BPF probe is being used:

```
journalctl -u falco | grep "modern BPF"
```

The output should contain something similar to:

```
Opening 'syscall' source with modern BPF probe
```

---

## 17.4 Custom rules

Falco loads local rules from `/etc/falco/rules.d`.

Create `/etc/falco/rules.d/kubernetes.yaml` on all three nodes:

```
- rule: Shell started in container
  desc: Detect a shell process started inside a container
  condition: >
    container.id != host and
    evt.type in (execve, execveat) and
    proc.name in (sh, bash, dash, zsh)
  output: >
    Shell started in container
    user=%user.name
    command=%proc.cmdline
    container=%container.name
    container_id=%container.id
  priority: WARNING
  tags: [container, shell]
```

Validate the rule:

```
falco --validate /etc/falco/rules.d/kubernetes.yaml
```

Restart Falco:

```
systemctl restart falco
```

Check:

```
systemctl is-active falco
```

Expected:

```
active
```

---

## 17.5 Test container detection

Create a test Pod specifically on `node01`.

On `controlplane`, create `/root/falco-test.yaml`:

```
apiVersion: v1
kind: Pod
metadata:
  name: falco-test
  namespace: default
spec:
  nodeName: node01
  containers:
    - name: nginx
      image: nginx:alpine
```

Apply:

```
kubectl apply -f /root/falco-test.yaml
```

Wait for it:

```
kubectl get pod falco-test -o wide
```

Start a shell inside the container:

```
kubectl exec falco-test -- /bin/sh -c 'id'
```

Because the Pod runs on `node01`, check Falco on `node01`:

```
journalctl _COMM=falco --since "2 minutes ago" | grep "Shell started in container"
```

An event should contain information similar to:

```
Shell started in container user=root command=sh -c id container=falco-test
```

---

## 17.6 Verify Falco

Check the service on each node:

```
systemctl is-active falco
```

Check recent Falco events:

```
journalctl _COMM=falco -n 50
```

Check the loaded configuration and rules:

```
falco --support | jq '.'
```

Falco is host based, so each Falco instance only observes runtime activity occurring on its own Kubernetes node.

Remove the test Pod:

```
kubectl delete pod falco-test
```
