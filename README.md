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

## Latest list — 2026-12-02 21:21 UTC

New charts added between 2026-12-02 20:22 UTC and 2026-12-02 21:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-02T21-21-52-562857Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-02 20:30:59 | [cozy-installer](https://artifacthub.io/packages/helm/cozystack/cozy-installer) | cozystack | 1.6.6-rc.1 |  |
| 2026-12-02 21:16:19 | [srs-milter](https://artifacthub.io/packages/helm/srs-milter/srs-milter) | srs-milter | 0.1.0 | Postfix milter for the Sender Rewriting Scheme with a bounded number of bounces… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
