Check whether the API server is reachable from `node01` or `node02`:
```bash
curl --max-time 3 -k https://172.31.88.10:6443/livez
```

An HTTP response proves the path is reachable.

---
## 12.1 Prepare JoinConfiguration
### 12.1.1 Create a short-lived bootstrap token
On the `controlplane`, create a token valid for two hours:
```bash
JOIN_TOKEN="$(kubeadm token create --ttl 2h --description "worker node join")"
```

Confirm one exists without printing the secret itself:
```bash
kubeadm token list
```

Kubeadm bootstrap tokens normally support authentication and signing and have a default TTL of 24 hours, so we deliberately reduce ours to two hours.
### 12.1.2 Calculate the Kubernetes CA pin
Still on `controlplane`:
```bash
CA_HASH="$(openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | awk '{print $2}')"
```

Check only the length:
```bash
printf 'CA hash length: %s\n' "${#CA_HASH}"
```

Expected:
```text
CA hash length: 64
```

Kubeadm pins the SHA-256 hash of the CA certificate's Subject Public Key Info during discovery.

### 12.1.3 Transfer only the two bootstrap values
You now need these two values to both worker nodes:
```text
JOIN_TOKEN
CA_HASH
```

You can display them on `controlplane`:
```bash
printf 'JOIN_TOKEN=%s\n' "${JOIN_TOKEN}"
printf 'CA_HASH=%s\n' "${CA_HASH}"
```

On both worker nodes, set:
```bash
JOIN_TOKEN='<token>'
CA_HASH='<hash>'
```

### 12.1.4 Create the JoinConfiguration
On both worker nodes:
```bash
install -d -o root -g root -m 0700 /root/kubeadm
```

Set:
```
### On node01
NODE_NAME=node01
NODE_IP=172.31.88.11

### On node02
NODE_NAME=node02
NODE_IP=172.31.88.12
```

Create:
```bash
cat > /root/kubeadm/join-config.yaml <<EOF
apiVersion: kubeadm.k8s.io/v1beta4
kind: JoinConfiguration

discovery:
  bootstrapToken:
    apiServerEndpoint: 172.31.88.10:6443
    token: ${JOIN_TOKEN}
    caCertHashes:
      - sha256:${CA_HASH}

nodeRegistration:
  name: ${NODE_NAME}
  criSocket: unix:///run/containerd/containerd.sock

  kubeletExtraArgs:
    - name: node-ip
      value: ${NODE_IP}
EOF
```

Protect it:
```bash
chown root:root /root/kubeadm/join-config.yaml && chmod 0600 /root/kubeadm/join-config.yaml
```

### 12.1.5 Validate
For each node:
```bash
kubeadm config validate --config /root/kubeadm/join-config.yaml
```

If validation succeeds, continue.

---
## 12.2 Join the cluster
### 12.1.2 Join The cluster
On both worker nodes:
```bash
kubeadm join phase preflight --config /root/kubeadm/join-config.yaml
```

If there is a real preflight error, fix it.

> [!NOTE]
> kubeadm may warn that no kube-proxy configuration is loaded.
> This is expected because kube-proxy is disabled cluster-wide.

Run:
```bash
kubeadm join --config /root/kubeadm/join-config.yaml
```

### 12.2.3 Check the node
Back on `controlplane`:
```bash
kubectl get nodes -o wide
```

You should see
```text
NAME           STATUS     ROLES
controlplane   NotReady   control-plane
node01         NotReady   <none>
```

`NotReady` is the expected result

---
## 12.3 CSR approval
### 12.3.1 Check the CSR
On `controlplane`:
```bash
kubectl get csr
```

Find the pending CSR whose signer is:
```text
kubernetes.io/kubelet-serving
```

and which belongs to `node01` or `node02`.

Set:
```bash
CSR='<CSR_NAME>'
```

Inspect its identity:
```bash
kubectl get csr "${CSR}" \
  -o jsonpath='Username: {.spec.username}{"\n"}Signer: {.spec.signerName}{"\n"}Usages: {.spec.usages}{"\n"}'
```

We want:
```text
Username: system:node:node01

Signer:
kubernetes.io/kubelet-serving

Usages:
digital signature
key encipherment
server auth
```

Check Kubernetes' view of the node:
```bash
kubectl get node node01 -o jsonpath='{range .status.addresses[*]}{.type}={.address}{"\n"}{end}'
```

Expected:
```text
InternalIP=172.31.88.12
Hostname=node02
```

Now decode the CSR:
```bash
kubectl get csr "${CSR}" -o jsonpath='{.spec.request}' | base64 -d | openssl req -noout -text
```

The requested SANs should correspond to:
```text
DNS:node01
IP Address:172.31.88.11

DNS:node02
IP Address:172.31.88.12
```

### 12.3.2 Approve the serving certificate
If the identity, signer, usage and SANs all match:
```bash
kubectl certificate approve "${CSR}"
```

Then:
```bash
kubectl get csr "${CSR}"
```

Expected:
```text
Approved,Issued
```

On both worker nodes, confirm that the kubelet installed it:
```bash
ls -l /var/lib/kubelet/pki/kubelet-server-current.pem
```

Then:
```bash
openssl x509 -in /var/lib/kubelet/pki/kubelet-server-current.pem -noout -subject -issuer -ext subjectAltName
```

We want the certificate to identify:
```text
node01
172.31.88.11

node02
172.31.88.12
```

and be issued by our Kubernetes CA.

---
## 13.4 Final node state

Run:
```bash
kubectl get nodes -o wide
```

We want:
```text
controlplane    NotReady    172.31.88.10
node01          NotReady    172.31.88.11
node02          NotReady    172.31.88.11
```

And:
```bash
kubectl get pods -A -o wide
```

In order to get all the nodes to become `Ready`, we need to setup Cilium. But first, we will install Helm
