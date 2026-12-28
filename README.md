# New Helm charts

Hourly lists of charts newly added to
[ArtifactHub](https://artifacthub.io/), the discovery hub for cloud-native
packages. Charts are read from the [ArtifactHub search API](
https://artifacthub.io/docs/api/) sorted by last update; because the results
carry no creation timestamp, each candidate is checked against its package
detail endpoint, whose earliest chart version timestamp decides whether the
chart was newly tracked by ArtifactHub inside the window (a first release or
a first sync of the chart).
A GitHub Actions workflow runs every hour, fetches the charts added since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-helm-charts-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-28 11:21 UTC

New charts added between 2026-12-28 10:21 UTC and 2026-12-28 11:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-28T11-21-20-073741Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-28 10:22:04 | [kretto](https://artifacthub.io/packages/helm/kretto/kretto) | kretto | 0.3.1 | Kubernetes operator that runs Action jobs — from a queue, the HTTP API, the web… |
| 2026-12-28 10:22:04 | [kretto-action](https://artifacthub.io/packages/helm/kretto-action/kretto-action) | kretto-action | 0.2.1 | Action CR (kretto.io/v1alpha1) for the kretto operator |
| 2026-12-28 10:57:13 | [monitoring-health-stack](https://artifacthub.io/packages/helm/quench-monitoring-health-stack/monitoring-health-stack) | quench-monitoring-healt… | 1.0.2026122800 | Know when your monitoring itself has stopped: alerts for a Prometheus or Alertm… |
| 2026-12-28 10:57:20 | [secrets-health-stack](https://artifacthub.io/packages/helm/quench-secrets-health-stack/secrets-health-stack) | quench-secrets-health-s… | 1.0.2026122800 | Know when a secret stops syncing, before the app fails on an old password: aler… |
| 2026-12-28 11:07:29 | [bazarr](https://artifacthub.io/packages/helm/lbenicio-community/bazarr) | lbenicio-community | 0.1.0 | Bazarr (Sonarr, Radarr, Prowlarr, Bazarr, etc.) |
| 2026-12-28 11:07:29 | [glance](https://artifacthub.io/packages/helm/lbenicio-community/glance) | lbenicio-community | 0.1.3 | A Helm chart for glance |
| 2026-12-28 11:07:29 | [helm-pilot](https://artifacthub.io/packages/helm/lbenicio-community/helm-pilot) | lbenicio-community | 0.2.4 | AI-powered Helm management dashboard for Kubernetes clusters |
| 2026-12-28 11:07:29 | [homebridge](https://artifacthub.io/packages/helm/lbenicio-community/homebridge) | lbenicio-community | 0.1.22 | Homebridge with managed or existing persistent storage, including NFS and local… |
| 2026-12-28 11:07:29 | [jellyfin](https://artifacthub.io/packages/helm/lbenicio-community/jellyfin) | lbenicio-community | 0.1.0 | Jellyfin (Sonarr, Radarr, Prowlarr, Bazarr, etc.) |
| 2026-12-28 11:07:29 | [jellyseerr](https://artifacthub.io/packages/helm/lbenicio-community/jellyseerr) | lbenicio-community | 0.1.0 | Jellyseerr (Sonarr, Radarr, Prowlarr, Bazarr, etc.) |
| 2026-12-28 11:07:29 | [kubernetes-dashboard](https://artifacthub.io/packages/helm/lbenicio-community/kubernetes-dashboard) | lbenicio-community | 7.14.12 | General-purpose web UI for Kubernetes clusters |
| 2026-12-28 11:07:29 | [listmonk](https://artifacthub.io/packages/helm/lbenicio-community/listmonk) | lbenicio-community | 0.1.0 | Self-hosted newsletter and mailing list manager |
| 2026-12-28 11:07:29 | [minio-storage](https://artifacthub.io/packages/helm/lbenicio-community/minio-storage) | lbenicio-community | 0.1.2 | Single-instance MinIO with S3-only credentials, TLS, and the storage-node data… |
| 2026-12-28 11:07:29 | [ping](https://artifacthub.io/packages/helm/lbenicio-community/ping) | lbenicio-community | 0.1.1 | Blackbox exporter for probing endpoints |
| 2026-12-28 11:07:29 | [pod-cleaner](https://artifacthub.io/packages/helm/lbenicio-community/pod-cleaner) | lbenicio-community | 0.1.1 | CronJob that periodically cleans up completed pods |
| 2026-12-28 11:07:29 | [postgres-cnpg](https://artifacthub.io/packages/helm/lbenicio-community/postgres-cnpg) | lbenicio-community | 0.1.1 | CloudNativePG single-instance cluster and stable service for the local storage… |
| 2026-12-28 11:07:29 | [prowlarr](https://artifacthub.io/packages/helm/lbenicio-community/prowlarr) | lbenicio-community | 0.1.0 | Prowlarr (Sonarr, Radarr, Prowlarr, Bazarr, etc.) |
| 2026-12-28 11:07:29 | [qbittorrent](https://artifacthub.io/packages/helm/lbenicio-community/qbittorrent) | lbenicio-community | 0.1.0 | Qbittorrent (Sonarr, Radarr, Prowlarr, Bazarr, etc.) |
| 2026-12-28 11:07:29 | [radarr](https://artifacthub.io/packages/helm/lbenicio-community/radarr) | lbenicio-community | 0.1.0 | Radarr (Sonarr, Radarr, Prowlarr, Bazarr, etc.) |
| 2026-12-28 11:07:29 | [rke2-multus](https://artifacthub.io/packages/helm/lbenicio-community/rke2-multus) | lbenicio-community | 4.3.118-lbenicio.1 | Multus Helm chart for Kubernetes |
| 2026-12-28 11:07:29 | [rpi4-v4l2-device-plugin](https://artifacthub.io/packages/helm/lbenicio-community/rpi4-v4l2-device-plugin) | lbenicio-community | 0.1.0 | Allocate Raspberry Pi 4 V4L2 H.264 decoder and encoder devices to Kubernetes wo… |
| 2026-12-28 11:07:29 | [searxng](https://artifacthub.io/packages/helm/lbenicio-community/searxng) | lbenicio-community | 0.1.3 | Privacy-respecting metasearch engine with managed or existing PVCs, including N… |
| 2026-12-28 11:07:29 | [smtp](https://artifacthub.io/packages/helm/lbenicio-community/smtp) | lbenicio-community | 0.1.4 | A Helm chart for smtp |
| 2026-12-28 11:07:29 | [sonarr](https://artifacthub.io/packages/helm/lbenicio-community/sonarr) | lbenicio-community | 0.1.0 | Sonarr (Sonarr, Radarr, Prowlarr, Bazarr, etc.) |
| 2026-12-28 11:07:29 | [speedtest](https://artifacthub.io/packages/helm/lbenicio-community/speedtest) | lbenicio-community | 0.1.0 | Internet performance exporter (speedtest, fast.com) |
| 2026-12-28 11:07:29 | [stremio](https://artifacthub.io/packages/helm/lbenicio-community/stremio) | lbenicio-community | 0.1.11 | Helm chart for Stremio server, web client, metadata worker, Torrentio addon, an… |
| 2026-12-28 11:07:29 | [timemachine](https://artifacthub.io/packages/helm/lbenicio-community/timemachine) | lbenicio-community | 0.1.6 | Time Machine Samba backup server with managed named local PVs, PVCs, and Storag… |
| 2026-12-28 11:07:29 | [uptime-kuma](https://artifacthub.io/packages/helm/lbenicio-community/uptime-kuma) | lbenicio-community | 0.1.4 | A self-hosted monitoring tool like Uptime Robot |
| 2026-12-28 11:07:29 | [whoami](https://artifacthub.io/packages/helm/lbenicio-community/whoami) | lbenicio-community | 0.1.2 | A Helm chart for whoami |
| 2026-12-28 11:09:57 | [box-operator](https://artifacthub.io/packages/helm/box-operator/box-operator) | box-operator | 0.1.1 | Kubernetes operator for Strands Box. Runs AI agents in a Box with one policy ea… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
