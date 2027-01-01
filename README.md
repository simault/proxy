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

## About Simault

Simault gives every AI agent its own identity, adds credentials on the way so the agent never holds them, asks a person to approve risky actions, and ends an agent's access when you say so. It runs on your own servers, next to the identity provider you already have.

| | |
| :--- | :--- |
| **Get it** | [Latest release](https://github.com/simault/releases/releases/latest) · [Quickstart](https://github.com/simault/releases#quickstart) · [Demos](https://github.com/simault/demos) · [Website](https://www.simault.com) |
| **Needs** | MongoDB 9.0. Without containers, also Java 25.0.4 or later |
| **Licence** | Simault Core is source-available under the Business Source License 1.1 (`BUSL-1.1`). The client SDKs are `MIT` |
| **Security** | No independent security review yet. Known gaps and how to report a problem: [security policy](https://github.com/simault/releases/blob/main/SECURITY.MD) |
| **Contact** | [hello@simault.com](mailto:hello@simault.com) |

## About this repository

It holds the releases of this image, not its source code. Releases, known gaps, security reports and licence information are in [simault/releases](https://github.com/simault/releases). The licence text is also in the image, under `/usr/share/licenses/simault/`.
