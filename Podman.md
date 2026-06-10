# Working with [Podman](https://podman.io/docs/installation)

## Install and Start on MacOS
```
$brew tap slp/krunkit
$brew install krunkit

$podman machine init
$podman machine start
$podman info
```

## Build image
```
$podman image build -t demo:bad -f Dockerfile.bad .
```