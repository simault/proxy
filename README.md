# Simault Proxy

A small proxy that runs beside an AI agent. It signs in to Simault with its own identity and adds the credential to each allowed call, so the agent never sees the secret.

**Image:** `ghcr.io/simault/proxy:1.1.0` for linux/amd64 and linux/arm64. It runs as a non-root user and has no shell.

## Use it

```bash
docker run --rm ghcr.io/simault/proxy:1.1.0 --help
```

In Kubernetes, run it as a native sidecar, or let the [webhook](https://github.com/simault/webhook) add it to your pods.

It needs a Simault server. Start one with the [quickstart](https://github.com/simault/releases#readme).

## Verify it

You need [cosign](https://github.com/sigstore/cosign) 3 or later.

```bash
cosign verify ghcr.io/simault/proxy:1.1.0 \
  --certificate-identity-regexp='^https://github.com/simault/releases/.github/workflows/publish-image.yml@' \
  --certificate-oidc-issuer='https://token.actions.githubusercontent.com'
```

## Without access to ghcr.io

Each [release](https://github.com/simault/proxy/releases) has the same image as a file:

```bash
skopeo copy --all oci-archive:simault-proxy-1.1.0-image.oci.tar docker://registry.example.com/simault/proxy:1.1.0
```

## About this repository

It holds the releases of this image, not its source code. Releases, known gaps, security reports and licence information are in [simault/releases](https://github.com/simault/releases). The licence text is also in the image, under `/usr/share/licenses/simault/`.
