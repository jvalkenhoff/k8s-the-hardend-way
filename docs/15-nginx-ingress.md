## 15.1 Preflight

Confirm that the cluster and Cilium are healthy:

```
kubectl get nodes -o wide
cilium status
helm version
```

All three nodes should be `Ready` and Cilium should report `OK`.

> [!IMPORTANT]  
> ingress-nginx was retired in March 2026. This lab uses the final Helm chart `4.15.1` specifically for Kubernetes Ingress and TLS practice.

---

## 15.3 Install ingress-nginx

Add the Helm repository:

```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm show chart ingress-nginx/ingress-nginx --version 4.15.1
```

Create the directory:

```
install -d -o root -g root -m 0700 /root/ingress-nginx
```

Create `/root/ingress-nginx/values.yaml`:

```
controller:
  service:
    type: NodePort

    nodePorts:
      http: 30080
      https: 30443
```

Protect it:

```
chown root:root /root/ingress-nginx/values.yaml && chmod 0600 /root/ingress-nginx/values.yaml
```

Install:

```
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --version 4.15.1 \
  --namespace ingress-nginx \
  --create-namespace \
  --values /root/ingress-nginx/values.yaml
```

Wait for the controller:

```
kubectl -n ingress-nginx rollout status deployment/ingress-nginx-controller --timeout=5m
```

Check:

```
kubectl get pods,svc -n ingress-nginx
kubectl get ingressclass
```

The IngressClass should contain:

```
nginx
```

---

## 15.4 Test workload

Create a namespace:

```
kubectl create namespace ingress-test
```

Create `/root/ingress-nginx/web.yaml`:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: ingress-test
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
  namespace: ingress-test
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Apply:

```
kubectl apply -f /root/ingress-nginx/web.yaml
```

Check:

```
kubectl get pods,svc -n ingress-test
```

---

## 15.5 TLS

Create a certificate for:

```
app.k8s.local
```

Generate the certificate:

```
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /root/ingress-nginx/tls.key \
  -out /root/ingress-nginx/tls.crt \
  -subj "/CN=app.k8s.local" \
  -addext "subjectAltName=DNS:app.k8s.local"
```

Create the TLS Secret:

```
kubectl -n ingress-test create secret tls app-tls \
  --cert=/root/ingress-nginx/tls.crt \
  --key=/root/ingress-nginx/tls.key
```

Check:

```
kubectl get secret app-tls -n ingress-test
```

---

## 15.6 Ingress

Create `/root/ingress-nginx/ingress.yaml`:

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: ingress-test
spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - app.k8s.local
      secretName: app-tls

  rules:
    - host: app.k8s.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

Apply:

```
kubectl apply -f /root/ingress-nginx/ingress.yaml
```

Check:

```
kubectl get ingress -n ingress-test
kubectl describe ingress web -n ingress-test
```

---

## 15.7 Verify

From the host system, connect to the HTTPS NodePort on one of the Kubernetes nodes:

```
curl -k --resolve app.k8s.local:30443:172.31.88.10 https://app.k8s.local:30443/
```

The nginx default page should be returned over TLS.

The same NodePort can also be reached through the worker nodes:

```
172.31.88.11:30443
172.31.88.12:30443
```

If connectivity fails, **first check the host firewall on the node receiving the connection**:

```
journalctl -k -f | grep DROP_
```

Only investigate Cilium, the Service, Ingress controller, DNS, or routing after the host firewall has been ruled out.
