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

## Latest list — 2026-12-31 00:19 UTC

New charts added between 2026-12-30 23:21 UTC and 2026-12-31 00:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-31T00-19-48-045223Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-30 23:23:11 | [azureblob](https://artifacthub.io/packages/helm/speedscale-byoc/azureblob) | speedscale-byoc | 1.2.1 | Speedscale BYOC → OTel Collector → Azure Blob Storage. The collector's azureblo… |
| 2026-12-30 23:23:11 | [elasticsearch](https://artifacthub.io/packages/helm/speedscale-byoc/elasticsearch) | speedscale-byoc | 1.0.2 | Speedscale BYOC reference architecture — OTel Collector → Elasticsearch → Kiban… |
| 2026-12-30 23:23:11 | [fluentbit-s3](https://artifacthub.io/packages/helm/speedscale-byoc/fluentbit-s3) | speedscale-byoc | 2.3.1 | Speedscale BYOC reference architecture — OTel Collector → Amazon S3. The chart… |
| 2026-12-30 23:23:12 | [grafana](https://artifacthub.io/packages/helm/speedscale-byoc/grafana) | speedscale-byoc | 2.0.1 | Speedscale BYOC reference architecture — OTel Collector → Loki → Grafana. Singl… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
