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

## Latest list — 2026-12-27 09:18 UTC

New charts added between 2026-12-27 08:21 UTC and 2026-12-27 09:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-27T09-18-52-208751Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-27 08:51:24 | [slo-stack](https://artifacthub.io/packages/helm/quench-slo-stack/slo-stack) | quench-slo-stack | 1.0.2026122700 | Say how often a service must work, for example 99.9% over 30 days, and get told… |
| 2026-12-27 09:06:45 | [kin-cd](https://artifacthub.io/packages/helm/kin-cd/kin-cd) | kin-cd | 0.1.2 | Sync kintone app records to Kubernetes custom resources. |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
