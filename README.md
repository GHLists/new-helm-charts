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

## Latest list — 2026-12-24 14:22 UTC

New charts added between 2026-12-24 13:22 UTC and 2026-12-24 14:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-24T14-22-12-327344Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-24 14:01:03 | [fider](https://artifacthub.io/packages/helm/quench-fider/fider) | quench-fider | 1.0.2026122400 | Feedback and feature-voting portal: visitors post ideas, vote and comment, and… |
| 2026-12-24 14:01:09 | [kavita](https://artifacthub.io/packages/helm/quench-kavita/kavita) | quench-kavita | 1.0.2026122400 | Kavita: a reading server for comics, manga and ebooks with a web reader, progre… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
