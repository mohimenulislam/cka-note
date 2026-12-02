Q1. Horizontal Pod Autoscaler (HPA)
Question 1
Create a new HorizontalPodAutoscaler (HPA) named `apache-server` in the `autoscale` namespace. This HPA must target the existing Deployment called `apacheserver` in the `autoscale` namespace.
Set the HPA to aim for 50% CPU usage per Pod. Configure it to have at least 1 Pod and no more than 4 Pods. Also, set the downscale stabilization window to 30 seconds.

Answer

**🔶 Step 1: **
প্রশ্নটা সহজ ভাষায় বুঝি, তোমার কাজ হলো:
👉 একটা HorizontalPodAutoscaler (HPA) তৈরি করতে হবে।
📌 **নাম:** `apache-server` 

📌 **Namespace:** `autoscale`

📌 **Target (যাকে scale করবে):** Deployment `apacheserver`

📌 **Scaling rule:** CPU utilization target = 50% of CPU requests

📌 **Pod limit:** Minimum: 1, Maximum: 4

📌 **Extra config:** Downscale stabilization window = 30 seconds

👉 মানে scale down করার সময় আগের 30 সেকেন্ডের scaling recommendations বিবেচনা করবে।

**🔶 Step 2: Home Lab Setup**

🔹 Step 2.1: Namespace তৈরি

```bash
kubectl create namespace autoscale
```
👉 Check:
```bash
kubectl get ns
```
**🔹 Step 2.2: Deployment তৈরি (apacheserver)**

👉 Exam-এ usually Deployment আগে থেকেই থাকে।
👉 কিন্তু practice করার জন্য আমরা তৈরি করবো।
```bash
vi deployment.yaml
```
```yaml
apiVersion: apps/v1
kind: Deployment   # https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
metadata:
  name: apacheserver
  namespace: autoscale
spec:
  replicas: 1
  selector:
    matchLabels:
      app: apache
  template:
    metadata:
      labels:
        app: apache
    spec:
      containers:
      - name: apache-container
        image: httpd:2.4
        resources:   # https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
          requests:
            cpu: "100m"
          limits:
            cpu: "200m"
        ports:
        - containerPort: 80
```
🔹 Apply command:
```bash
kubectl apply -f deployment.yaml
```
**🔹 Step 2.3: Metrics Server check**
👉 CPU-based HPA কাজ করার জন্য Metrics Server (বা অন্য Resource Metrics API provider) লাগবে।
```bash
kubectl get deployment metrics-server -n kube-system
```
**🔶 Step 3: HPA তৈরি (Exam Part)**
এটাই আসল question solve করা।
```bash
vi hpa.yaml
```
```yaml
apiVersion: autoscaling/v2  # https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/
kind: HorizontalPodAutoscaler
metadata:
  name: apache-server
  namespace: autoscale
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: apacheserver
  minReplicas: 1
  maxReplicas: 4
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 30
```
🔹 Apply command:
```bash
kubectl apply -f hpa.yaml
```
**🔶 Step 4: Another Answer (Imperative Method)**
```bash
kubectl autoscale deployment apacheserver -n autoscale --cpu=50% --min=1 --max=4 --name=apache-server
```
```bash
kubectl edit hpa apache-server -n autoscale
```
Add or update under `spec`:
```yaml
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 30
```
Verify:
```bash
kubectl describe hpa apache-server -n autoscale
```
**🔶 Step 5: Check everything**
```bash
kubectl get hpa -n autoscale
```
**🔶 Step 6: Test scaling (practice)**
```bash
kubectl get hpa -n autoscale -w
```
Practice শেষ হলে namespace delete করতে পারো। Namespace delete করলে এর মধ্যে থাকা namespaced resources-ও delete হবে।
```bash
kubectl delete namespace autoscale
```
