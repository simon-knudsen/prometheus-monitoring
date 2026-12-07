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

`kubectl port-forward` keeps running in the terminal and prints a line for every connection it handles.

![Port-forwarding to Prometheus](images/port%20forwarding.png)
*Local port 9090 is forwarded to the Prometheus Service in the cluster.*

### Prometheus

With the port-forward running, the Prometheus UI is available at http://localhost:9090. From here we can run PromQL queries, see alerts and check the status of the server.

![Prometheus UI](images/prometheus-UI.png)
*The Prometheus query page.*

Under **Status > Target health** we can see every endpoint Prometheus scrapes. The chart creates a `ServiceMonitor` for each component, such as the API server, kubelet, CoreDNS, kube-state-metrics, node-exporter, Grafana and Alertmanager, so the cluster is monitored without any extra configuration.

![Prometheus targets](images/targets.png)
*All targets discovered through the ServiceMonitors are `up`.*

### Grafana

Grafana is available at http://localhost:8080. The username is `admin`. Get the password with:

```bash
kubectl --namespace monitoring get secrets monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d ; echo
```

![Grafana home page](images/grafana.png)
*The Grafana home page after logging in.*

The chart comes with a Prometheus datasource and a set of ready-made dashboards for Kubernetes, Alertmanager, CoreDNS, etcd and Node Exporter, which are found under **Dashboards**.

![Default Grafana dashboards](images/dashboards.png)
*The dashboards that come with `kube-prometheus-stack`.*

The **Kubernetes / Compute Resources / Cluster** dashboard gives an overview of CPU and memory usage, requests and limits across the whole cluster, broken down by namespace.

![Cluster dashboard](images/cluster.png)
*CPU and memory usage for the `default`, `kube-system` and `monitoring` namespaces.*

The **Kubernetes / Compute Resources / Pod** dashboard drills down into a single pod. Here we look at one of the microservices and compare its CPU usage with its requests and limits.

![Pod dashboard](images/pods.png)
*CPU usage, throttling and quota for the `adservice` pod.*

The **Node Exporter / Nodes** dashboard uses the metrics from node-exporter to show CPU, load, memory, disk and network for each worker node.

![Node dashboard](images/nodes.png)
*Host metrics for a single worker node.*

---

# Configure Alerting for our Application

## Technologies used

Prometheus, Kubernetes, Linux

## Project description

Configure the monitoring stack to notify us whenever CPU usage is over 50% or a Pod cannot start.

- Configure alert rules in the Prometheus server
- Configure Alertmanager with an email receiver

## 1. Create an alert rule

With the Prometheus Operator, alert rules are not added to a Prometheus config file. Instead, we create a `PrometheusRule` resource and the operator loads it into Prometheus for us. The rule is defined in [alert-rules.yaml](alert-rules.yaml).

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: main-rules
  namespace: monitoring
  labels:
    app: kube-prometheus-stack
    release: monitoring
spec:
  groups:
  - name: main.rules
    rules:
    - alert: HostHighCpuLoad
      expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 50
      for: 2m
      labels:
        severity: warning
        namespace: monitoring
      annotations:
        description: "CPU load on host is over 50%\n Value = {{ $value }}\n Instance = {{ $labels.instance }}\n"
        summary: "Host CPU load high"
```

A few things are worth pointing out:

- **`expr`** calculates the CPU usage of each node as 100% minus the share of time the CPU is idle, and checks whether it is over 50%.
- **`for: 2m`** means the condition must stay true for two minutes before the alert fires. This avoids alerts for short spikes.
- **`labels`** are attached to the alert. `severity` can be used to route alerts, and `namespace` lets the alert match the Alertmanager configuration in the `monitoring` namespace.
- **`release: monitoring`** in the metadata is required. Prometheus only loads `PrometheusRule` resources that match its `ruleSelector`, which is set to this label by the Helm chart. Without it the rule would be created but never loaded.

We can check which label Prometheus is looking for with:

```bash
kubectl get prometheus -n monitoring monitoring-kube-prometheus-prometheus \
  -o jsonpath='{.spec.ruleSelector}'
```

Then we apply the rule.

```bash
kubectl apply -f alert-rules.yaml
```

![PrometheusRule created](images/rule%20created.png)
*The `main-rules` PrometheusRule is created in the cluster.*

After a short while, the operator reloads Prometheus and the rule shows up under **Alerts** in the Prometheus UI. The state is `INACTIVE` because CPU usage is below 50%. It changes to `PENDING` when the threshold is crossed, and to `FIRING` once it has stayed above it for two minutes.

![Alert rule in Prometheus](images/alert%20created%20in%20prometheus.png)
*The `HostHighCpuLoad` rule loaded into Prometheus as part of the `main.rules` group.*

## 2. Configure Alertmanager with an email receiver

Prometheus decides when an alert fires, and Alertmanager decides who gets notified and how. With the operator, Alertmanager is configured with an `AlertmanagerConfig` resource, defined in [alert-manager-configuration.yaml](alert-manager-configuration.yaml).

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: main-rules-alert-config
  namespace: monitoring
spec:
  route:
    receiver: "email"
    groupBy: ["alertname", "instance"]
    groupWait: 30s
    groupInterval: 5m
    repeatInterval: 12h
    routes:
      - matchers:
          - name: alertname
            value: HostHighCpuLoad
        receiver: "email"
        repeatInterval: 10m
  receivers:
    - name: "email"
      emailConfigs:
        - to: "<your-email>"
          from: "<your-email>"
          smarthost: "smtp.gmail.com:587"
          authUsername: "<your-email>"
          authIdentity: "<your-email>"
          authPassword:
            name: gmail-auth
            key: password
```

