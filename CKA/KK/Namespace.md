# Kubernetes Namespaces

## Overview

A Kubernetes **namespace** is a logical boundary used to group resources inside the same cluster.

The screenshots compare namespaces to separate houses:

- People inside one house can refer to each other by a short name.
- Someone outside the house must use a more complete name.
- Each house can have its own rules.
- Each house can have its own resource limits.

In Kubernetes, the same idea applies to resources such as **Pods, Deployments, and Services**.

> [!IMPORTANT]
> Resources in one namespace are separated from resources in another namespace, even when the resource names are similar.


<img width="1916" height="840" alt="01-namespace-analogy" src="https://github.com/user-attachments/assets/d9c2fdd3-81e0-4301-b6e8-483600bcb904" />


## Default Namespace

When resources are created without specifying a namespace, they are created in the **`default`** namespace.

<img width="1163" height="828" alt="02-default-namespace" src="https://github.com/user-attachments/assets/9fae9b81-5444-479f-b94c-2141efec705f" />


---

## Namespaces Created by Kubernetes

Kubernetes creates several namespaces automatically.

| Namespace | Purpose shown in the screenshots |
|---|---|
| `default` | Default location for user-created resources when no namespace is specified |
| `kube-system` | Contains internal Kubernetes Pods and Services, including networking and DNS-related components |
| `kube-public` | Contains resources that should be available to all users |

> [!IMPORTANT]
> Kubernetes system components are placed in `kube-system` to separate them from user workloads and reduce the risk of accidental modification or deletion.


<img width="1936" height="668" alt="03-built-in-namespaces" src="https://github.com/user-attachments/assets/67f3893e-b5ef-4291-aa43-7e47e64acd98" />

---

## Custom Namespaces

Custom namespaces can be created to separate environments such as:

- `dev`
- `prod`

This helps prevent development work from accidentally changing production resources.

Each namespace can also have its own:

- Policies
- Permissions
- Resource quotas

<img width="1727" height="775" alt="04-custom-namespaces-dev-prod" src="https://github.com/user-attachments/assets/cf4e6996-f786-45d6-8498-9464c20d333a" />

---

## Namespace Resource Limits

Namespaces can be assigned resource limits so that one namespace does not consume more than its permitted allocation.

The screenshots show limits being applied across resources such as:

- Pods
- CPU
- Memory

> [!IMPORTANT]
> Resource controls are applied per namespace, allowing environments such as `default`, `prod`, and `dev` to have separate allocations.

<img width="1784" height="976" alt="05-namespace-resource-limits" src="https://github.com/user-attachments/assets/be1cf531-dcd7-4484-980d-62f8d8a1dd91" />

---

## Service Discovery and DNS

### Accessing a Service in the Same Namespace

Resources inside the same namespace can refer to a Service using only the Service name.

Example:

```text
db-service
```

The screenshot shows a workload in the `default` namespace connecting with:

```text
mysql.connect("db-service")
```

### Accessing a Service in Another Namespace

To connect to a Service in another namespace, use the fully qualified DNS name:

```text
<service-name>.<namespace>.svc.cluster.local
```

Example:

```text
db-service.dev.svc.cluster.local
```

```text
mysql.connect("db-service.dev.svc.cluster.local")
```

> [!IMPORTANT]
> Use the short Service name for same-namespace communication.  
> Use `<service-name>.<namespace>.svc.cluster.local` for cross-namespace communication.

<img width="1856" height="889" alt="06-namespace-dns-resolution" src="https://github.com/user-attachments/assets/28ff7a18-edb3-4932-a5ba-2d203f41e1f4" />


### DNS Name Components

For:

```text
db-service.dev.svc.cluster.local
```

| Component | Meaning |
|---|---|
| `db-service` | Service name |
| `dev` | Namespace |
| `svc` | Service subdomain |
| `cluster.local` | Cluster domain |

