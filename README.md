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

## Latest list — 2026-12-03 00:22 UTC

New charts added between 2026-12-02 23:22 UTC and 2026-12-03 00:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T00-22-11-142332Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-02 23:28:16 | [apprise](https://artifacthub.io/packages/helm/t-v-charts-apprise/apprise) | t-v-charts-apprise | 0.3.1 | Apprise API - a notification gateway for 100+ services behind one HTTP API |
| 2026-12-02 23:28:16 | [common](https://artifacthub.io/packages/helm/t-v-charts-common/common) | t-v-charts-common | 0.3.0 | A Helm library chart of shared templates for app and media-server charts |
| 2026-12-02 23:34:45 | [kure](https://artifacthub.io/packages/helm/kure-monitor/kure) | kure-monitor | 2.6.3 | Kubernetes AI observability platform with proactive AI Advice, security scannin… |
| 2026-12-02 23:56:28 | [rearm](https://artifacthub.io/packages/helm/rearm/rearm) | rearm | 1.5.1 | ReARM Helm chart for Kubernetes |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
