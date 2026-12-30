# patched

Container images with updated OS packages, built by the [remediator](https://github.com/gucio1200/remediator) operator.

## Naming

```text
ghcr.io/gucio1200/patched/<registry>/<path>:<tag>-patched
```

`<registry>/<path>:<tag>` is the upstream image. Docker Hub images use `docker.io` and official ones `docker.io/library`, so `python:3.15-alpine` becomes `ghcr.io/gucio1200/patched/docker.io/library/python:3.15-alpine-patched`.

## How they are made

The operator runs in Kubernetes. When no newer upstream build fixes a deployed image, it updates the OS packages of that image there with [Copa](https://github.com/project-copacetic/copacetic), adds the new layers as a file to the release `handover` and starts the workflow [Publish Image](.github/workflows/publish-image.yaml). The workflow puts the layers on the upstream image and pushes the result under the name above. The operator then opens a pull request that pins its digest.

A patched image keeps every layer of the upstream image and gets one or two more with the updated packages. The files of the release are removed after a day.
