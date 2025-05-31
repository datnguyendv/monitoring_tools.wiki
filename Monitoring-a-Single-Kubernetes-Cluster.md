This tutorial demonstrates how to monitor a **single Kubernetes cluster** using **Prometheus** (via `kube-prometheus-stack`) with custom exporters for both **node metrics** and **MongoDB metrics**.
For this example, we’ll simulate the setup in Minikube, and assume the cluster name is **singapore**. It will be the name of helm.

> For reference architecture, see this [diagram](https://github.com/datnguyendv/monitoring_tools/wiki/Reference-Architecture-Diagrams#-1-single-cluster-basic).

### Step 1: Prepare Namespaces

We will create two namespaces:

```bash
kubectl create namespace monitoring
kubectl create namespace mongodb
```

### Step 2: Install Prometheus with Helm

We’ll use the official kube-prometheus-stack Helm chart to deploy Prometheus and related components into the monitoring namespace.

``` bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install singapore prometheus-community/kube-prometheus-stack -f scrape-prometheus/helm/kps.yaml -n monitoring
```

After installation, Prometheus will automatically collect node-level metrics and Kubernetes control plane metrics.

### Step 3: Access Prometheus and Verify Setup

Port-forward Prometheus UI to your localhost:

``` bash
kubectl port-forward -n monitoring svc/singapore-kube-prometheus-prometheus 9090
```
Then open http://localhost:9090/ in your browser.

To verify that node metrics are being collected, try running this query:
``` bash
node_cpu_seconds_total
```

You should see time series data from all nodes in your Minikube cluster.
