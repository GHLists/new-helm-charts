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

## Latest list — 2026-12-27 15:18 UTC

New charts added between 2026-12-27 14:22 UTC and 2026-12-27 15:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-27T15-18-59-94644Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-27 14:31:41 | [prometheus-google-health-exporter](https://artifacthub.io/packages/helm/prometheus-community/prometheus-google-health-exporter) | prometheus-community | 0.1.0 | Prometheus exporter for health data from the Google Health API, e.g. synced fro… |
| 2026-12-27 14:45:49 | [api-health-stack](https://artifacthub.io/packages/helm/quench-api-health-stack/api-health-stack) | quench-api-health-stack | 1.0.2026122700 | Know when the Kubernetes API is in trouble: alerts for a broken webhook that bl… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
