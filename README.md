# patched

Container images with updated OS packages, built by the [remediator](https://github.com/gucio1200/remediator) operator.

## Naming

```text
ghcr.io/gucio1200/patched/<registry>/<path>:<tag>-patched
```

`<registry>/<path>:<tag>` is the upstream image. Docker Hub images use `docker.io` and official ones `docker.io/library`, so `python:3.15-alpine` becomes `ghcr.io/gucio1200/patched/docker.io/library/python:3.15-alpine-patched`.

## How they are made

The operator runs in Kubernetes. When no newer upstream build fixes a deployed image, it updates the OS packages of that image with [Copa](https://github.com/project-copacetic/copacetic), pushes the result under the name above and opens a pull request that pins its digest.

Before the first push of an image it starts the workflow [Create Package](.github/workflows/create-package.yaml), which pushes an empty image with the tag `empty`. A package created by a workflow of this repository is public from the start.
