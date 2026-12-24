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

## Latest list — 2026-12-24 11:21 UTC

New charts added between 2026-12-24 10:19 UTC and 2026-12-24 11:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-24T11-21-50-726829Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-24 10:37:18 | [probectl](https://artifacthub.io/packages/helm/probectl/probectl) | probectl | 0.7.10 | Self-hosted, multi-tenant, OpenTelemetry-native network observability control p… |
| 2026-12-24 10:37:18 | [probectl-agent](https://artifacthub.io/packages/helm/probectl-agent/probectl-agent) | probectl-agent | 0.7.2 | probectl eBPF host agent DaemonSet (U-016): observe-only L3/L4 flow capture wit… |
| 2026-12-24 10:39:53 | [nri-blockio](https://artifacthub.io/packages/helm/nri-plugins/nri-blockio) | nri-plugins | 0.16.0 | The blockio NRI plugin configures Linux block I/O classes for containers. |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
