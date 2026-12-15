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

## Latest list — 2026-12-15 12:20 UTC

New charts added between 2026-12-15 11:19 UTC and 2026-12-15 12:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-15T12-20-49-762975Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-15 11:35:29 | [akp-prereqs](https://artifacthub.io/packages/helm/appscode/akp-prereqs) | appscode | 2026.11.15 | What the ace chart does not make for AKP v2 (ProductLine AKP, v2_only) on a clu… |
| 2026-12-15 11:35:29 | [casdoor](https://artifacthub.io/packages/helm/appscode/casdoor) | appscode | 2026.11.15 | Casdoor, the identity provider behind AKP, the Trust Console and the patch cons… |
| 2026-12-15 11:35:29 | [kubepatch](https://artifacthub.io/packages/helm/appscode/kubepatch) | appscode | 2026.11.15 | Kubepatch, the patch console and AKP v2 (identity mode v2_only) with Casdoor, b… |
| 2026-12-15 11:35:29 | [learn-ui](https://artifacthub.io/packages/helm/appscode/learn-ui) | appscode | 2026.11.15 | A Helm chart for Kubernetes |
| 2026-12-15 11:35:29 | [patch-console-api](https://artifacthub.io/packages/helm/appscode/patch-console-api) | appscode | 2026.11.15 | Patch console hub: the API and the event ingest of the patch console |
| 2026-12-15 11:35:29 | [patch-console-ui](https://artifacthub.io/packages/helm/appscode/patch-console-ui) | appscode | 2026.11.15 | Patch console UI |
| 2026-12-15 11:35:29 | [selfhost-api](https://artifacthub.io/packages/helm/appscode/selfhost-api) | appscode | 2026.11.15 | ACE selfhost installer API server |
| 2026-12-15 11:35:29 | [trust-console-api](https://artifacthub.io/packages/helm/appscode/trust-console-api) | appscode | 2026.11.15 | Trust Console hub: the API of the Trust Console |
| 2026-12-15 11:35:29 | [trust-console-ui](https://artifacthub.io/packages/helm/appscode/trust-console-ui) | appscode | 2026.11.15 | Trust Console UI |
| 2026-12-15 11:35:29 | [trustconsole](https://artifacthub.io/packages/helm/appscode/trustconsole) | appscode | 2026.11.15 | Trust Console next to AKP v2 (identity mode v2_only), with iam on one Casdoor,… |
| 2026-12-15 12:15:49 | [goldilocks](https://artifacthub.io/packages/helm/quench-goldilocks/goldilocks) | quench-goldilocks | 1.0.2026121500 | Goldilocks: creates recommendation-only VerticalPodAutoscalers per namespace an… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
