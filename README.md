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

## Latest list — 2026-12-05 20:20 UTC

New charts added between 2026-12-05 19:21 UTC and 2026-12-05 20:20 UTC.

[Full CSV](data/new-helm-charts-2026-12-05T20-20-14-37583Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-05 20:06:55 | [tech-radar](https://artifacthub.io/packages/helm/tech-radar/tech-radar) | tech-radar | 0.1.11 | Tech Radar (self-hosted) — the web app with its own PostgreSQL, no Supabase or… |
| 2026-12-05 20:08:19 | [fleet-management-operator](https://artifacthub.io/packages/helm/fleet-management-operator/fleet-management-operator) | fleet-management-operat… | 0.0.0-main.t1788049… | A Kubernetes operator for managing Grafana Cloud Fleet Management Pipelines |
| 2026-12-05 20:08:32 | [genai-otel-bridge](https://artifacthub.io/packages/helm/genai-otel-bridge/genai-otel-bridge) | genai-otel-bridge | 0.0.0-main.t1796298… | AI Platform Observability Integrator — polls AI platform APIs (Portkey/LangSmit… |
| 2026-12-05 20:08:41 | [graph2otel](https://artifacthub.io/packages/helm/graph2otel/graph2otel) | graph2otel | 0.0.0-main.t1795451… | Export Entra ID, Intune, Defender, M365, and Purview telemetry from Microsoft G… |
| 2026-12-05 20:09:58 | [meraki-dashboard-exporter](https://artifacthub.io/packages/helm/meraki-dashboard-exporter/meraki-dashboard-exporter) | meraki-dashboard-export… | 0.0.0-main.t1795558… | Prometheus exporter for Cisco Meraki Dashboard API metrics |
| 2026-12-05 20:10:52 | [opnsense2otel](https://artifacthub.io/packages/helm/opnsense2otel/opnsense2otel) | opnsense2otel | 5.3.0 | Secure single-firewall OpenTelemetry and Prometheus observability for OPNsense |
| 2026-12-05 20:11:41 | [sf2loki](https://artifacthub.io/packages/helm/sf2loki/sf2loki) | sf2loki | 0.0.0-main.t1796497… | Stream Salesforce Event Monitoring data (Pub/Sub, SOQL-polled objects, EventLog… |
| 2026-12-05 20:13:15 | [tailscale2otel](https://artifacthub.io/packages/helm/tailscale2otel/tailscale2otel) | tailscale2otel | 0.3.0-main.f81975c | Tailscale exporter for OpenTelemetry and Prometheus — device fleet, network flo… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
