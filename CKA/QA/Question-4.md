# **Question 4: WordPress Resource Requests**

A WordPress application in the `relative-fawn` namespace consists of a WordPress Deployment with 3 replicas.

Adjust all Pod resource requests as follows:
- Divide node resources evenly across all 3 Pods.
- Give each Pod a fair share of CPU and memory.
- Add enough overhead to keep the node stable.


Note: 
- Use the exact same requests for both containers and init containers.
- You are not required to change any resource limits.
- It may help to temporarily scale the WordPress Deployment to 0 replicas while
- updating the resource requests.
- After updates, confirm:
- WordPress keeps 3 replicas.
- All Pods are running and ready.

After updates, confirm WordPress keeps 3 replicas and all Pods are running and ready.

```bash
kubectl get deployments.apps wordpress -n relative-fawn -o yaml > t.yaml
```

## **Answer**

### **🔹 Task 1: Resource request adjust করতে হবে**

মানে প্রতিটি Pod-এ CPU ও Memory request সেট করতে হবে।

1. **Divide node resources evenly across all 3 Pods** — Node-এর Allocatable CPU ও Memory থেকে প্রয়োজনীয় overhead এবং অন্য workload-এর requests বাদ দিয়ে ৩ ভাগ করতে হবে।
2. **Give each Pod a fair share of CPU and memory** — প্রতিটি Pod সমান resource পাবে।
3. **Add enough overhead to keep the node stable** — OS, kubelet এবং অন্যান্য workload-এর জন্য পর্যাপ্ত resource রাখতে হবে।
4. **Same requests for containers & initContainers** — দুটোতেই একই resource request দিতে হবে।
5. **You don’t need to change limits** — শুধু requests change করবে, limits untouched থাকবে।
6. **Final check** — 3 replicas running এবং সব Pod Ready।

## **PART 2: Exam Environment তৈরি**

### **🔹 Step 1: Namespace তৈরি**

```bash
kubectl create namespace relative-fawn
vi wordpress.yaml
```

```yaml
apiVersion: apps/v1 # https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
kind: Deployment
metadata:
  name: wordpress
  namespace: relative-fawn
spec:
  replicas: 3
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      initContainers:
      - name: init-myservice
        image: busybox
        command: ['sh', '-c', 'echo The app is running!']
      containers:
      - name: wordpress
        image: wordpress
        ports:
        - containerPort: 80
```

### **🔹 Apply command**

```bash
kubectl apply -f wordpress.yaml
```

### **🔹 Check**

```bash
kubectl get pods -n relative-fawn
```

## **⚙️ PART 3: Node Resource বের করা (VERY IMPORTANT)**

👉 Exam-এ manually করবে।

```bash
kubectl get nodes
kubectl describe node worker1
```

**Example Capacity:**

```text
cpu:                2 👉 usable = 1.5 core
memory:             1986296Ki≈ ~1.9Gi

```

👉 `Allocatable` এবং `Allocated resources` দেখে usable resource নির্ধারণ করবে। নিচের values উদাহরণ মাত্র।

### **➗ Divide by 3 Pods**

- CPU: usable 1.5 cores / 3 = 0.5 CPU = `500m`
- Memory: usable 1200Mi / 3 = `400Mi`

### **✅ FINAL ANSWER (EXAMPLE EXAM VALUE)**

```yaml
cpu: "500m"
memory: "400Mi"
```

### **Checking**

```bash
kubectl get deploy -A | grep wordpress
```

### **🔹 Step 1: Deployment scale to 0**

```bash
kubectl scale deployment wordpress --replicas=0 -n relative-fawn
```

**Note:** এতে WordPress সাময়িকভাবে unavailable হবে।

### **🔹 Step 2: Edit Deployment**

```bash
kubectl edit deployment wordpress -n relative-fawn
```

👉 Existing Deployment-এ শুধু `resources.requests` এবং `replicas: 3` update করবে। Existing limits ও অন্যান্য configuration অপরিবর্তিত রাখবে।

```yaml
apiVersion: apps/v1  #https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
kind: Deployment
metadata:
  name: wordpress
  namespace: relative-fawn
spec:
  replicas: 3
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
      - name: wordpress
        image: wordpress
        ports:
        - containerPort: 80
          protocol: TCP
        resources: # https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
          requests:
            cpu: "500m"
            memory: "400Mi"
      initContainers: # https://kubernetes.io/docs/concepts/workloads/pods/init-containers/
      - name: init-myservice
        image: busybox
        command:
        - sh
        - -c
        - echo init
        resources:
          requests:
            cpu: "500m"
            memory: "400Mi"
      dnsPolicy: ClusterFirst
```

👉 `kubectl edit` save করলে apply হয়ে যাবে। আলাদা YAML method ব্যবহার করলে updated manifest-টি save করে apply করবে:

```bash
kubectl apply -f wordpress.yaml
```

### **🔍 Final Verification**

```bash
kubectl rollout status deployment/wordpress -n relative-fawn
kubectl get deployment wordpress -n relative-fawn
kubectl get pods -n relative-fawn
```

## **Lab Clean**

### **Step 1: Lab resources delete করো**

```bash
kubectl delete all --all -n relative-fawn
```

👉 শুধু practice environment-এ চালাবে। এই command namespace-এর `all` category-এর resources delete করে, সব ধরনের resource নয়।
