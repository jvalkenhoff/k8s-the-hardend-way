## 14.1 Preflight
Confirm the control plane has a PodCIDR:
```
kubectl get node controlplane -o jsonpath='{.spec.podCIDR}{"\n"}'
```

It should contain an IPv4 CIDR inside:
```
10.244.0.0/16
```

Cilium will use Kubernetes host-scope IPAM and allocate Pod addresses from the PodCIDR assigned to each node. [Cilium Documentation](https://docs.cilium.io/en/stable/network/concepts/ipam/kubernetes/?utm_source=chatgpt.com)

Check cgroup v2:
```
stat -fc %T /sys/fs/cgroup
```

Expected:
```
cgroup2fs
```

Check the kernel:
```
uname -r
```

---

## 12.4 Install Cilium CLI


> [!NOTE]
> On controlplane

```
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
```

You can now run `cilium status`.
It does not have the expected status yet.
```
root@controlplane:~# cilium status
    /¯¯\
 /¯¯\__/¯¯\    Cilium:             1 errors
 \__/¯¯\__/    Operator:           disabled
 /¯¯\__/¯¯\    Envoy DaemonSet:    disabled (using embedded mode)
 \__/¯¯\__/    Hubble Relay:       disabled
    \__/       ClusterMesh:        disabled

Containers:            cilium
                       cilium-operator
                       clustermesh-apiserver
                       hubble-relay
Cluster Pods:          0/2 managed by Cilium
Helm chart version:
Errors:                cilium    cilium    daemonsets.apps "cilium" not found
status check failed: [daemonsets.apps "cilium" not found, unable to retrieve ConfigMap "cilium-config": configmaps "cilium-config" not found]
```
## 12.5 Cilium Configuration
Create the directory:
```
install -d -o root -g root -m 0700 /root/cilium
```

Create `/root/cilium/values.yaml`:
```yaml
kubeProxyReplacement: true

k8sServiceHost: 172.31.88.10
k8sServicePort: "6443"

ipam:
  mode: kubernetes

routingMode: tunnel
tunnelProtocol: vxlan

ipv4:
  enabled: true

ipv6:
  enabled: false

enableIPv4Masquerade: true

bpf:
  masquerade: true
  tproxy: false

hostFirewall:
  enabled: false

l7Proxy: true

envoy:
  enabled: true

operator:
  replicas: 2
```

Protect it:
```
chown root:root /root/cilium/values.yaml && chmod 0600 /root/cilium/values.yaml
```

The API server address is required because there is no kube-proxy available to provide Kubernetes Service routing during Cilium startup. [Cilium Documentation](https://docs.cilium.io/en/latest/network/kubernetes/kubeproxy-free/?utm_source=chatgpt.com)

`bpf.masquerade: true` keeps Pod masquerading in the eBPF dataplane rather than the iptables masquerading path. `hostFirewall.enabled: false` leaves host policy to our iptables firewall. [Cilium Documentation](https://docs.cilium.io/en/latest/helm-reference/?utm_source=chatgpt.com)

---

## 12.6 Install Cilium

Install:
```
helm install cilium cilium/cilium --version 1.20.2 --namespace kube-system --values /root/cilium/values.yaml
```

Watch the Cilium components:
```
k get pods -n kube-system -o wide -w
```

Or run:
```
cilium status --wait
```

To watch cilium resolve to an `OK` status:
```
    /¯¯\
 /¯¯\__/¯¯\    Cilium:             1 errors, 3 warnings
 \__/¯¯\__/    Operator:           1 errors, 4 warnings
 /¯¯\__/¯¯\    Envoy DaemonSet:    1 errors, 3 warnings
 \__/¯¯\__/    Hubble Relay:       disabled
```

```
    /¯¯\
 /¯¯\__/¯¯\    Cilium:             OK
 \__/¯¯\__/    Operator:           OK
 /¯¯\__/¯¯\    Envoy DaemonSet:    OK
 \__/¯¯\__/    Hubble Relay:       disabled
    \__/       ClusterMesh:        disabled

DaemonSet              cilium                   Desired: 3, Ready: 3/3, Available: 3/3
DaemonSet              cilium-envoy             Desired: 3, Ready: 3/3, Available: 3/3
Deployment             cilium-operator          Desired: 2, Ready: 2/2, Available: 2/2
Containers:            cilium                   Running: 3
                       cilium-envoy             Running: 3
                       cilium-operator          Running: 2
```

Then:
```
kubectl -n kube-system rollout status ds/cilium --timeout=5m

kubectl -n kube-system rollout status deployment/cilium-operator --timeout=5m
```

---

## 12.7 Verify Cilium

Check the agent:
```
kubectl -n kube-system exec ds/cilium -- cilium-dbg status
```

Verify kube-proxy replacement:
```
kubectl -n kube-system exec ds/cilium -- cilium-dbg status | grep KubeProxyReplacement
```

Expected:
```
KubeProxyReplacement:   True
```

Cilium recommends this exact status check for kube-proxy replacement. [Cilium Documentation](https://docs.cilium.io/en/latest/network/kubernetes/kubeproxy-free/?utm_source=chatgpt.com)

For more detail:
```
kubectl -n kube-system exec ds/cilium -- cilium-dbg status --verbose
```

---

## 12.8 Verify the cluster

Check the node:
```
kubectl get nodes -o wide
```

`controlplane` should now become:
```
Ready
```

Check CoreDNS:
```
kubectl get pods -n kube-system -o wide
```

CoreDNS should now reach:
```
Running
```

Verify the generated CNI configuration:
```
ls -l /etc/cni/net.d
```

Check the Cilium interface:
```
ip link show cilium_vxlan
```

Check that kube-proxy is still absent:
```
kubectl -n kube-system get daemonset kube-proxy
```

Expected:
```
Error from server (NotFound): daemonsets.apps "kube-proxy" not found
```
