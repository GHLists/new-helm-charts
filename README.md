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

## Latest list — 2026-12-24 15:19 UTC

New charts added between 2026-12-24 14:22 UTC and 2026-12-24 15:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-24T15-19-12-45732Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-24 14:39:13 | [qorkv](https://artifacthub.io/packages/helm/qorkv/qorkv) | qorkv | 1.7.0 | Zero-Trust Hybrid RAM + AES-256-GCM Warm Disk KV, SQL, Vector & Queue Engine in… |
| 2026-12-24 14:40:59 | [kamaji-crds](https://artifacthub.io/packages/helm/clastix/kamaji-crds) | clastix | 0.0.0+latest | Kamaji is the Hosted Control Plane Manager for Kubernetes. |
| 2026-12-24 14:49:34 | [jellyfin](https://artifacthub.io/packages/helm/quench-jellyfin/jellyfin) | quench-jellyfin | 1.0.2026122400 | Jellyfin: a self-hosted media server for movies, music, books and live TV with… |
| 2026-12-24 14:49:52 | [rundeck](https://artifacthub.io/packages/helm/quench-rundeck/rundeck) | quench-rundeck | 1.0.2026122400 | Runbook automation: run scripts and commands across your servers on demand or o… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
