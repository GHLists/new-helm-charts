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

## Latest list — 2026-12-21 02:03 UTC

New charts added between 2026-12-21 00:20 UTC and 2026-12-21 02:03 UTC.

[Full CSV](data/new-helm-charts-2026-12-21T02-03-18-914867Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-21 00:24:03 | [tumo-issues-api](https://artifacthub.io/packages/helm/tumogroup/tumo-issues-api) | tumogroup | 0.1.0 | A Helm chart for Kubernetes |
| 2026-12-21 00:24:03 | [tumo-issues-app](https://artifacthub.io/packages/helm/tumogroup/tumo-issues-app) | tumogroup | 0.1.0 | A Helm chart for Kubernetes |
| 2026-12-21 00:40:38 | [eso-configs](https://artifacthub.io/packages/helm/external-secrets-configs/eso-configs) | external-secrets-configs | 0.2.2 | A simple chart to handle External Secrets Operator configurations via Helm. |
| 2026-12-21 00:40:39 | [external-services](https://artifacthub.io/packages/helm/external-services/external-services) | external-services | 0.4.1 | Operator and CRD for ExternalService resources - expose servers that live outsi… |
| 2026-12-21 00:41:13 | [kanbn](https://artifacthub.io/packages/helm/kanbn/kanbn) | kanbn | 0.1.1 | A Helm chart for Kubernetes |
| 2026-12-21 00:41:48 | [cloudflare-tunnel](https://artifacthub.io/packages/helm/nadd3r-cloudflared-tunnel/cloudflare-tunnel) | nadd3r-cloudflared-tunn… | 0.2.0 | Provides a secure way to connect your resources to Cloudflare. |
| 2026-12-21 01:15:15 | [sillytavern](https://artifacthub.io/packages/helm/sillytavern/sillytavern) | sillytavern | 0.3.0 | A local interface for text generation LLMs. |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
