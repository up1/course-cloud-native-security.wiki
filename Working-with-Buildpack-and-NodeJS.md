# Working with [Buildpack](https://buildpacks.io/) and NodeJS

## Install Pack
* https://buildpacks.io/docs/for-platform-operators/how-to/integrate-ci/pack/

## NodeJS

File `package.json` to add [NodeJs Runtime](https://docs.cloud.google.com/static/docs/buildpacks/runtime-support#node.js)
```
"engines": {
  "node": "24.x.x"
}
```

## Build image with Google Cloud Builder
```
$pack build myapp:2.0 --builder gcr.io/buildpacks/builder:v1
```

## Build image with Paketo Builder
```
$pack build myapp:3.0 --builder gpaketobuildpacks/builder-jammy-base
```
