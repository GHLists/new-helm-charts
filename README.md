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

## Latest list — 2026-12-17 14:22 UTC

New charts added between 2026-12-17 13:19 UTC and 2026-12-17 14:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-17T14-22-30-625689Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-17 14:10:28 | [sdrangel](https://artifacthub.io/packages/helm/chrisfu/sdrangel) | chrisfu | 0.1.0 | Headless SDRangel (sdrangelsrv) software defined radio server for Kubernetes, w… |
| 2026-12-17 14:22:02 | [mocklet](https://artifacthub.io/packages/helm/mocklet/mocklet) | mocklet | 1.0.0 | Self-hosted Mocklet server (HAR-based API mocking service) |
| 2026-12-17 14:22:02 | [mocklet-runner](https://artifacthub.io/packages/helm/mocklet-runner/mocklet-runner) | mocklet-runner | 1.0.0 | Mocklet hybrid runner - serves a Mocklet Cloud workspace's mocks inside your ne… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
