## 13.1 Quick understanding of Helm
Helm has three central concepts:

- a **chart** is a packaged set of Kubernetes manifest templates;
- a **values file** supplies settings to those templates;
- a **release** is one installed instance of a chart.

Helm renders normal Kubernetes objects and sends them to the API. It is a client-side tool using the same kubeconfig and authorization model as `kubectl`; it does not install a privileged in-cluster Helm server.

## 13.2 Install
Install packages:
```bash
apt install -y ca-certificates curl gpg apt-transport-https
```

Verify Helm fingerprint:
```bash
HELM_APT_KEY_FINGERPRINT="DDF78C3E6EBB2D2CC223C95C62BA89D07698DBC6"

curl -fsSL \
  https://packages.buildkite.com/helm-linux/helm-debian/gpgkey \
  -o /tmp/helm-apt-key.gpg

ACTUAL_HELM_APT_KEY_FINGERPRINT="$(
  gpg --show-keys --with-colons /tmp/helm-apt-key.gpg |
    awk -F: '$1 == "fpr" {print $10}' |
    head -n 1
)"

if [ "${ACTUAL_HELM_APT_KEY_FINGERPRINT}" != "${HELM_APT_KEY_FINGERPRINT}" ]; then
  echo "ERROR: unexpected Helm APT key fingerprint" >&2
  exit 1
fi
```

Add Helm repository:
```bash
gpg --dearmor < /tmp/helm-apt-key.gpg |
  tee /usr/share/keyrings/helm.gpg >/dev/null

chmod 0644 /usr/share/keyrings/helm.gpg
rm -f /tmp/helm-apt-key.gpg

echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" \
  > /etc/apt/sources.list.d/helm-stable-debian.list
```

Install Helm:
```
apt update
apt install -y helm
```

## 13.3 Verify
Validate the client and cluster access:
```bash
helm version
helm list --all-namespaces
```

An empty release list is fine. It means Helm reached the cluster but nothing has been installed through Helm yet.

The second command shows every chart default. Our values file will override only a subset; unspecified settings keep the defaults of chart version `4.15.1`. A values file is therefore not a complete configuration by itself.

## 13.4 Add Cilium Repository

```
helm repo add cilium https://helm.cilium.io/
helm repo update

helm show chart cilium/cilium --version 1.20.2
```

> [!WARNING]
> Do NOT install Cilium. Only add the repo
