# homelab

Kubernetes manifests for my single-node home cluster: k3s on an old
HP Pavilion x360 laptop, running Home Assistant, a Matter server and my
own projects.

## What runs here

| Service | Namespace | Notes |
| --- | --- | --- |
| Home Assistant | `home-assistant` | Smart home hub, host network for device discovery |
| Matter server (matter.js) | `home-assistant` | Controls Matter/Thread devices via a Google Nest Hub as Thread border router |
| PostgreSQL | `postgres` | Shared database for apps, only reachable inside the cluster |
| receipt-insights | `receipt-insights` | Nightly job that imports Lidl Plus receipts into PostgreSQL, web app on port 30080 |

## Setup

- HP Pavilion 11 x360: 4 GB RAM, 128 GB SSD
- Debian 13, k3s (Traefik disabled)
- Tailscale on the host for remote access
- Flux syncs the cluster from this repository

## Layout

```
clusters/pavilion/ Flux entry point: what runs on this cluster
apps/              one folder per service
infrastructure/    cluster-wide resources, e.g. storage classes
```
