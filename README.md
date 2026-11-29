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

## Latest list — 2026-11-29 08:20 UTC

New charts added between 2026-11-29 07:18 UTC and 2026-11-29 08:20 UTC.

[Full CSV](data/new-helm-charts-2026-11-29T08-20-40-288936Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-11-29 07:34:22 | [krakend](https://artifacthub.io/packages/helm/upstreamyard/krakend) | upstreamyard | 0.1.0 | KrakenD Helm chart for Kubernetes. KrakenD 3 Community Edition API gateway on t… |
| 2026-11-29 07:36:51 | [otari](https://artifacthub.io/packages/helm/upstreamyard/otari) | upstreamyard | 0.1.0 | Otari Helm chart for Kubernetes. Mozilla.ai's open-source, self-hosted AI gatew… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
