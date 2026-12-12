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

## Latest list — 2026-12-12 15:18 UTC

New charts added between 2026-12-12 14:21 UTC and 2026-12-12 15:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-12T15-18-52-721406Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-12 14:21:21 | [business-central](https://artifacthub.io/packages/helm/bc-helm-charts/business-central) | bc-helm-charts | 27.0.0 | An unofficial Helm chart for Microsoft Dynamics 365 Business Central on Kuberne… |
| 2026-12-12 14:42:53 | [secureconnect](https://artifacthub.io/packages/helm/secureconnect/secureconnect) | secureconnect | 0.1.0 | Docker-Service secureconnect - connector for pentests and continuous security t… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
