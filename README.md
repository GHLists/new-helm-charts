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

## Latest list — 2026-12-23 03:20 UTC

New charts added between 2026-12-23 02:20 UTC and 2026-12-23 03:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-23T03-20-44-945257Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-23 02:30:21 | [limits-stack](https://artifacthub.io/packages/helm/quench-limits-stack/limits-stack) | quench-limits-stack | 1.0.2026122300 | Finds the containers that their own resource limits hurt, and fixes them where… |
| 2026-12-23 03:18:47 | [nats-stack](https://artifacthub.io/packages/helm/quench-nats-stack/nats-stack) | quench-nats-stack | 1.0.2026122300 | NATS with JetStream, a controller that manages streams and consumers as Kuberne… |
| 2026-12-23 03:18:47 | [node-maintenance-stack](https://artifacthub.io/packages/helm/quench-node-maintenance-stack/node-maintenance-stack) | quench-node-maintenance… | 1.0.2026122300 | Looks after cluster nodes: node-problem-detector reports kernel and runtime pro… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
