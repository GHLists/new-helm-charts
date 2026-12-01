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

## Latest list — 2026-12-01 20:23 UTC

New charts added between 2026-12-01 19:22 UTC and 2026-12-01 20:23 UTC.

[Full CSV](data/new-helm-charts-2026-12-01T20-23-08-125625Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-01 19:31:03 | [github-activity-exporter](https://artifacthub.io/packages/helm/github-activity-exporter/github-activity-exporter) | github-activity-exporter | 0.10.0 | Collects GitHub pull request and issue activity and pushes it via OTLP. |
| 2026-12-01 19:32:56 | [bark](https://artifacthub.io/packages/helm/korioinc/bark) | korioinc | 0.1.0 | Simple self-hosted Bark push notification server (Finb/bark-server) for Kuberne… |
| 2026-12-01 19:32:58 | [posthog](https://artifacthub.io/packages/helm/korioinc/posthog) | korioinc | 1.0.0 | PostHog with operator-managed Apache Kafka, ClickHouse and Keeper |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
