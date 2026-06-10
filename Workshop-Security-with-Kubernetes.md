# Workshop Security with Kubernetes
* Use [minikube](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fmacos%2Farm64%2Fstable%2Fbinary+download)
* [kubectl](https://kubernetes.io/docs/tasks/tools/)
* Docker
* [Helm](https://helm.sh/docs/intro/install/)
* [jq](https://jqlang.org/)

## 1. Kubernetes Security Fundamentals
* Authentication and Authorization
* Admission Control
* Pod Security
* Network Security
* Secret Management

## 2. Deploy vulnerable workload !!
* Running as root
* No resource limit
* No NetworkPolicy
* No securityContext

File `bad.yml`
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
```

Deploy
```
$kubectl apply -f bad.yml
```

Check
```
$kubectl get pod
$kubectl describe pod

$kubectl get deployment
$kubectl get replicaset
```