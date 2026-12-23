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

## Latest list — 2026-12-23 04:22 UTC

New charts added between 2026-12-23 03:20 UTC and 2026-12-23 04:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-23T04-22-43-775617Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-23 04:11:06 | [matrix-stack](https://artifacthub.io/packages/helm/quench-matrix-stack/matrix-stack) | quench-matrix-stack | 1.0.2026122300 | Team chat on Matrix: the Synapse homeserver, the Element web app and PostgreSQL… |
| 2026-12-23 04:11:14 | [package-registry-stack](https://artifacthub.io/packages/helm/quench-package-registry-stack/package-registry-stack) | quench-package-registry… | 1.0.2026122300 | Private package registries for builds: Verdaccio for npm, Athens for Go modules… |
| 2026-12-23 04:11:29 | [victoria-stack](https://artifacthub.io/packages/helm/quench-victoria-stack/victoria-stack) | quench-victoria-stack | 1.0.2026122300 | Metrics and logs on VictoriaMetrics: VictoriaMetrics scrapes the cluster, Vecto… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
