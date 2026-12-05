## 16.1 Preflight

Confirm the cluster is healthy:

```
kubectl get nodes
cilium status
helm version
```

Gatekeeper runs as a Kubernetes admission webhook. No additional externally exposed host ports are required.

---

## 16.2 Install Gatekeeper

Add the Helm repository:

```
helm repo add gatekeeper https://open-policy-agent.github.io/gatekeeper/charts
helm repo update

helm show chart gatekeeper/gatekeeper --version 3.23.1
```

Install:

```
helm install gatekeeper gatekeeper/gatekeeper \
  --version 3.23.1 \
  --namespace gatekeeper-system \
  --create-namespace
```

Wait for the controller:

```
kubectl -n gatekeeper-system rollout status deployment/gatekeeper-controller-manager --timeout=5m
```

Check:

```
kubectl get pods -n gatekeeper-system
kubectl get crd | grep gatekeeper
```

The Gatekeeper controller and audit Pods should be `Running`.

---

## 16.3 ConstraintTemplate

Create the policy directory:

```
install -d -o root -g root -m 0700 /root/gatekeeper
```

Create `/root/gatekeeper/required-labels-template.yaml`:

```
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels

      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string

  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels

        violation[{"msg": msg, "details": {"missing_labels": missing}}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided
          count(missing) > 0
          msg := sprintf("you must provide labels: %v", [missing])
        }
```

Apply:

```
kubectl apply -f /root/gatekeeper/required-labels-template.yaml
```

Check:

```
kubectl get constrainttemplates
```

---

## 16.4 Constraint

Create a test namespace:

```
kubectl create namespace gatekeeper-test
```

Create `/root/gatekeeper/required-owner.yaml`:

```
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: pods-must-have-owner
spec:
  enforcementAction: deny

  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]

    namespaces:
      - gatekeeper-test

  parameters:
    labels:
      - owner
```

Apply:

```
kubectl apply -f /root/gatekeeper/required-owner.yaml
```

Check:

```
kubectl get k8srequiredlabels
```

The constraint only affects Pods inside `gatekeeper-test`.

---

## 16.5 Verify enforcement

Try creating a Pod without the required label:

```
kubectl run blocked \
  --image=nginx:alpine \
  --namespace=gatekeeper-test
```

Gatekeeper should reject the request with a message containing:

```
you must provide labels: {"owner"}
```

Create the Pod with the required label:

```
kubectl run allowed \
  --image=nginx:alpine \
  --namespace=gatekeeper-test \
  --labels=owner=lab
```

Check:

```
kubectl get pods -n gatekeeper-test
```

`allowed` should be created normally.

---

## 16.6 Verify Gatekeeper

Check the installed constraints:

```
kubectl get constraints
```

Check the policy:

```
kubectl describe k8srequiredlabels pods-must-have-owner
```

Check the Gatekeeper components:

```
kubectl get pods -n gatekeeper-system
```

If admission requests fail unexpectedly or the webhook cannot be reached, first check the host firewall:

```
journalctl -k -f | grep DROP_
```

Only investigate Gatekeeper, Cilium, Services, webhook configuration, or routing after the host firewall has been ruled out.
