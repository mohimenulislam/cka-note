# Kubernetes Namespaces

## Namespace Concept

A Kubernetes namespace separates resources inside the same cluster.

The screenshots explain this with two people named **Mark**:

- Inside the same house, a person can be addressed by the first name.
- From another house, the full name is required.
- Each house has its own members, rules, and resources.

Kubernetes namespaces apply the same idea to resources such as Pods, Deployments, and Services.

> [!IMPORTANT]
> A namespace provides a separate scope for Kubernetes resources.


<img width="1436" height="546" alt="01-namespace-analogy" src="https://github.com/user-attachments/assets/00f31783-fef0-4555-9e2b-683663ae2ccd" />

---

## Namespace Isolation

Kubernetes includes these namespaces:

| Namespace | Purpose |
|---|---|
| `default` | Used when another namespace is not specified |
| `kube-system` | Contains Kubernetes internal Pods and Services |
| `kube-public` | Contains resources made available to all users |

Additional namespaces can be created, such as:

- `dev`
- `prod`

Separate namespaces help isolate development and production resources.

> [!IMPORTANT]
> Using separate `dev` and `prod` namespaces helps prevent accidental changes to production resources.

<img width="1263" height="680" alt="02-namespace-isolation" src="https://github.com/user-attachments/assets/03646f9c-698a-4a76-9df8-bad291f5bf17" />

---

## Namespace Resource Limits

Each namespace can have its own resource allocation.

The screenshots show separate limits for:

- Pods
- CPU
- Memory

> [!IMPORTANT]
> Resource limits and quotas can be assigned independently to each namespace.

<img width="1299" height="712" alt="03-namespace-resource-limits" src="https://github.com/user-attachments/assets/a4844cec-9c62-4afe-919c-77db16b0a21f" />

---

## DNS Between Namespaces

### Service in the Same Namespace

A Pod can connect to a Service in the same namespace by using only the Service name.

```text
mysql.connect("db-service")
```

### Service in Another Namespace

Use:

```text
<service-name>.<namespace>.svc.cluster.local
```

Example:

```text
mysql.connect("db-service.dev.svc.cluster.local")
```

> [!IMPORTANT]
> Use the short Service name inside the same namespace. Use the complete DNS name when accessing a Service in another namespace.

<img width="1289" height="741" alt="04-namespace-dns" src="https://github.com/user-attachments/assets/02f44e85-d9f3-4685-a0b3-9d001e83f9fe" />

### DNS Name Structure

For:

```text
db-service.dev.svc.cluster.local
```

| Part | Meaning |
|---|---|
| `db-service` | Service name |
| `dev` | Namespace |
| `svc` | Service |
| `cluster.local` | Cluster domain |

<img width="1014" height="500" alt="05-dns-name-format" src="https://github.com/user-attachments/assets/d74f8338-d0a4-4be6-86cb-0265db084027" />

---

## Creating a Pod in a Namespace

### Default Namespace

```bash
kubectl create -f pod-definition.yml
```

### `dev` Namespace from the Command Line

```bash
kubectl create -f pod-definition.yml --namespace=dev
```

### Namespace in the Pod Manifest

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: myapp-pod
  namespace: dev
  labels:
    app: myapp
    type: front-end

spec:
  containers:
    - name: nginx-container
      image: nginx
```

> [!IMPORTANT]
> Adding `namespace: dev` under `metadata` ensures that the Pod is created in the `dev` namespace.

<img width="1455" height="713" alt="06-create-pod-in-namespace" src="https://github.com/user-attachments/assets/771370da-dcaf-4ab6-b21e-1d8d3d634052" />

---

## Creating a Namespace

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: dev
```

Create from the file:

```bash
kubectl create -f namespace-dev.yml
```

Create directly:

```bash
kubectl create namespace dev
```

Expected result:

```text
namespace/dev created
```
<img width="1208" height="688" alt="07-create-namespace" src="https://github.com/user-attachments/assets/81ad0e2f-6a81-4bb5-ac08-5dcefeac7751" />

---

## Switching Namespaces

View Pods in specific namespaces:

```bash
kubectl get pods --namespace=dev
kubectl get pods --namespace=default
kubectl get pods --namespace=prod
```

Set the current context namespace to `dev`:

```bash
kubectl config set-context $(kubectl config current-context) --namespace=dev
```

Set it to `prod`:

```bash
kubectl config set-context $(kubectl config current-context) --namespace=prod
```

After switching, run:

```bash
kubectl get pods
```

View Pods in all namespaces:

```bash
kubectl get pods --all-namespaces
```

> [!IMPORTANT]
> Changing the namespace in the current context changes the namespace used by commands that do not include `--namespace`.

<img width="1293" height="642" alt="08-switch-namespace" src="https://github.com/user-attachments/assets/60881f90-a386-442f-9692-59004a3acea8" />

---

## ResourceQuota

```yaml
apiVersion: v1
kind: ResourceQuota

metadata:
  name: compute-quota
  namespace: dev

spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 5Gi
    limits.cpu: "10"
    limits.memory: 10Gi
```

Create it with:

```bash
kubectl create -f compute-quota.yaml
```

| Resource | Limit |
|---|---:|
| Pods | `10` |
| Requested CPU | `4` |
| Requested memory | `5Gi` |
| CPU limit | `10` |
| Memory limit | `10Gi` |

> [!IMPORTANT]
> The quota applies to the namespace specified under `metadata.namespace`.
<img width="1419" height="705" alt="09-resource-quota" src="https://github.com/user-attachments/assets/e0b943a4-7bc1-4342-9368-86dd90812f9f" />

---

## Command Summary

```bash
# List Pods in the current namespace
kubectl get pods

# List Pods in a specific namespace
kubectl get pods --namespace=kube-system
kubectl get pods --namespace=dev
kubectl get pods --namespace=prod

# List Pods in all namespaces
kubectl get pods --all-namespaces

# Create a Pod from a manifest
kubectl create -f pod-definition.yml

# Create a Pod in dev
kubectl create -f pod-definition.yml --namespace=dev

# Create a namespace from a manifest
kubectl create -f namespace-dev.yml

# Create a namespace directly
kubectl create namespace dev

# Set the current context namespace
kubectl config set-context $(kubectl config current-context) --namespace=dev
kubectl config set-context $(kubectl config current-context) --namespace=prod

# Create a ResourceQuota
kubectl create -f compute-quota.yaml
```

