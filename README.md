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

## Latest list — 2026-12-15 02:20 UTC

New charts added between 2026-12-15 01:20 UTC and 2026-12-15 02:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-15T02-20-12-831507Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-15 01:21:49 | [k8up](https://artifacthub.io/packages/helm/quench-k8up/k8up) | quench-k8up | 1.0.2026121500 | K8up, the Kubernetes backup operator: Schedule, Backup, Restore, Check and Prun… |
| 2026-12-15 02:10:44 | [capsule](https://artifacthub.io/packages/helm/quench-capsule/capsule) | quench-capsule | 1.0.2026121500 | Capsule, the Kubernetes multi-tenancy operator: a Tenant groups namespaces unde… |
| 2026-12-15 02:11:10 | [node-problem-detector](https://artifacthub.io/packages/helm/quench-node-problem-detector/node-problem-detector) | quench-node-problem-det… | 1.0.2026121500 | Kubernetes node-problem-detector as a DaemonSet: watches each node's kernel log… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
