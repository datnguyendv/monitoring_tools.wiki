This tutorial demonstrates how to monitor a single Kubernetes cluster using Prometheus (via kube-prometheus-stack) with custom exporters for both node metrics and MongoDB metrics.
For this example, we’ll simulate the setup in Minikube, and assume the cluster name is singapore.

> For reference architecture, see this [diagram](https://github.com/datnguyendv/monitoring_tools/wiki/Reference-Architecture-Diagrams#-1-single-cluster-basic).

Step 1: Prepare Namespaces
We will create two namespaces:
```bash
kubectl create namespace monitoring
kubectl create namespace mongodb
```
