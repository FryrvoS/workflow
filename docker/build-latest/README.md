# @docker/build-latest

auto build docker and push latest

### usage

```bash
name: staging-image

on:
  push:
    branches:
      - main

jobs:
  build:
    uses: fryrvo/workflow/.forgejo/workflows/docker_build-latest.yml@main
    secrets:
      REGISTRY_USER: ${{ secrets.DOCKER_USER }}
      REGISTRY_TOKEN: ${{ secrets.GHCR_TOKEN }}
```


.forgejo/workflow_config.yml
```bash
BUILD_LATEST_REGISTRY=ghcr.io
BUILD_LATEST_IMAGE=gitlgbt/forgejo:latest
BUILD_LATEST_BUILD_ARGS=--build-arg RELEASE_VERSION=latest
```

user name use 
```
DOCKER_USER
```

token
```
DOCKER_TOKEN
```

this can be change