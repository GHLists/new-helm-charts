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

## Latest list — 2026-12-20 22:21 UTC

New charts added between 2026-12-20 21:19 UTC and 2026-12-20 22:21 UTC.

[Full CSV](data/new-helm-charts-2026-12-20T22-21-18-552938Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-20 22:07:52 | [aramid-bridge-web](https://artifacthub.io/packages/helm/biatec-repo/aramid-bridge-web) | biatec-repo | 1.0.0 | Web application of the Aramid bridge (static site served by nginx), with its ru… |
| 2026-12-20 22:07:52 | [aramid-explorer](https://artifacthub.io/packages/helm/biatec-repo/aramid-explorer) | biatec-repo | 1.0.0 | Explorer of the Aramid bridge (API with the web interface, chain monitoring dae… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
