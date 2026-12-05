## 18.1 Preflight

Confirm the cluster is healthy:

```
kubectl get nodes
cilium status
helm version
```

This lab will use the normal Istio **sidecar mode**. The existing nginx Ingress remains responsible for external ingress, so no Istio ingress gateway will be installed.

No additional externally exposed host ports are required.

---

## 18.2 Install Istio

Add the Helm repository:

```
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update

helm show chart istio/base --version 1.31.1
helm show chart istio/istiod --version 1.31.1
```

Install the base chart:

```
helm install istio-base istio/base \
  --version 1.31.1 \
  --namespace istio-system \
  --create-namespace \
  --set defaultRevision=default
```

Install the control plane:

```
helm install istiod istio/istiod \
  --version 1.31.1 \
  --namespace istio-system \
  --wait
```

Check:

```
helm list -n istio-system
kubectl get pods -n istio-system
```

`istiod` should be `Running`.

---

## 18.3 Enable sidecar injection

Create the test namespace:
```
kubectl create namespace istio-test
```

Enable automatic sidecar injection:
```
kubectl label namespace istio-test istio-injection=enabled
```

Check:
```
kubectl get namespace istio-test --show-labels
```

The namespace should contain:
```
istio-injection=enabled
```

---

## 18.4 Test workloads

Create `/root/istio-test.yaml`:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: istio-test
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: istio-test
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80

---
apiVersion: v1
kind: Pod
metadata:
  name: mesh-client
  namespace: istio-test
spec:
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "3600"]

---
apiVersion: v1
kind: Pod
metadata:
  name: plain-client
  namespace: istio-test
  annotations:
    sidecar.istio.io/inject: "false"
spec:
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "3600"]
```

Apply:

```
kubectl apply -f /root/istio-test.yaml
```

Check:

```
kubectl get pods -n istio-test
```

The injected workloads should contain two containers:

```
web          2/2
mesh-client  2/2
plain-client 1/1
```

Test traffic before enforcing strict mTLS:

```
kubectl exec -n istio-test mesh-client -c client -- wget -qO- http://web
kubectl exec -n istio-test plain-client -c client -- wget -qO- http://web
```

Both should initially succeed because Istio uses permissive mTLS unless a stricter policy is configured.

---

## 18.5 Enforce mTLS

Create `/root/istio-mtls.yaml`:

```
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-test
spec:
  mtls:
    mode: STRICT
```

Apply:

```
kubectl apply -f /root/istio-mtls.yaml
```

Check:

```
kubectl get peerauthentication -n istio-test
```

`STRICT` requires connections entering workloads in this namespace to use Istio mutual TLS.

---

## 18.6 Verify mTLS

Traffic from the injected client should still succeed:

```
kubectl exec -n istio-test mesh-client -c client -- wget -qO- http://web
```

The nginx page should be returned normally.

Traffic from the client without an Istio sidecar should now fail:

```
kubectl exec -n istio-test plain-client -c client -- wget -T 5 -qO- http://web
```

Check the injected proxies:

```
kubectl get pods -n istio-test \
  -o custom-columns='NAME:.metadata.name,CONTAINERS:.spec.containers[*].name'
```

The meshed workloads should contain:

```
istio-proxy
```

Check the Istio control plane:

```
kubectl get pods -n istio-system
kubectl get peerauthentication -n istio-test
```

If sidecar injection, webhook communication, or workload connectivity fails, first check the host firewall:

```
journalctl -k -f | grep DROP_
```

Only investigate Istio, Cilium, Services, webhooks, or routing after the host firewall has been ruled out.
