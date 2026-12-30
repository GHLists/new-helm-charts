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

## Latest list — 2026-12-30 15:23 UTC

New charts added between 2026-12-30 14:19 UTC and 2026-12-30 15:23 UTC.

[Full CSV](data/new-helm-charts-2026-12-30T15-23-30-147796Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-30 14:35:15 | [jmeter](https://artifacthub.io/packages/helm/jmeter-chart/jmeter) | jmeter-chart | 1.0.0 | Distributed Apache JMeter load tests on Kubernetes, with scalable servers and a… |
| 2026-12-30 15:10:57 | [inventree](https://artifacthub.io/packages/helm/quench-inventree/inventree) | quench-inventree | 1.0.2026123000 | InvenTree: parts and stock management with PDF reports and barcodes, a backgrou… |
| 2026-12-30 15:11:25 | [weblate](https://artifacthub.io/packages/helm/quench-weblate/weblate) | quench-weblate | 1.0.2026123000 | Weblate: web-based translation tied to Git, with Celery and the bundled Postgre… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
