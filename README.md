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

## Latest list — 2026-12-28 19:19 UTC

New charts added between 2026-12-28 18:21 UTC and 2026-12-28 19:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-28T19-19-27-709451Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-28 18:27:30 | [task-stack](https://artifacthub.io/packages/helm/quench-task-stack/task-stack) | quench-task-stack | 1.0.2026122800 | Tasks for a team with single sign-on, connected after one install: Vikunja for… |
| 2026-12-28 18:27:34 | [wiki-stack](https://artifacthub.io/packages/helm/quench-wiki-stack/wiki-stack) | quench-wiki-stack | 1.0.2026122800 | A wiki with single sign-on, connected after one install: your team writes in Bo… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
