# Install Prometheus Stack in Kubernetes

## Technologies used

Prometheus, Kubernetes, Helm, AWS EKS, eksctl, Grafana, Linux

## Project description

- Set up an EKS cluster using eksctl
- Deploy Prometheus, Alertmanager and Grafana in the cluster as part of the Prometheus Operator, using a Helm chart

## 1. Create the EKS cluster

The cluster is created with `eksctl`, which provisions the EKS control plane and a managed node group in AWS (here in `eu-central-1`). When the command finishes, it also updates the local kubeconfig so `kubectl` points at the new cluster.

```bash
eksctl create cluster
```

Once the cluster is up, we check that the worker nodes have joined and are in the `Ready` state.

```bash
kubectl get nodes
```

![EKS worker nodes in Ready state](images/nodes%20created.png)
*The EKS worker nodes have registered with the cluster and are `Ready`.*

## 2. Deploy the microservices application

To have something to monitor, we deploy an online shop made up of several microservices (frontend, cart, checkout, payment, shipping and others) plus a Redis instance for the cart. All Deployments and Services are defined in [config-microservices.yaml](config-microservices.yaml).

```bash
kubectl apply -f config-microservices.yaml
```

![Microservices deployed to the cluster](images/microservices-deployed.png)
*Each microservice gets a Deployment and a Service. `frontend-external` exposes the shop through an AWS load balancer.*

## 3. Install the Prometheus stack with Helm

The monitoring stack is installed with the `kube-prometheus-stack` Helm chart from the prometheus-community repository. The chart installs the Prometheus Operator, which then creates and manages Prometheus, Alertmanager and Grafana, along with exporters for cluster and node metrics.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --create-namespace \
  --wait \
  --timeout 10m
```

`helm upgrade --install` installs the release if it doesn't exist yet and upgrades it if it does, so the same command can be run again safely. `--wait` makes Helm wait until the resources are ready before it reports success.

![Helm release deployed](images/monitoring-stack-deployed.png)
*The `monitoring` release has the status `deployed` in the `monitoring` namespace.*

Following the chart's notes, we list the pods that belong to the release to confirm that the operator and exporters are running.

```bash
kubectl --namespace monitoring get pods -l "release=monitoring"
```

![Prometheus stack pods running](images/prometheus-pods-running.png)
*The Prometheus Operator, kube-state-metrics and one node-exporter per node are all `Running`.*

## 4. Inspect what the stack created

The chart creates many resources in the `monitoring` namespace. Listing them shows how the stack is put together.

```bash
kubectl get all -n monitoring
```

The pods include Prometheus, Alertmanager and Grafana. Each one has a `ClusterIP` Service, so they can only be reached from inside the cluster or through port-forwarding.

![Pods and services in the monitoring namespace](images/pods%20and%20services.png)
*Pods and Services for Prometheus, Alertmanager, Grafana, the operator and the exporters.*

The same output shows the workload types behind those pods:

- **DaemonSet**: `node-exporter` runs one pod on every node to collect host metrics.
- **Deployments**: Grafana, the Prometheus Operator and kube-state-metrics.
- **StatefulSets**: Prometheus and Alertmanager. These are created and managed by the operator, not directly by the chart.

![DaemonSet, Deployments, ReplicaSets and StatefulSets](images/daemon-deployments-replicaset-statefulset.png)
*The node-exporter DaemonSet, the Deployments and their ReplicaSets, and the operator-managed StatefulSets for Prometheus and Alertmanager.*

ConfigMaps hold the configuration for the stack, including the Grafana datasource and the ready-made Grafana dashboards for the cluster, nodes, pods and workloads.

```bash
kubectl get configmap -n monitoring
```

![ConfigMaps in the monitoring namespace](images/config-map.png)
*ConfigMaps with the Grafana datasource and the default dashboards that come with the chart.*

Secrets store sensitive configuration such as the Grafana admin credentials, the Alertmanager and Prometheus configuration, and TLS assets.

```bash
kubectl get secret -n monitoring
```

![Secrets in the monitoring namespace](images/secrets.png)
*Secrets for Grafana, Alertmanager and Prometheus created by the chart.*

The Prometheus Operator extends Kubernetes with its own Custom Resource Definitions (CRDs) under `monitoring.coreos.com`, such as `Prometheus`, `Alertmanager`, `ServiceMonitor`, `PodMonitor` and `PrometheusRule`. With these, monitoring is configured declaratively with Kubernetes manifests instead of editing Prometheus config files by hand.

```bash
kubectl get crd
```

![Custom Resource Definitions](images/crd.png)
*The `monitoring.coreos.com` CRDs added by the Prometheus Operator, next to the AWS-specific CRDs that come with EKS.*

## 5. Access the UIs

Because the Services are `ClusterIP`, we use port-forwarding to reach the UIs from the local machine.

```bash
# Prometheus  -> http://localhost:9090
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring &

# Grafana     -> http://localhost:8080
kubectl port-forward svc/monitoring-grafana 8080:80 -n monitoring &

# Alertmanager -> http://localhost:9093
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093 -n monitoring &
```

Grafana's username is `admin`. Get the password with:

```bash
kubectl --namespace monitoring get secrets monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d ; echo
```
