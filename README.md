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

## Latest list — 2026-12-27 06:22 UTC

New charts added between 2026-12-27 05:22 UTC and 2026-12-27 06:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-27T06-22-47-933553Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-27 05:43:26 | [contabo-cloud-controller-manager](https://artifacthub.io/packages/helm/contabo-cloud-controller-manager/contabo-cloud-controller-manager) | contabo-cloud-controlle… | 0.2.0 | Kubernetes cloud controller manager for Contabo. It sets the provider ID, the a… |
| 2026-12-27 05:43:26 | [contabo-cluster-autoscaler](https://artifacthub.io/packages/helm/contabo-cluster-autoscaler/contabo-cluster-autoscaler) | contabo-cluster-autosca… | 0.2.0 | Kubernetes Cluster Autoscaler for Talos clusters on Contabo. It reuses free ser… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
