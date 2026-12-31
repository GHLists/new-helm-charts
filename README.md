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

## Latest list — 2026-12-31 11:21 UTC

New charts added between 2026-12-31 10:19 UTC and 2026-12-31 11:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-31T11-21-20-606865Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-31 10:34:58 | [vfunction-server](https://artifacthub.io/packages/helm/vfunction-server/vfunction-server) | vfunction-server | 5.1.2201 | vFunction Server for Kubernetes - declarative install/upgrade (Helm CLI, Argo C… |
| 2026-12-31 10:35:11 | [vfunction-server-operator](https://artifacthub.io/packages/helm/vfunction-server-operator/vfunction-server-operator) | vfunction-server-operat… | 5.2.2273 | The vFunction Server Operator - installs and manages a vFunction server in its… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