<img width="1211" height="362" alt="07-service-dns-name-format" src="https://github.com/user-attachments/assets/21324806-4a7c-4ed4-bbb5-03fd32d16062" />

---

## Listing Pods by Namespace

### List Pods in the Current Namespace

```bash
kubectl get pods
```

This lists Pods in the namespace configured for the current context. In the screenshots, this is initially the `default` namespace.

### List Pods in a Specific Namespace

```bash
kubectl get pods --namespace=kube-system
```

The same option can be used with another namespace:

```bash
kubectl get pods --namespace=dev
kubectl get pods --namespace=prod
kubectl get pods --namespace=default
```

<img width="2005" height="656" alt="08-list-pods-by-namespace" src="https://github.com/user-attachments/assets/27c70314-2636-4caa-96fa-ab0e81435057" />

---

## Creating a Pod in a Namespace

### Create Without Explicit Namespace

```bash
kubectl create -f pod-definition.yml
```

When the manifest and command do not specify a namespace, the Pod is created in the current/default namespace.

### Create Using the Command-Line Namespace Option

```bash
kubectl create -f pod-definition.yml --namespace=dev
```

### Define the Namespace in the Pod Manifest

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
> Adding `metadata.namespace` to the manifest ensures that the resource is consistently created in the intended namespace.

<img width="1952" height="978" alt="09-create-pod-in-namespace" src="https://github.com/user-attachments/assets/e1155233-92e6-47b2-940a-204c13727ae9" />

---

## Creating a Namespace

### Declarative Method

Create a manifest such as `namespace-dev.yml`:

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: dev
```

Apply it with:

```bash
kubectl create -f namespace-dev.yml
```

Expected result shown:

```text
namespace/dev created
```

### Imperative Method

```bash
kubectl create namespace dev
```

Expected result shown:

```text
namespace/dev created
```

<img width="1681" height="872" alt="10-create-namespace" src="https://github.com/user-attachments/assets/f16f7fae-7eeb-4d5e-9ec8-e10f093d8db9" />

---

## Switching the Current Namespace

By default, commands such as the following use the namespace configured in the current context:

```bash
kubectl get pods
```

### Switch the Current Context to `dev`

```bash
kubectl config set-context $(kubectl config current-context) --namespace=dev
```

After switching:

```bash
kubectl get pods
```

lists Pods in `dev` without requiring `--namespace=dev`.

### Switch the Current Context to `prod`

```bash
kubectl config set-context $(kubectl config current-context) --namespace=prod
```

After switching:

```bash
kubectl get pods
```

lists Pods in `prod`.

### Query a Different Namespace Without Switching

```bash
kubectl get pods --namespace=default
kubectl get pods --namespace=dev
kubectl get pods --namespace=prod
```

### List Pods Across All Namespaces

```bash
kubectl get pods --all-namespaces
```

> [!IMPORTANT]
> Changing the namespace in the current context changes the default namespace used by subsequent `kubectl` commands.

<img width="1788" height="966" alt="11-switch-current-namespace" src="https://github.com/user-attachments/assets/4c42aaf0-171e-4ceb-9fe5-e4110c7a388b" />

---

## ResourceQuota

A `ResourceQuota` limits the total resources that can be consumed inside a namespace.

The screenshot shows the following quota for the `dev` namespace:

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

Create the quota with:

```bash
kubectl create -f compute-quota.yaml
```

The configured limits are:

| Resource | Limit |
|---|---:|
| Pods | `10` |
| Requested CPU | `4` |
| Requested memory | `5Gi` |
| CPU limit | `10` |
| Memory limit | `10Gi` |

> [!IMPORTANT]
> A `ResourceQuota` is created for a specific namespace and restricts the total amount of configured resources available within that namespace.

<img width="1924" height="985" alt="12-resource-quota" src="https://github.com/user-attachments/assets/d1c3f925-daac-4c53-9c0a-b38481503416" />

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
