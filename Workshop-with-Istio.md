# Workshop with [Istio](https://istio.io/latest/docs/setup/getting-started/)
* Network policy
* Canary release/deployment -> TODO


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
$kubectl get service -n demo
$kubectl get pods -n demo
NAME                       READY   STATUS    RESTARTS   AGE
httpbin-5695765667-47558   2/2     Running   0          2m24s
sleep-7bf44b8df8-wwt75     2/2     Running   0          116s

```

Create new pod=curl
```
$kubectl run curl \
  -n demo \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 1d
```

List of all pod
```
$kubectl get pods -n demo
NAME                       READY   STATUS    RESTARTS   AGE
curl                       2/2     Running   0          20s
httpbin-5695765667-47558   2/2     Running   0          2m25s
sleep-7bf44b8df8-wwt75     2/2     Running   0          117s
```

## 6. Test Traffic Before Policy

From `sleep` to `httpbin`
```
$kubectl exec -n demo deploy/sleep -c sleep -- curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/get
```
From `curl` to `httpbin`
```
$kubectl exec -n demo curl -- curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/get
```

## 7. Enable STRICT mTLS
```
$cat <<EOF | kubectl apply -n demo -f -
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: demo-mtls
spec:
  mtls:
    mode: STRICT
EOF
```

Check
```
$kubectl get peerauthentication -n demo
NAME        MODE     AGE
demo-mtls   STRICT   6s
```

Test all again !!
* must pass all

## 8. Create Default Deny Policy
* Deny all requests to `httpbin`

```
$cat <<EOF | kubectl apply -n demo -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: httpbin-deny-all
spec:
  selector:
    matchLabels:
      app: httpbin
EOF
```

Test all again
* should got 403 !!

## 9. Allow Only sleep ServiceAccount
```
$kubectl get deploy sleep -n demo -o jsonpath='{.spec.template.spec.serviceAccountName}'
```

Create policy
```
$cat <<EOF | kubectl apply -n demo -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: httpbin-allow-sleep
spec:
  selector:
    matchLabels:
      app: httpbin
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - cluster.local/ns/demo/sa/sleep
EOF
```

Delete deny all policy
```
$kubectl delete authorizationpolicy httpbin-deny-all -n demo
```

Test again = 200
```
$kubectl exec -n demo deploy/sleep -c sleep -- \
  curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/get
```

Test again from `curl` = 403
```
$kubectl exec -n demo curl -- \
  curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/get
```
