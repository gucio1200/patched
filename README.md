# patched

Container images patched by the [remediator](https://github.com/gucio1200/remediator) operator.

## Naming

```text
ghcr.io/gucio1200/patched/<registry>/<path>:<tag>-patched
```

`<registry>/<path>:<tag>` is the upstream image. Docker Hub images use `docker.io` and official ones `docker.io/library`, so `python:3.15-alpine` becomes `ghcr.io/gucio1200/patched/docker.io/library/python:3.15-alpine-patched`.

## How they are made

The remediator operator runs in Kubernetes. When no newer upstream build fixes a deployed image, it patches the image with [Copa](https://github.com/project-copacetic/copacetic), publishes it under the name above and signs it keyless with [cosign](https://github.com/sigstore/cosign).

```sh
cosign verify ghcr.io/gucio1200/patched/<registry>/<path>:<tag>-patched \
  --certificate-identity-regexp '^https://github\.com/gucio1200/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```
