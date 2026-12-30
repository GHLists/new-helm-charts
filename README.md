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

## Latest list — 2026-12-30 20:22 UTC

New charts added between 2026-12-30 19:19 UTC and 2026-12-30 20:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-30T20-22-57-88066Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-30 19:24:52 | [sd-core](https://artifacthub.io/packages/helm/sd-core/sd-core) | sd-core | 6.0.0 | Aether SD-Core, an open source, cloud native 5G core for private 5G networks |
| 2026-12-30 19:38:35 | [openpanel](https://artifacthub.io/packages/helm/korioinc/openpanel) | korioinc | 0.1.2 | OpenPanel with operator-managed Apache Kafka, ClickHouse and Keeper |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
