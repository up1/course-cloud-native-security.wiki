# Workshop with [Istio](https://istio.io/latest/docs/setup/getting-started/)


## Start cluster with miniKube
```
$minikube version
$kubectl version --client

$minikube start --cpus=4 --memory=8192
$kubectl get nodes
```

## Install [istioctl](https://istio.io/latest/docs/ops/diagnostic-tools/istioctl/)
```
$istioctl version
$istioctl proxy-status
```

## Install Istio
```
$istioctl install --set profile=demo -y
$kubectl get pods -n istio-system
```

## Enable sidecar injection
```
$kubectl create namespace demo
$kubectl label namespace demo istio-injection=enabled

$kubectl get ns demo --show-labels
```