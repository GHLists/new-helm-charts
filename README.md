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

## Latest list — 2026-12-29 10:20 UTC

New charts added between 2026-12-29 09:20 UTC and 2026-12-29 10:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-29T10-20-53-226235Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-29 09:36:54 | [garage-stack](https://artifacthub.io/packages/helm/quench-garage-stack/garage-stack) | quench-garage-stack | 1.0.2026122900 | The service book of your vehicles with single sign-on, connected after one inst… |
| 2026-12-29 09:36:59 | [linkace](https://artifacthub.io/packages/helm/quench-linkace/linkace) | quench-linkace | 1.0.2026122900 | LinkAce: a self-hosted bookmark archive with tags, lists, notes, link checks an… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
