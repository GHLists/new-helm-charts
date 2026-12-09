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

## Latest list — 2026-12-09 15:18 UTC

New charts added between 2026-12-09 14:19 UTC and 2026-12-09 15:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-09T15-18-50-249397Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-09 14:34:50 | [suppline](https://artifacthub.io/packages/helm/suppline/suppline) | suppline | 0.6.1 | Self-hosted gate for the third-party images your clusters run — mirror, rescan… |
| 2026-12-09 14:37:12 | [jupyter-imagepuller](https://artifacthub.io/packages/helm/jupyter-jsc/jupyter-imagepuller) | jupyter-jsc | 1.0.0 | A Helm chart for Kubernetes |
| 2026-12-09 14:39:40 | [langbot](https://artifacthub.io/packages/helm/cacotopia/langbot) | cacotopia | 0.1.0 | LangBot AI chatbot and agent platform on Kubernetes |
| 2026-12-09 14:44:44 | [kamaji-crds](https://artifacthub.io/packages/helm/clastix/kamaji-crds) | clastix | 0.0.0+latest | Kamaji is the Hosted Control Plane Manager for Kubernetes. |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
