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

## Latest list — 2026-12-23 22:19 UTC

New charts added between 2026-12-23 21:19 UTC and 2026-12-23 22:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-23T22-19-24-492532Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-23 22:11:19 | [biatec-feature](https://artifacthub.io/packages/helm/biatec-feature/biatec-feature) | biatec-feature | 0.1.0 | Self-hosted feature flags and A/B tests for OpenFeature: control plane and admi… |
| 2026-12-23 22:11:19 | [biatec-feature-edge](https://artifacthub.io/packages/helm/biatec-feature-edge/biatec-feature-edge) | biatec-feature-edge | 0.1.0 | Self-hosted feature flags and A/B tests for OpenFeature: edge that evaluates th… |
| 2026-12-23 22:12:37 | [ledge](https://artifacthub.io/packages/helm/ledge/ledge) | ledge | 0.1.0 | ledge-rs — git-style version control for data lakes (stateless HTTP service ove… |
| 2026-12-23 22:12:54 | [monize](https://artifacthub.io/packages/helm/monize/monize) | monize | 1.24.1 | Helm chart for the Monize personal finance application (backend + frontend) |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