The **`route`** decides which alerts go to which receiver:

- **`groupBy`** bundles alerts with the same `alertname` and `instance` into one notification, so a busy node doesn't flood the inbox.
- **`groupWait: 30s`** waits 30 seconds after the first alert in a group before sending, so related alerts can arrive in the same email.
- **`groupInterval: 5m`** is how long to wait before sending an update when new alerts are added to a group that has already been notified.
- **`repeatInterval: 12h`** resends a notification for an alert that is still firing. The child route for `HostHighCpuLoad` lowers this to 10 minutes.

The operator automatically adds a `namespace="monitoring"` matcher to this route, because the `AlertmanagerConfig` lives in the `monitoring` namespace. This is why the alert rule sets the `namespace: monitoring` label. Without it, the alert would never reach this route.

The **`receivers`** section defines an `email` receiver that sends notifications through Gmail's SMTP server (`smtp.gmail.com:587`). The password is not written in the file. Instead, `authPassword` points to the `password` key of a Kubernetes Secret called `gmail-auth`.

The Secret is defined in [email-secret.yaml](email-secret.yaml). The value must be base64-encoded. For Gmail, use an [app password](https://support.google.com/accounts/answer/185833) rather than the account password.

```bash
echo -n 'your-app-password' | base64
```

Then we apply the Secret and the Alertmanager configuration.

```bash
kubectl apply -f email-secret.yaml
kubectl apply -f alert-manager-configuration.yaml
```

Note that `email-secret.yaml` should not be committed with a real password in it.

The operator merges the `AlertmanagerConfig` into the running Alertmanager configuration. We can check that it was picked up in the Alertmanager UI at http://localhost:9093 under **Status**, which shows the full generated config.

![Alertmanager config updated with the email receiver](images/alert-manager-config-updated.png)
*The generated config contains the receiver `monitoring/main-rules-alert-config/email` with Gmail's SMTP settings. The operator prefixes the name with the namespace and the name of the `AlertmanagerConfig`, and the password is hidden as `<secret>`.*

## 3. Test the alert with a CPU stress test

To check that the alert rule works, we put load on the CPU on purpose. Before the test, the **Kubernetes / Compute Resources / Cluster** dashboard in Grafana shows a low baseline CPU usage across the cluster.

![CPU usage before the stress test](images/cpu-stresstest-before.png)
*Cluster CPU utilisation is under 5% before the test.*

We start a pod that runs the `containerstack/cpustress` image. It keeps 4 CPU workers busy for 30 seconds at a time.

```bash
kubectl run cpu-test --image=containerstack/cpustress -- --cpu 4 --timeout 30s --metrics-brief
```

The `cpu-test` pod shows up next to the microservices in the `default` namespace.

```bash
kubectl get pod
```

![cpu-test pod running](images/cpu%20test.png)
*The `cpu-test` pod is `Running` in the `default` namespace.*

Back in Grafana, CPU usage for the `default` namespace climbs sharply while the stress test runs.

![CPU spike during the stress test](images/cpu-test-trigger.png)
*The CPU spike in the `default` namespace caused by the `cpu-test` pod.*

As soon as the CPU usage of a node goes over 50%, the `HostHighCpuLoad` rule in the Prometheus UI under **Alerts** goes from `INACTIVE` to `PENDING`. The alert labels show which node it is (`instance`) and the current value.

![Alert pending in Prometheus](images/alert-prometheus.png)
*The alert is `PENDING` for the node `192.168.4.207` with a CPU usage of about 98%. It has been active for 1 minute, so it hasn't reached the 2 minutes required by `for: 2m` yet.*

When the load has stayed above the threshold for two minutes, the alert changes to `FIRING` and Prometheus sends it to Alertmanager.

![Alert firing in Prometheus](images/alert-fired.png)
*After 2 minutes above 50%, the alert is `FIRING`.*

### Email notification

Alertmanager matches the alert to the `email` route and, after the 30 second `groupWait`, sends the notification through Gmail.

![Alert email in Gmail](images/alert-email.png)
*The email from Alertmanager. The subject shows the state, the alert name and the instance, and the body lists the labels and annotations, with `{{ $value }}` in the description replaced by the actual CPU usage.*

This confirms that the whole chain works: the `PrometheusRule` fires in Prometheus, Alertmanager routes it with the `AlertmanagerConfig`, and the email is sent using the credentials from the `gmail-auth` Secret. While the alert keeps firing, the email is repeated every 10 minutes because of the `repeatInterval` on the child route.

Because the pod's restart policy is `Always`, the stress test starts again every time it finishes. Delete the pod when the test is done:

```bash
kubectl delete pod cpu-test
```
