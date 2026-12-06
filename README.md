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

## Latest list — 2026-12-06 23:19 UTC

New charts added between 2026-12-06 22:19 UTC and 2026-12-06 23:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-06T23-19-49-586002Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-06 23:01:28 | [k8s-image-availability-exporter](https://artifacthub.io/packages/helm/bilkoua/k8s-image-availability-exporter) | bilkoua | 0.20.0 | Application for monitoring the cluster workloads image presence in a container… |
| 2026-12-06 23:01:33 | [boring-registry](https://artifacthub.io/packages/helm/boring-registry/boring-registry) | boring-registry | 0.12.0 | Boring Registry Helm chart |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
