# Workshop with [Istio](https://istio.io/latest/docs/setup/getting-started/)


## 1. Start cluster with miniKube
```
$minikube version
$kubectl version --client

$minikube start --cpus=4 --memory=8192
$kubectl get nodes
```

## 2. Install [istioctl](https://istio.io/latest/docs/ops/diagnostic-tools/istioctl/)
```
$istioctl version
$istioctl proxy-status
```

## 3. Install Istio
```
$istioctl install --set profile=demo -y

$kubectl get pods -n istio-system
NAME                                    READY   STATUS    RESTARTS   AGE
istio-egressgateway-597878bf9d-dv87v    1/1     Running   0          54s
istio-ingressgateway-64784d45c6-mnrbr   1/1     Running   0          54s
istiod-85756c887c-pxxsm                 1/1     Running   0          78s
```

## 4. Enable sidecar injection
* namespace=demo
```
$kubectl create namespace demo
$kubectl label namespace demo istio-injection=enabled

$kubectl get ns demo --show-labels
NAME   STATUS   AGE   LABELS
demo   Active   18s   istio-injection=enabled,kubernetes.io/metadata.name=demo
```

## 5. Deploy sample application in `namespace=demo`
* sleep  -->  httpbin
* curl   -->  httpbin

```
$kubectl apply -n demo -f https://raw.githubusercontent.com/istio/istio/master/samples/httpbin/httpbin.yaml

$kubectl apply -n demo -f https://raw.githubusercontent.com/istio/istio/master/samples/sleep/sleep.yaml
```

List of pod and service
```
$kubectl get pods -n demo
$kubectl get service -n demo
```
