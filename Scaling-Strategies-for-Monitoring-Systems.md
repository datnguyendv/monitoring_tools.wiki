> This guide outlines scalable architecture patterns and tactics for monitoring infrastructure that must support growing workloads, increasing metric volume, and high availability across multiple environments. It covers Prometheus, Thanos, and VictoriaMetrics use cases.
# Scaling Challenges in Monitoring
Common bottlenecks and problems that arise as systems scale:
* High ingestion rates (100K+ samples/sec)
* Too many time series (high cardinality)
* Long retention requirements
* Multiple teams or tenants
* Metrics stored across clusters or regions
* Query latency under load

# Scaling Strategies by Component
## 1. Prometheus