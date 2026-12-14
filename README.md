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

## Latest list — 2026-12-14 10:19 UTC

New charts added between 2026-12-14 09:19 UTC and 2026-12-14 10:19 UTC.

[Full CSV](data/new-helm-charts-2026-12-14T10-19-04-664226Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-14 09:19:42 | [thanos-stack](https://artifacthub.io/packages/helm/quench-thanos-stack/thanos-stack) | quench-thanos-stack | 1.0.2026121400 | Long-term metrics in one install: Prometheus scraping and remote-writing to Tha… |
| 2026-12-14 09:33:23 | [grpc-streams-checker](https://artifacthub.io/packages/helm/grpc-streams-checker/grpc-streams-checker) | grpc-streams-checker | 0.2.1 | Synthetic monitoring for gRPC streams, with Prometheus metrics and ready-made a… |
| 2026-12-14 10:09:58 | [iot-stack](https://artifacthub.io/packages/helm/quench-iot-stack/iot-stack) | quench-iot-stack | 1.0.2026121400 | IoT data in one install: Mosquitto as the MQTT broker, Node-RED for flows that… |
| 2026-12-14 10:11:11 | [kratix](https://artifacthub.io/packages/helm/syntasso/kratix) | syntasso | 0.0.1 | A Helm chart for installing Kratix (https://kratix.io) |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
