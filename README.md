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

## Latest list — 2026-12-24 20:20 UTC

New charts added between 2026-12-24 19:21 UTC and 2026-12-24 20:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-24T20-20-53-764625Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-24 19:48:46 | [portal-validator-helm](https://artifacthub.io/packages/helm/portal-validator/portal-validator-helm) | portal-validator | 1.13.15 | Validate authorized portals in Chromium and review TLS, redirects, authenticati… |
| 2026-12-24 19:53:05 | [node-health-stack](https://artifacthub.io/packages/helm/quench-node-health-stack/node-health-stack) | quench-node-health-stack | 1.0.2026122400 | Know when a node is in trouble: alerts for a node that is not ready, a full dis… |
| 2026-12-24 19:54:48 | [workload-stack](https://artifacthub.io/packages/helm/quench-workload-stack/workload-stack) | quench-workload-stack | 1.0.2026122400 | Know when an app keeps crashing: alerts for Pods that crash, run out of memory,… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
