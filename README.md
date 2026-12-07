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

## Latest list — 2026-12-07 18:19 UTC

New charts added between 2026-12-07 17:19 UTC and 2026-12-07 18:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-07T18-19-29-627231Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-07 17:23:58 | [workload-generic](https://artifacthub.io/packages/helm/paxtecnologia/workload-generic) | paxtecnologia | 0.2.0 | Generic workload (Deployment or CronJob) with one pod definition; replaces ms-g… |
| 2026-12-07 17:35:22 | [unifi-operator](https://artifacthub.io/packages/helm/unifi-operator/unifi-operator) | unifi-operator | 0.1.0 | Manage UniFi Network configuration as Kubernetes custom resources |
| 2026-12-07 18:04:08 | [koillection](https://artifacthub.io/packages/helm/quench-koillection/koillection) | quench-koillection | 1.0.0 | Koillection: a collection manager for books, records, figures or anything else… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
