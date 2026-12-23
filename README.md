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

## Latest list — 2026-12-23 06:20 UTC

New charts added between 2026-12-23 05:20 UTC and 2026-12-23 06:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-23T06-20-25-782123Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-23 05:52:52 | [oncall-stack](https://artifacthub.io/packages/helm/quench-oncall-stack/oncall-stack) | quench-oncall-stack | 1.0.2026122300 | Alerts that page the person on call: Prometheus and Alertmanager find the probl… |
| 2026-12-23 05:53:07 | [workspace-stack](https://artifacthub.io/packages/helm/quench-workspace-stack/workspace-stack) | quench-workspace-stack | 1.0.2026122300 | Files and tasks for a team, with one sign-in: ownCloud Infinite Scale (oCIS) ke… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
