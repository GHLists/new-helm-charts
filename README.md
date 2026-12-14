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

## Latest list — 2026-12-14 15:20 UTC

New charts added between 2026-12-14 14:22 UTC and 2026-12-14 15:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-14T15-20-24-538842Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-14 15:14:31 | [element-web](https://artifacthub.io/packages/helm/quench-element-web/element-web) | quench-element-web | 1.0.2026121400 | Element Web, the Matrix web client, served as static files by nginx. Point it a… |
| 2026-12-14 15:15:27 | [unthrottle](https://artifacthub.io/packages/helm/quench-unthrottle/unthrottle) | quench-unthrottle | 1.0.2026121401 | unthrottle: finds Kubernetes containers throttled by their CPU limits. An agent… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
