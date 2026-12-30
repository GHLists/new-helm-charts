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

## Latest list — 2026-12-30 17:22 UTC

New charts added between 2026-12-30 16:19 UTC and 2026-12-30 17:22 UTC.

[Full CSV](data/new-helm-charts-2026-12-30T17-22-53-036556Z.csv)

| Created (UTC) | Chart | Repository | Version | Description |
| :------------ | :---- | :--------- | :------ | :---------- |
| 2026-12-30 16:51:00 | [diun](https://artifacthub.io/packages/helm/quench-diun/diun) | quench-diun | 1.0.2026123001 | Diun: watches the images your cluster runs and sends a message when a registry… |
| 2026-12-30 16:51:41 | [zigbee2mqtt](https://artifacthub.io/packages/helm/quench-zigbee2mqtt/zigbee2mqtt) | quench-zigbee2mqtt | 1.0.2026123001 | Zigbee2MQTT: connects Zigbee lamps, sensors and switches to MQTT without the ma… |

## Data source

Data comes from the [ArtifactHub API](https://artifacthub.io/docs/api/).
ArtifactHub is a CNCF project; chart metadata is provided by the chart
repositories and their authors. This project is not affiliated with or
endorsed by the CNCF or ArtifactHub.
