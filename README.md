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

## Latest list — 2026-12-29 09:20 UTC

New charts added between 2026-12-29 08:22 UTC and 2026-12-29 09:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-29T09-20-38-49012Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-29 08:46:01 | [library-stack](https://artifacthub.io/packages/helm/quench-library-stack/library-stack) | quench-library-stack | 1.0.2026122900 | Your books, comics and manga in the browser with single sign-on, connected afte… |
| 2026-12-29 08:59:49 | [aegis-os](https://artifacthub.io/packages/helm/aegis-os/aegis-os) | aegis-os | 5.0.0 | Autonomous Cyber-Immune & Self-Healing MAPE-K Platform — Embedded Coraza WAF v3… |
| 2026-12-29 09:01:55 | [khoist](https://artifacthub.io/packages/helm/khoist/khoist) | khoist | 9.0.7 | Controller, registry, and example for portable composable data products |
| 2026-12-29 09:04:49 | [ksail-operator](https://artifacthub.io/packages/helm/ksail-operator/ksail-operator) | ksail-operator | 7.176.1 | Create and manage Kubernetes clusters from inside Kubernetes. Declare Vanilla,… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
