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

## Latest list — 2026-12-08 19:22 UTC

New charts added between 2026-12-08 18:21 UTC and 2026-12-08 19:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-08T19-22-47-623549Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-08 18:33:22 | [lubelogger](https://artifacthub.io/packages/helm/quench-lubelogger/lubelogger) | quench-lubelogger | 1.0.0 | LubeLogger: vehicle maintenance, fuel, tax and reminder records for a household… |
| 2026-12-08 19:04:54 | [smtp4dev](https://artifacthub.io/packages/helm/quench-smtp4dev/smtp4dev) | quench-smtp4dev | 1.0.0 | smtp4dev: a fake SMTP server for development and testing that captures every me… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
