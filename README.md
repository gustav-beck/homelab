# homelab

Kubernetes manifests for my single-node home cluster: k3s on an old
HP Pavilion x360 laptop, running Home Assistant, a Matter server and my
own projects. Everything on the cluster is set up from this repository (GitOps).

## What runs here

| Service | Namespace | Notes |
| --- | --- | --- |
| [Home Assistant](https://www.home-assistant.io/) | `home-assistant` | Smart home hub, host network for device discovery |
| Matter server ([matter.js](https://github.com/matter-js/matter.js)) | `home-assistant` | Controls Matter/Thread devices via a Google Nest Hub as Thread border router |
| [PostgreSQL](https://www.postgresql.org/) | `postgres` | Shared database for apps, only reachable inside the cluster |
| [receipt-insights](https://github.com/gustav-beck/receipt-insights) | `receipt-insights` | Nightly job that imports Lidl Plus receipts into PostgreSQL, web app on port 30080 |

## How it works

```mermaid
flowchart LR
    push[git push] --> repo[(this repository)]
    repo -->|pulled every minute| flux[Flux in the cluster]
    flux --> infra["infrastructure/<br>storage class, PostgreSQL"]
    infra -->|once healthy| apps["apps/<br>Home Assistant, Matter, receipt-insights"]
```

- Nothing is applied by hand: Flux watches `main` and applies `clusters/pavilion`
- `infrastructure/` (storage class, PostgreSQL) comes first; `apps/` only once it is healthy
- Deleting a file here removes its resources from the cluster (prune)
- Secrets are encrypted with SOPS and age; only the values are encrypted, names stay readable
- Flux decrypts them with the age key in the cluster; the private key is never in Git
- Images are pinned to a version or commit SHA; an update is a commit that changes the tag
- `local-path-retain` keeps volumes on disk when their claim is deleted, e.g. Matter pairings

## Setup

- HP Pavilion 11 x360: 4 GB RAM, 128 GB SSD
- Debian 13, [k3s](https://k3s.io/) (Traefik disabled)
- [Tailscale](https://tailscale.com/) on the host for remote access
- [Flux](https://fluxcd.io/), [SOPS](https://github.com/getsops/sops) with [age](https://github.com/FiloSottile/age), [Kustomize](https://kustomize.io/)

## Layout

```
apps/              one folder per service
clusters/pavilion/ Flux entry point: Flux itself and what it applies, in order
infrastructure/    cluster-wide building blocks: storage class, PostgreSQL
.sops.yaml         which files SOPS encrypts, and the public age key
```

## License

MIT, see [LICENSE](LICENSE).
