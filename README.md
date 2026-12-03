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

## Latest list — 2026-12-03 21:22 UTC

New charts added between 2026-12-03 20:19 UTC and 2026-12-03 21:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T21-22-23-488784Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 20:34:07 | [matrix-alerts](https://artifacthub.io/packages/helm/t-v-charts-matrix-alerts/matrix-alerts) | t-v-charts-matrix-alerts | 0.1.0 | Alertmanager webhook receiver that posts alerts into Matrix rooms |
| 2026-12-03 20:34:08 | [maintainerr](https://artifacthub.io/packages/helm/t-v-charts-maintainerr/maintainerr) | t-v-charts-maintainerr | 0.1.0 | Rule-based media library cleanup for Sonarr, Radarr and Seerr |
| 2026-12-03 20:34:08 | [mas](https://artifacthub.io/packages/helm/t-v-charts-matrix-authentication-service/mas) | t-v-charts-matrix-authe… | 0.1.0 | Matrix Authentication Service - the OIDC-native authentication front end for Sy… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
