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

## Latest list — 2026-12-15 15:22 UTC

New charts added between 2026-12-15 14:20 UTC and 2026-12-15 15:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-15T15-22-22-91091Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-15 14:25:25 | [headlamp-gui](https://artifacthub.io/packages/helm/syntasso/headlamp-gui) | syntasso | 0.39.0 | SKE GUI based on Headlamp. The new SKE GUI installs through the ske-operator ch… |
| 2026-12-15 14:39:13 | [unoom](https://artifacthub.io/packages/helm/quench-unoom/unoom) | quench-unoom | 1.0.2026121500 | unoom: finds Kubernetes containers OOM killed by, or living at, their memory li… |
| 2026-12-15 14:55:25 | [deletesense](https://artifacthub.io/packages/helm/deletesense-helm/deletesense) | deletesense-helm | 1.0.0 | Preview and guard Kubernetes resource deletions |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
