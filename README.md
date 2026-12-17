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

## Latest list — 2026-12-17 04:19 UTC

New charts added between 2026-12-17 03:20 UTC and 2026-12-17 04:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-17T04-19-31-511021Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-17 03:55:10 | [marimo](https://artifacthub.io/packages/helm/quench-marimo/marimo) | quench-marimo | 1.0.2026121700 | marimo: a reactive Python notebook stored as plain .py files, run as an editing… |
| 2026-12-17 04:09:08 | [aster](https://artifacthub.io/packages/helm/aster/aster) | aster | 0.1.0-alpha.1 | Git-backed SQL notebooks: API server, browser UI, terminal client and the metad… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
