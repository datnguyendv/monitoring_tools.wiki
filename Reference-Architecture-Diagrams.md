
![ChatGPT Image 01_05_05 29 thg 5, 2025](https://github.com/user-attachments/assets/244828aa-7cfa-4d9e-8b16-d66935cb2074)
> This section provides visual diagrams for common deployment scenarios of the monitoring stack. These architectures are based on real-world best practices and are intended to help you design and scale your own observability platform.
# 📌 1. Single Cluster (Basic)
Use case: Small to medium workloads, self-managed Kubernetes cluster or bare-metal VM setup.

## Components:
* `Prometheus` for scraping and short-term storage
* `Alertmanager` for alert notifications
* `Grafana` for visualization
* `Exporters` (node_exporter, app-specific)
* Optional: Local `vmagent`

## Diagram:
![diagram description](./wiki-assets/single_cluster.png)