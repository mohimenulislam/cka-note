Question 2: Ingress

Create a new Ingress resource as follows:

Name: `echo`

Namespace: `sound-repeater`

Exposing Service: `echoserver-service` on `http://example.org/echo`

Service port: `8080`

## Answer
👉 Ingress কি?

Ingress হলো Kubernetes এর একটি resource যা external HTTP/HTTPS traffic cluster এর ভিতরের Service-এ পাঠানোর routing rules নির্ধারণ করে।

👉 এখানে তোমাকে করতে হবে:

একটি Ingress resource তৈরি করতে হবে 

যার নাম হবে → `echo`

Namespace → `sound-repeater`

এটা expose করবে → `echoserver-service`

URL হবে → `http://example.org/echo`

Service Port → `8080`

---
## ✅ Step 1: Namespace তৈরি করা
```bash
kubectl create namespace sound-repeater
```
---
## PART 2: Main Exam Task (Ingress তৈরি)
```bash
vi ingress.yaml
```
```yaml
apiVersion: networking.k8s.io/v1  #https://kubernetes.io/docs/concepts/services-networking/ingress/ (host 21/57)
kind: Ingress
metadata:
  name: echo
  namespace: sound-repeater
spec:
  rules:
  - host: example.org
    http:
      paths:
      - path: /echo
        pathType: Prefix
        backend:
          service:
            name: echoserver-service
            port:
              number: 8080
```
📌 Official Documentation — Ingress (host 21/57)
Apply command:
```bash
kubectl apply -f ingress.yaml
```
Test:
👉 Browser এ তুমি লিখবে:
```text
http://example.org/echo
```
Ingress Controller, host mapping এবং backend Service সঠিকভাবে configured থাকলে response পাওয়া যাবে।
Verify Commands (Exam এ খুব important)
```bash
kubectl get ingress -n sound-repeater
kubectl describe ingress echo -n sound-repeater
```
---
Step 3: Clean resources inside first
Existing Ingress delete:
```bash
kubectl delete ingress echo -n sound-repeater
```
---
Namespace force finalize (শুধু stuck namespace-এর জন্য)
সতর্কতা: Finalizer force remove করলে orphaned resources থেকে যেতে পারে। সাধারণ cleanup-এর জন্য এটি ব্যবহার করবে না।
```bash
kubectl get ns test -o json | \
jq '.spec.finalizers=[]' | \
kubectl replace --raw "/api/v1/namespaces/test/finalize" -f -
```
