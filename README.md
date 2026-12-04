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

## Latest list — 2026-12-04 16:21 UTC

New charts added between 2026-12-04 15:21 UTC and 2026-12-04 16:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-04T16-21-08-143757Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-04 15:49:20 | [vaultwarden-helm](https://artifacthub.io/packages/helm/vaultwarden-chart/vaultwarden-helm) | vaultwarden-chart | 1.0.0 | Vaultwarden password manager for Kubernetes with durable storage and optional H… |
| 2026-12-04 16:03:04 | [mock-server](https://artifacthub.io/packages/helm/mock-server/mock-server) | mock-server | 9.2.0 | A drop-in for MockServer, written in Rust: MockServer's REST API, command line,… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
