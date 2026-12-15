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

## Latest list — 2026-12-15 09:19 UTC

New charts added between 2026-12-15 08:22 UTC and 2026-12-15 09:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-15T09-19-34-065005Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-15 08:25:22 | [nats-oidc-callout](https://artifacthub.io/packages/helm/nats-oidc-callout/nats-oidc-callout) | nats-oidc-callout | 0.6.1 | NATS authorization callout service for OIDC access tokens |
| 2026-12-15 08:51:44 | [git-http](https://artifacthub.io/packages/helm/svtech/git-http) | svtech | 0.2.0 | Lightweight Git Smart HTTP backend for Grafana Git Sync |
| 2026-12-15 09:01:45 | [kamaji-crds](https://artifacthub.io/packages/helm/clastix/kamaji-crds) | clastix | 0.0.0+latest | Kamaji is the Hosted Control Plane Manager for Kubernetes. |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
