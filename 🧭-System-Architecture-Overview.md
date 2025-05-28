This page outlines the architecture of our monitoring platform, which is built using modular, scalable, and cloud-native components. The system is designed to collect, store, visualize, and alert on telemetry data from distributed services across single or multiple clusters.
# 🔧 Core Components

Component | Role
-- | --
Prometheus | Time-series data collector; pulls metrics from targets and sends them to long-term storage (via remote_write).
Grafana | Dashboard and visualization layer for metrics and alert inspection.
Alertmanager | Handles alert notifications based on rules in Prometheus.
VictoriaMetrics / Thanos | Long-term storage backend; supports high performance and scalability.
vmagent / node_exporter / custom exporters | Metric collectors and forwarders from services and nodes.
Consul | Service discovery for dynamic target registration.

