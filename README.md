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

## Latest list — 2026-12-16 04:22 UTC

New charts added between 2026-12-16 03:21 UTC and 2026-12-16 04:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-16T04-22-08-978228Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-16 03:30:01 | [pypiserver](https://artifacthub.io/packages/helm/quench-pypiserver/pypiserver) | quench-pypiserver | 1.0.2026121700 | pypiserver: a minimal PyPI-compatible index for private Python packages, with u… |
| 2026-12-16 04:20:24 | [reposilite](https://artifacthub.io/packages/helm/quench-reposilite/reposilite) | quench-reposilite | 1.0.2026121700 | Reposilite: a lightweight Maven repository manager that hosts and proxies Maven… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
