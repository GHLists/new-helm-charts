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

## Latest list — 2026-12-29 01:19 UTC

New charts added between 2026-12-29 00:20 UTC and 2026-12-29 01:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-29T01-19-58-502044Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-29 00:23:32 | [budget-stack](https://artifacthub.io/packages/helm/quench-budget-stack/budget-stack) | quench-budget-stack | 1.0.2026122901 | A shared household budget with single sign-on, connected after one install: Act… |
| 2026-12-29 01:12:41 | [share-stack](https://artifacthub.io/packages/helm/quench-share-stack/share-stack) | quench-share-stack | 1.0.2026122900 | File sharing with single sign-on, connected after one install: Zipline for file… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
