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

## Latest list — 2026-11-30 09:18 UTC

New charts added between 2026-11-30 08:30 UTC and 2026-11-30 09:18 UTC.

[Full CSV](data/new-helm-charts-2026-11-30T09-18-58-67863Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-11-30 08:39:53 | [pnex](https://artifacthub.io/packages/helm/pnex/pnex) | pnex | 0.3.2 | PNeX on Kubernetes — API, job worker, Rauthy (OIDC), OpenObserve, Valkey, RustF… |
| 2026-11-30 08:39:53 | [pnex-runner](https://artifacthub.io/packages/helm/pnex/pnex-runner) | pnex | 0.1.1 | PNeX runner on Kubernetes — takes agent runs, image builds and scans from a PNe… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
