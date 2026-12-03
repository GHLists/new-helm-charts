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

## Latest list — 2026-12-03 23:18 UTC

New charts added between 2026-12-03 22:22 UTC and 2026-12-03 23:18 UTC.

[Full CSV](data/new-helm-charts-2026-12-03T23-18-56-594309Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-03 22:33:27 | [suricata](https://artifacthub.io/packages/helm/quench-suricata/suricata) | quench-suricata | 0.0.2 | Suricata: network intrusion detection on every node, matching traffic against t… |
| 2026-12-03 22:34:48 | [playerr](https://artifacthub.io/packages/helm/t-v-charts-playerr/playerr) | t-v-charts-playerr | 0.1.0 | Self-hosted game library manager and PVR inspired by Radarr and Sonarr |
| 2026-12-03 23:05:20 | [prowlarr](https://artifacthub.io/packages/helm/t-v-charts-prowlarr/prowlarr) | t-v-charts-prowlarr | 0.1.0 | Indexer manager/proxy for the *arr ecosystem |
| 2026-12-03 23:05:21 | [profilarr](https://artifacthub.io/packages/helm/t-v-charts-profilarr/profilarr) | t-v-charts-profilarr | 0.1.0 | Configuration management platform for Radarr/Sonarr - quality profiles and cust… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
