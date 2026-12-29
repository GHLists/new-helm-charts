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

## Latest list — 2026-12-29 18:22 UTC

New charts added between 2026-12-29 17:18 UTC and 2026-12-29 18:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-29T18-22-38-312991Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-29 17:34:03 | [locust-k8s-operator](https://artifacthub.io/packages/helm/locust-k8s-operator/locust-k8s-operator) | locust-k8s-operator | 1.0.0 | Run distributed Locust load tests on Kubernetes from a custom resource, with pa… |
| 2026-12-29 17:54:35 | [panopticum](https://artifacthub.io/packages/helm/panopticum/panopticum) | panopticum | 1.1.0 | A tool for developers and QA — web interface for viewing and managing database… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
