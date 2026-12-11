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

## Latest list — 2026-12-11 15:19 UTC

New charts added between 2026-12-11 14:18 UTC and 2026-12-11 15:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-11T15-19-50-459461Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-11 14:23:19 | [sealed-secrets](https://artifacthub.io/packages/helm/komailo-helm-charts/sealed-secrets) | komailo-helm-charts | 0.1.0 | A Helm chart with Bitnami Sealed Secrets as a subchart |
| 2026-12-11 14:59:02 | [freeimagetovideo-mcp-gateway](https://artifacthub.io/packages/helm/freeimagetovideo/freeimagetovideo-mcp-gateway) | freeimagetovideo | 0.1.0 | Free image to video AI with no daily cap: start with no sign-up, keep going on… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
