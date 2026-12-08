# Prometheus Notes

## Table of Contents
- [Prometheus Notes](#prometheus-notes)
  - [Table of Contents](#table-of-contents)
  - [Why Prometheus?](#why-prometheus)
  - [Prometheus Architecture](#prometheus-architecture)
    - [Metrics: Format \& Core Types](#metrics-format--core-types)
      - [Core Metric Types](#core-metric-types)
    - [Collecting Metrics from Targets \& Exporters](#collecting-metrics-from-targets--exporters)
      - [Native Endpoints vs. Exporters](#native-endpoints-vs-exporters)
      - [How an Exporter Works](#how-an-exporter-works)
      - [Example: Monitoring a Linux Server with Node Exporter](#example-monitoring-a-linux-server-with-node-exporter)
    - [Monitoring Your Own Applications](#monitoring-your-own-applications)
      - [Key Application Metrics to Track](#key-application-metrics-to-track)
      - [Exposing `/metrics` via Client Libraries](#exposing-metrics-via-client-libraries)
    - [Pull Mechanism vs. Push Systems](#pull-mechanism-vs-push-systems)
      - [Challenges with Push-Based Monitoring](#challenges-with-push-based-monitoring)
      - [Advantages of Prometheus's Pull Model](#advantages-of-prometheuss-pull-model)
      - [Exception: Short-Lived Jobs \& Pushgateway](#exception-short-lived-jobs--pushgateway)
  - [Configuring Prometheus \& Core Components](#configuring-prometheus--core-components)
    - [Structure of `prometheus.yml`](#structure-of-prometheusyml)
      - [Default Job Values](#default-job-values)
  - [Alertmanager, Storage \& Querying](#alertmanager-storage--querying)
    - [Alertmanager Workflow](#alertmanager-workflow)
    - [Data Storage](#data-storage)
    - [Querying \& Visualization (PromQL)](#querying--visualization-promql)
      - [Example PromQL Queries](#example-promql-queries)
  - [Prometheus Characteristics \& Scaling](#prometheus-characteristics--scaling)
    - [Strengths vs. Limitations](#strengths-vs-limitations)
    - [Workarounds \& Prometheus Federation](#workarounds--prometheus-federation)
  - [Prometheus with Docker \& Kubernetes](#prometheus-with-docker--kubernetes)
    - [Deploying the Prometheus Stack in a Kubernetes Cluster](#deploying-the-prometheus-stack-in-a-kubernetes-cluster)
      - [1. Manual YAML Configuration](#1-manual-yaml-configuration)
      - [2. Using the Prometheus Operator](#2-using-the-prometheus-operator)
      - [3. Using a Helm Chart to Deploy the Operator (Recommended)](#3-using-a-helm-chart-to-deploy-the-operator-recommended)
  - [Hands-On Setup: Deploying Prometheus on AWS EKS with Helm](#hands-on-setup-deploying-prometheus-on-aws-eks-with-helm)
    - [1. Cluster \& Application Baseline](#1-cluster--application-baseline)
    - [2. Add \& Update the Prometheus Helm Repository](#2-add--update-the-prometheus-helm-repository)
    - [3. Create \& Switch to the `monitoring` Namespace](#3-create--switch-to-the-monitoring-namespace)
    - [4. Install `kube-prometheus-stack` via Helm](#4-install-kube-prometheus-stack-via-helm)
    - [5. Verify Pods \& Access Grafana](#5-verify-pods--access-grafana)
    - [Resources Deployed by `kube-prometheus-stack`](#resources-deployed-by-kube-prometheus-stack)
      - [1. 3 Deployments (and 3 ReplicaSets)](#1-3-deployments-and-3-replicasets)
      - [2. 2 StatefulSets](#2-2-statefulsets)
      - [3. 1 DaemonSet](#3-1-daemonset)
      - [4. Pods \& Services](#4-pods--services)
      - [What You Get Out of the Box](#what-you-get-out-of-the-box)
    - [Inspecting StatefulSets, Operator \& Config Reloader Internals](#inspecting-statefulsets-operator--config-reloader-internals)
      - [1. Configuration \& Rules Mapping in the Prometheus Pod](#1-configuration--rules-mapping-in-the-prometheus-pod)
      - [2. The `config-reloader` Sidecar Container](#2-the-config-reloader-sidecar-container)
      - [3. Role of the Prometheus Operator (`oper.yaml`)](#3-role-of-the-prometheus-operator-operyaml)
      - [4. Key Practical Takeaway: What You Actually Need to Edit](#4-key-practical-takeaway-what-you-actually-need-to-edit)
  - [Monitoring Goals \& Exploring the Prometheus UI](#monitoring-goals--exploring-the-prometheus-ui)
    - [1. What Are We Trying to Monitor?](#1-what-are-we-trying-to-monitor)
    - [2. Accessing the Prometheus Web UI](#2-accessing-the-prometheus-web-ui)
    - [3. Understanding Targets: Instances vs. Jobs](#3-understanding-targets-instances-vs-jobs)
    - [4. Querying \& Filtering Metrics in Prometheus UI](#4-querying--filtering-metrics-in-prometheus-ui)
    - [5. Prometheus UI vs. Grafana](#5-prometheus-ui-vs-grafana)
  - [Data Visualization with Grafana](#data-visualization-with-grafana)
    - [1. Accessing the Grafana UI \& Retrieving Credentials](#1-accessing-the-grafana-ui--retrieving-credentials)
    - [2. Grafana Hierarchy \& Structure](#2-grafana-hierarchy--structure)
    - [3. Pre-Built Dashboards vs. Custom Dashboards](#3-pre-built-dashboards-vs-custom-dashboards)
  - [Alerting in Prometheus](#alerting-in-prometheus)
    - [1. Why Alerting Matters \& Two-Part Workflow](#1-why-alerting-matters--two-part-workflow)
    - [2. Default Alert Rules \& Rule States in Prometheus UI](#2-default-alert-rules--rule-states-in-prometheus-ui)
    - [Anatomy of a Prometheus Alert Rule](#anatomy-of-a-prometheus-alert-rule)
      - [Key Fields Explained](#key-fields-explained)


## Why Prometheus?
- As devops architecture is becoming complex and distributed - you have a microservice architecture, and you have multiple services running on multiple nodes - and without prometheus we have no insight of what is happening at infrastructure, platform or application level. Things like errors, enough resources, overloading, response latency, etc. 

- In a case lets say - where in a microservice architecture - a database got down because of some issue - and that is causing more and more issues, so we need a monitoring tool that consistantly monitor whether services are up and running, and if not - it should alert us. Also it identifies problems before they even occur and alerts the admin team to take action. 
- With monitoring we can have alerts coming when:
  - On infrastructure level - CPU, Memory, Disk, Network, etc. are overloading or underutilized.
  - On application level - response latency, errors, etc. are increasing. And specifically which service is causing the issue.
  - If you wanna get notified on a application where you can't have a log data loss - you can configure a alert where ram, or storage is 50% or 60% utilized - so that you can start the process of scaling by taking communication further with the team.
  - If a service is slowing down - and it is sending a lot of errors - it will slow down the entire network - so we can have a alert configured for that service to notify the team to take action.

## Prometheus Architecture
- We a prometheus which does the main work, its made up of 3 parts.
  1. Time Series Database - It has a time series data, which stores metrics, errors of services etc.
  2. Data Retrieval Worker - It pull metrics data from applications, services, etc and stores that into database.
  3. HTTP Server - It has a web interface where we can see the metrics, errors, etc. And it also has a alerting mechanism where we can configure alerts for specific metrics, errors, etc. And it also has a query language called PromQL which we can use to query the metrics data.

- Prometheus can monitor many things like:
  - Linux/windows server.
  - Apache server
  - Single application
  - services like database etc.

- Those things which prometheus monitors are called targets, and each target has units of monitoring.
  - For linux server target it could be CPU, Memory, Disk, Network, etc.
  - For an application target it could be response latency, errors, etc.
- The units that we record are called metrics - this is what get stored in the database.


### Metrics: Format & Core Types

Prometheus scrapes metrics over HTTP in a human-readable, text-based format. Every exposed metric includes two metadata attributes (`HELP` and `TYPE`) so Prometheus can document and store the data properly:

* **`HELP`:** A short description explaining what the metric measures.
* **`TYPE`:** Defines the metric's data behavior so Prometheus knows how to store and query it.

#### Core Metric Types

1. **Counter:** *"...how many times X happened"*
   * A cumulative value that only increases (or resets to `0` on process restart).
   * **Use cases:** Total HTTP requests served, completed jobs, or error counts.
   * **Query tip:** Usually wrapped in `rate()` or `increase()` rather than read as a raw total.

2. **Gauge:** *"...what is the current value of X now?"*
   * A point-in-time snapshot that can move both up and down.
   * **Use cases:** Active memory usage, CPU temperature, or current queue size.
   * **Query tip:** Queried directly to inspect current system state.

3. **Histogram:** *"...how long or how big?"*
   * Samples observations and sorts them into configurable buckets alongside a total sum and count.
   * **Use cases:** Request latency durations or response payload sizes.
   * **Query tip:** Used with `histogram_quantile()` to calculate percentiles like p95 or p99 latency.


### Collecting Metrics from Targets & Exporters

Prometheus collects metrics using a pull-based model where the **Data Retrieval Worker** scrapes HTTP endpoints (typically `hostaddress/metrics`) from configured targets. For Prometheus to ingest this data, the endpoint must expose metrics in the expected Prometheus text format.

#### Native Endpoints vs. Exporters

* **Native `/metrics` Endpoints:** Modern cloud-native tools (like Kubernetes components) expose a `/metrics` endpoint in the Prometheus format out of the box.
* **Exporters:** Many infrastructure components and third-party services (like Linux servers, databases, or hardware) do not natively expose Prometheus metrics. In these cases, you deploy an **Exporter** alongside the target.

#### How an Exporter Works

1. **Fetch:** The exporter connects to the target service and collects its raw internal metrics.
2. **Convert:** It translates those raw metrics into the standardized Prometheus text format.
3. **Expose:** It exposes its own HTTP `/metrics` endpoint, which the Prometheus **Data Retrieval Worker** then scrapes on schedule.

#### Example: Monitoring a Linux Server with Node Exporter

To monitor OS and hardware metrics on a Linux machine, you use the official **Node Exporter**:

1. Download the `node_exporter` binary archive (or run it using an official **Docker image**).
2. Extract (`untar`) and execute the binary on the target server.
3. Node Exporter gathers host metrics (CPU, memory, disk, network), converts them, and exposes a `/metrics` endpoint (default port `9100`).
4. Configure Prometheus (`prometheus.yml`) to scrape that target endpoint.

*(Note: Official and community exporters exist for a wide range of systems, including databases, messaging queues, and hardware like NVIDIA GPUs, Windows servers, and network routers.)*

### Monitoring Your Own Applications

Unlike third-party databases or servers that require separate exporters, custom applications are instrumented directly inside your codebase so Prometheus can track application-level behavior.

#### Key Application Metrics to Track

* **Request Volume & Latency:** How many requests the application is handling and how fast they complete.
* **Exceptions & Errors:** How many unhandled exceptions or failed operations occur over time.
* **Resource Usage:** How much CPU, memory, or thread/connection pool capacity the application process consumes.

#### Exposing `/metrics` via Client Libraries

* Prometheus provides official and community **client libraries** for popular languages (such as Python, Java, Go, and Node.js).
* By integrating a client library into your app, you can register custom Counters, Gauges, and Histograms in code, and the library automatically handles formatting and exposing the `/metrics` HTTP endpoint for Prometheus to scrape.

### Pull Mechanism vs. Push Systems

Unlike traditional monitoring platforms such as Amazon CloudWatch or New Relic, where servers and applications actively **push** metrics to a centralized collector, Prometheus uses a **pull-based** model where the server scrapes HTTP endpoints on its own schedule.

#### Challenges with Push-Based Monitoring

When many microservices continuously push data to one central platform:

* **High Network Traffic & Bottlenecks:** Simultaneous spikes in pushed metrics can overwhelm the central collector and make the monitoring system itself a bottleneck.
* **Extra Agent Overhead:** You often need to install and maintain additional daemons or forwarding tools on every host just to push metrics out.

#### Advantages of Prometheus's Pull Model

* **Controlled Ingestion Rate:** Prometheus decides when and how fast to scrape targets, preventing traffic floods.
* **Direct Health Detection:** If a scrape fails, Prometheus immediately knows the target service is unreachable or down.
* **Multi-Instance Scraping:** Multiple Prometheus servers (such as staging, production, or HA replicas) can independently scrape the exact same target endpoints without reconfiguring the application.
* **Zero Push-Agent Dependency:** Applications only need to expose an HTTP `/metrics` endpoint rather than managing outbound connections to a monitoring backend.

#### Exception: Short-Lived Jobs & Pushgateway

* **The Problem:** Short-lived batch jobs or cron tasks may start, finish, and exit before Prometheus's next scrape interval occurs, causing their metrics to be missed.
* **The Solution (Pushgateway):** The short-lived job pushes its final metrics at exit to an intermediate **Pushgateway** service. Pushgateway holds those metrics and exposes a `/metrics` endpoint so the Prometheus **Data Retrieval Worker** can still pull and store them in its Time Series Database.


## Configuring Prometheus & Core Components

Prometheus determines which targets to scrape and how often through its main configuration file (`prometheus.yml`) combined with dynamic **Service Discovery**.

### Structure of `prometheus.yml`

* **`global:`** Sets default intervals applied across all scrape jobs unless overridden:
  * `scrape_interval`: How frequently Prometheus pulls metrics from targets (e.g., `15s`).
  * `evaluation_interval`: How frequently Prometheus evaluates recording and alerting rules (e.g., `15s`).
* **`rule_files:`** Points to external YAML files containing recording rules (for pre-aggregating expensive metrics) and alerting rules (conditions that fire alerts).
* **`scrape_configs:`** Defines the jobs and targets Prometheus monitors. By default, Prometheus scrapes its own `/metrics` endpoint (`job_name: "prometheus"` on `localhost:9090`), and you can define additional jobs such as `node_exporter` with custom intervals.

```yaml
global:
  scrape_interval:     15s
  evaluation_interval: 15s

rule_files:
  # - "first.rules"
  # - "second.rules"

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ['localhost:9090']

  - job_name: node_exporter
    scrape_interval: 1m
    scrape_timeout: 1m
    static_configs:
      - targets: ['localhost:9100']
```

#### Default Job Values

Unless explicitly overridden inside a job definition, Prometheus assumes the following defaults for every scrape job:

```yaml
metrics_path: "/metrics"
scheme: "http"
```

---

## Alertmanager, Storage & Querying

### Alertmanager Workflow

1. Prometheus evaluates alert conditions defined in `rule_files` against incoming metrics.
2. When a condition is met, the Prometheus Server pushes the alert to **Alertmanager**.
3. Alertmanager handles deduplication, grouping, and routing, then notifies teams via **Email**, **Slack**, or other configured receivers.

### Data Storage

* **Local Storage:** Prometheus stores ingested metrics on local disk (`HDD/SSD`) using an optimized **custom Time Series Database (TSDB) format**.
* **Remote Storage:** For long-term retention or centralized storage, Prometheus can integrate with external remote storage systems.

### Querying & Visualization (PromQL)

* The Prometheus HTTP Server exposes an API that accepts **PromQL** (Prometheus Query Language) queries.
* You can query data directly in the built-in **Prometheus Web UI** or connect visualization tools like **Grafana**, which uses PromQL in the background to render graphs and tables.

#### Example PromQL Queries

* Query all HTTP status codes except `4xx` responses:
  ```promql
  http_requests_total{status!~"4.."}
  ```

* Return the 5-minute per-second rate of `http_requests_total` evaluated across the past 30 minutes:
  ```promql
  rate(http_requests_total[5m])[30m:]
  ```

* Example Grafana query calculating the 5-minute garbage collection rate for a specific job and namespace:
  ```promql
  rate(go_gc_duration_seconds_count{job="cortex-ops/distributor",namespace="cortex-ops"}[5m])
  ```

---

## Prometheus Characteristics & Scaling

### Strengths vs. Limitations

* **Strengths:** Reliable, stand-alone, and self-containing. It continues operating even when other parts of your infrastructure are broken, requires minimal setup, and keeps operations simple.
* **Limitations:** Because a single Prometheus server stores data locally and scrapes targets independently, it can be difficult to scale horizontally in very large environments.

### Workarounds & Prometheus Federation

* **Single-Node Tuning:** Increase the Prometheus server's hardware capacity or limit the number of metrics collected.
* **Prometheus Federation:** To scale alongside large cloud applications, deploy multiple Prometheus servers (e.g., per cluster or region) and configure a higher-level Prometheus server to scrape aggregated data from those other Prometheus servers.


## Prometheus with Docker & Kubernetes

Prometheus is natively designed for modern containerized and cloud-native environments, offering full compatibility with both **Docker** and **Kubernetes**:

* **Official Docker Images:** All core Prometheus components (such as the Prometheus server, Alertmanager, Pushgateway, and Node Exporter) are packaged and distributed as ready-to-use Docker images.
* **Easy Container Deployment:** Because every component runs cleanly as a stateless or volume-backed container, Prometheus can be deployed directly onto Docker hosts or orchestrated inside Kubernetes clusters (for example, using Helm charts or the Prometheus Operator).
* **Out-of-the-Box Kubernetes Monitoring:** Kubernetes components natively expose `/metrics` endpoints in the Prometheus format, allowing Prometheus to discover and monitor cluster node resources, pods, and control-plane health right out of the box.

### Deploying the Prometheus Stack in a Kubernetes Cluster

Deploying a complete monitoring stack in Kubernetes involves coordinating multiple components (Prometheus Server, Alertmanager, Grafana, and exporters) across various Kubernetes objects (`StatefulSets`, `Deployments`, `Services`, `ConfigMaps`, and `Secrets`). There are three main approaches to setting this up:

#### 1. Manual YAML Configuration

* Write all Kubernetes manifest files (`StatefulSet`, `Deployment`, `ConfigMap`, `Secret`, `Service`) manually and apply them in the proper dependency order.
* **Drawback:** Highly inefficient and requires significant ongoing effort to configure, wire together, and maintain every individual resource.

#### 2. Using the Prometheus Operator

* An **Operator** acts as a dedicated manager for all Prometheus stack components inside Kubernetes.
* **Workflow:**
  1. Locate the Prometheus Operator manifests.
  2. Deploy the Operator into your Kubernetes cluster.
* **Benefit:** Automatically manages the lifecycle and configuration of Prometheus, Alertmanager, and related resources as a single unified system using Kubernetes Custom Resource Definitions (CRDs).

#### 3. Using a Helm Chart to Deploy the Operator (Recommended)

* The Prometheus community maintains an official **Helm chart** (such as `kube-prometheus-stack`) that packages the Operator alongside pre-configured dashboards, alerts, and exporters.
* **Division of Responsibilities:**
  * **Helm:** Handles the initial one-command installation and upgrades of the entire stack (`Pods`, `StatefulSets`, `Services`, `ConfigMaps`, and `Secrets`).
  * **Operator:** Continuously manages and reconciles the monitoring setup inside the cluster after deployment.

## Hands-On Setup: Deploying Prometheus on AWS EKS with Helm

This setup provisions an Amazon EKS cluster, runs a microservices application on it, and deploys the full Prometheus monitoring stack using the community Helm chart (`kube-prometheus-stack`).

### 1. Cluster & Application Baseline

* **EKS Cluster Provisioning:** Create the Kubernetes cluster using `eksctl` with default settings (`eksctl create cluster`), which automatically configures the VPC, control plane, and worker node group.
* **Microservices Workload:** Deploy the target microservices application (such as `shippingservice` and related pods) onto the cluster so there are active workloads to observe.

### 2. Add & Update the Prometheus Helm Repository

Register the official `prometheus-community` chart repository in Helm and fetch the latest chart index:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo list
helm repo update
```

### 3. Create & Switch to the `monitoring` Namespace

Isolate all monitoring components (Prometheus Operator, Prometheus Server, Alertmanager, Grafana, and exporters) inside a dedicated namespace:

```bash
kubectl create namespace monitoring
kubens monitoring
```

*(Note: `kubens monitoring` sets `monitoring` as your active context namespace so subsequent `kubectl` commands target it by default.)*

### 4. Install `kube-prometheus-stack` via Helm

Deploy the complete monitoring stack under the release name `monitoring` inside the `monitoring` namespace:

```bash
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
```
If the command above does not work, use the OCI chart instead.
```bash
helm install monitoring oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack -n monitoring
```

This single release installs:
* **Prometheus Operator:** Manages Prometheus and Alertmanager instances via Kubernetes CRDs (`ServiceMonitor`, `PodMonitor`, `PrometheusRule`).
* **Prometheus Server:** Scrapes metrics and stores them in its local Time Series Database (TSDB).
* **Alertmanager:** Handles alert deduplication, grouping, and notification routing.
* **Grafana:** Pre-configured visualization UI wired to Prometheus as its default data source.
* **Node Exporter & `kube-state-metrics`:** Collects host-level node metrics and Kubernetes object state metrics out of the box.

### 5. Verify Pods & Access Grafana

Once the Helm installation completes, verify that all monitoring pods are running and retrieve the auto-generated Grafana `admin` password:

```bash
# Check status of all pods deployed by the release
kubectl --namespace monitoring get pods -l "release=monitoring"

# Decode the Grafana admin password from the Kubernetes Secret
kubectl --namespace monitoring get secrets monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo

# Forward Grafana locally on port 3000
export POD_NAME=$(kubectl --namespace monitoring get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=monitoring" -oname)
kubectl --namespace monitoring port-forward $POD_NAME 3000
```

After port-forwarding, open `http://localhost:3000` in your browser and log in with username `admin` and the decoded password.


### Resources Deployed by `kube-prometheus-stack`

Running `kubectl get all -n monitoring` after installing the `kube-prometheus-stack` Helm chart lists common workloads and services created for the monitoring stack. It does not include every resource type, such as PersistentVolumeClaims or custom resources:

```bash
kubectl get all -n monitoring
```

#### 1. 3 Deployments (and 3 ReplicaSets)

Each Deployment automatically manages a corresponding `ReplicaSet` to keep its pod running:

* **`monitoring-kube-prometheus-operator`:** The Prometheus Operator pod, which watches for monitoring Custom Resource Definitions (CRDs) and creates/manages the Prometheus and Alertmanager `StatefulSets`.
* **`monitoring-grafana`:** Runs the Grafana dashboard and visualization UI.
* **`monitoring-kube-state-metrics`:** Deployed as a sub-chart dependency; listens to the Kubernetes API server and exposes metrics about cluster object states (deployments, pods, nodes, jobs).

#### 2. 2 StatefulSets

Stateful components that require stable identities and persistent storage are deployed as `StatefulSets` by the Operator:

* **`prometheus-monitoring-kube-prometheus-prometheus`:** The core Prometheus Server (Data Retrieval Worker, local Time Series Database, and PromQL HTTP Server).
* **`alertmanager-monitoring-kube-prometheus-alertmanager`:** The Alertmanager instance responsible for receiving alerts from Prometheus and routing notifications (such as Email or Slack).

#### 3. 1 DaemonSet

* **`monitoring-prometheus-node-exporter`:** A `DaemonSet` ensures one Node Exporter pod runs on every Linux worker node in the cluster (`DESIRED: 2`, `CURRENT: 2` on a 2-node cluster), translating host-level metrics (such as CPU usage and server load) into Prometheus format.

#### 4. Pods & Services

* **Pods:** Created and managed automatically by the Deployments (`ReplicaSets`), `StatefulSets`, and `DaemonSet` listed above.
* **Services (`ClusterIP`):** Every component gets its own internal Kubernetes `Service` (such as `monitoring-grafana`, `monitoring-kube-prometheus-prometheus`, `monitoring-kube-prometheus-alertmanager`, `monitoring-kube-state-metrics`, and `monitoring-prometheus-node-exporter`) so Prometheus can scrape their endpoints and components can communicate internally.

#### What You Get Out of the Box

* Complete monitoring stack (Prometheus, Alertmanager, Grafana) pre-wired together.
* Pre-configured scrape rules tailored for Kubernetes clusters.
* Automatic monitoring of both **Worker Nodes** (via Node Exporter) and **Kubernetes cluster components** (via `kube-state-metrics` and native control-plane endpoints).


### Inspecting StatefulSets, Operator & Config Reloader Internals

To inspect how the `kube-prometheus-stack` components are wired together under the hood, you can export the `describe` output of the `StatefulSets` (Prometheus and Alertmanager) and the Operator `Deployment` into local text/YAML files for inspection:

```bash
kubectl describe statefulset prometheus-monitoring-kube-prometheus-prometheus -n monitoring > prom.yaml
kubectl describe statefulset alertmanager-monitoring-kube-prometheus-alertmanager -n monitoring > alert.yaml
kubectl describe deployment monitoring-kube-prometheus-operator -n monitoring > oper.yaml
```

#### 1. Configuration & Rules Mapping in the Prometheus Pod

Inspecting `prom.yaml` reveals how Prometheus receives its scrape targets and alerting rules inside the container:

* **Startup Flag:** The Prometheus container runs with `--config.file=/etc/prometheus/config_out/prometheus.env.yaml` (the active configuration telling Prometheus which endpoints to scrape) alongside `--web.enable-lifecycle` (which allows hot-reloading configs without restarting the pod).
* **Volume Mounts:** Under `Mounts:`, Kubernetes maps external `ConfigMaps` and `Secrets` into container paths:
  * `/etc/prometheus/config_out` from `config-out` (holds the processed `prometheus.env.yaml` scrape configuration).
  * `/etc/prometheus/rules/prometheus-monitoring-kube-prometheus-prometheus-rulefiles-0` (holds the alerting and recording rule YAML files).
  * `/prometheus` from `prometheus-monitoring-kube-prometheus-prometheus-db` (read-write persistent volume for TSDB storage).
* **Tracing the Source Objects:** By matching the mount names to the `Volumes:` section at the bottom of the `StatefulSet` description, you can find the exact Kubernetes `Secret` or `ConfigMap` backing each mount and inspect its raw contents (e.g., `kubectl get secret <secret-name> -o yaml` or `kubectl get configmap <cm-name> -o yaml`).

#### 2. The `config-reloader` Sidecar Container

Inside both the Prometheus and Alertmanager pods, the Operator injects a secondary sidecar container named **`config-reloader`** (`prometheus-config-reloader`):

* **Role:** Watches the mounted configuration file (`/etc/prometheus/config/prometheus.yaml.gz`) and rules directory (`--watched-dir=/etc/prometheus/rules/...`) for any updates.
* **Hot-Reloading:** Whenever a `Secret` or `ConfigMap` changes, `config-reloader` decompresses/substitutes environment variables into `/etc/prometheus/config_out/prometheus.env.yaml` and sends an HTTP POST request to `--reload-url=[http://127.0.0.1:9090/-/reload](http://127.0.0.1:9090/-/reload)`, updating Prometheus live with zero downtime.

#### 3. Role of the Prometheus Operator (`oper.yaml`)

* **Orchestrator of the Monitoring Stack:** Inspecting the `monitoring-kube-prometheus-operator` deployment shows that it acts as the central brain managing the stack.
* **Automated Injection:** It automatically configures and injects the `prometheus-config-reloader` sidecar (along with its CPU/memory requests and limits) into the Prometheus and Alertmanager pods, and reconciles Custom Resource Definitions (CRDs).

#### 4. Key Practical Takeaway: What You Actually Need to Edit

You never manually edit the generated `Secrets`, `ConfigMaps`, or `StatefulSet` YAML directly, because the Operator continuously overwrites them. Instead, your two main operational tasks are:

1. **Adding or adjusting alert rules** (via `PrometheusRule` CRDs or Helm values).
2. **Adjusting Prometheus scrape configurations** (via `ServiceMonitor` / `PodMonitor` CRDs or Helm values) so Prometheus discovers your custom application endpoints.

## Monitoring Goals & Exploring the Prometheus UI

### 1. What Are We Trying to Monitor?

The core goal of monitoring a Kubernetes environment is gaining **visibility** into both infrastructure and workloads so you can detect anomalies early and react before outages occur:

* **Cluster Nodes:** Track hardware capacity and detect anomalies like CPU spikes, RAM exhaustion, high server load, or insufficient disk storage.
* **Applications:** Track application-level behavior such as request volume and unauthorized or failed requests.
* **Kubernetes Components:** Monitor pod health, StatefulSets, Services, and overall application availability.

### 2. Accessing the Prometheus Web UI

Because the Prometheus service (`monitoring-kube-prometheus-prometheus`) runs as an internal `ClusterIP` service, you can expose it locally on port `9090` using `kubectl port-forward`:

```bash
kubectl port-forward service/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring &
```

Once forwarded, open `http://localhost:9090` in your browser to access the built-in Prometheus Web UI.

### 3. Understanding Targets: Instances vs. Jobs

Navigating to **Status -> Targets** in the Prometheus UI shows all endpoints Prometheus is actively scraping, grouped by their `ServiceMonitor` configurations:

* **Instance:** A single scrapeable HTTP endpoint (for example, `https://192.168.126.215/metrics` or `192.168.126.215:443`). Each target shows its current health **State** (`UP` or `DOWN`), attached **Labels**, **Last Scrape** timestamp, and **Scrape Duration**.
* **Job:** A logical collection of instances that serve the same purpose (for example, `job="apiserver"` groups all Kubernetes API server endpoints together, while `kubelet` or `coredns` group their respective endpoints).

### 4. Querying & Filtering Metrics in Prometheus UI

Under the **Graph** tab, you can execute PromQL queries to inspect raw metric series in either **Table** view (current snapshot values) or **Graph** view:

* You can narrow down high-volume metrics by applying label filters inside curly braces `{}`:

```promql
apiserver_request_total{job="apiserver"}
```

* Each returned time series displays its full set of key-value labels (such as `code`, `endpoint`, `instance`, `job`, `namespace`, `resource`, `service`, and `verb`) alongside its current numeric value.

### 5. Prometheus UI vs. Grafana

* **Prometheus UI:** Best suited for verifying target health (`UP`/`DOWN`), inspecting available metrics and labels, and testing quick ad-hoc PromQL expressions.
* **Grafana:** Used for rich, multi-panel dashboards that visualize trends over time (such as historical CPU usage, memory consumption, and traffic patterns across nodes and pods).


## Data Visualization with Grafana

Grafana is an open-source visualization and analytics tool already deployed by `kube-prometheus-stack` and pre-configured to pull metrics from the Prometheus server.

### 1. Accessing the Grafana UI & Retrieving Credentials

1. **Port-Forward the Grafana Service:** Forward local port `8080` to port `80` of the internal `monitoring-grafana` `ClusterIP` service (running it in the background with `&`):
   ```bash
   kubectl port-forward service/monitoring-grafana 8080:80 -n monitoring &
   ```
   *(Open `http://localhost:8080` in your browser once forwarding starts.)*

2. **Retrieve Login Credentials:**
   * **Username:** `admin`
   * **Password:** Extract and decode the auto-generated admin password stored in the `monitoring-grafana` Kubernetes Secret:
   ```bash
   kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
   ```
   * **How this command works:**
     * `kubectl get secret -n monitoring monitoring-grafana`: Fetches the Secret object created by Helm for Grafana.
     * `-o jsonpath="{.data.admin-password}"`: Extracts only the value of the `admin-password` field from the JSON structure (Kubernetes stores all `Secret` data encoded in Base64).
     * `| base64 --decode`: Pipes that Base64 string into `base64 --decode` to convert it back into plain-text characters.
     * `; echo`: Prints a clean newline after the password so your terminal prompt does not stick to the end of the password string.

### 2. Grafana Hierarchy & Structure

Grafana organizes visual metrics in a top-down hierarchy:

* **Folders:** Top-level directories used to group related dashboards (e.g., Kubernetes, Applications, Infrastructure).
* **Dashboards:** A view composed of one or more panels tracking a specific system or service.
* **Rows:** Collapsible logical dividers inside a dashboard (such as `CPU`, `Memory`, or `Disk`) used to group related panels together.
* **Panels:** The core visualization building blocks (graphs, gauges, tables, stat boxes). Each panel is powered by a query editor tied to a data source (Prometheus) and can be moved or resized freely.

### 3. Pre-Built Dashboards vs. Custom Dashboards

* **Out-of-the-Box Dashboards:** `kube-prometheus-stack` ships with dozens of pre-configured dashboards. For example, navigating to **Dashboards -> Node Exporter / Nodes** lets you select any cluster node instance (`:9100`) and inspect time-series charts for CPU usage, load average, memory breakdown, and disk I/O.
* **Custom Dashboards:** You can also build custom dashboards from scratch by adding new panels and writing **PromQL** queries (via the visual Builder or raw Code editor) to query specific application or cluster metrics from Prometheus.


## Alerting in Prometheus

### 1. Why Alerting Matters & Two-Part Workflow

Instead of watching dashboards continuously, alerting configures the monitoring stack to notify you automatically whenever something unexpected occurs (such as CPU usage exceeding 50%, a Pod failing to start/restart, or an application becoming inaccessible), allowing you to jump into Grafana dashboards to investigate and react.

Alerting in Prometheus is split into two distinct components:

1. **Alert Rules (Prometheus Server):** Define the exact PromQL conditions and thresholds that constitute a problem (for example, triggering an alert if average CPU usage crosses `50%` when normal baseline traffic sits at `20-40%`).
2. **Alertmanager:** Receives fired alerts from the Prometheus Server and handles routing, grouping, and sending notifications to external channels such as **Email** or **Slack**.

### 2. Default Alert Rules & Rule States in Prometheus UI

Installing `kube-prometheus-stack` includes a large set of pre-configured alerting and recording rules mounted into Prometheus for core cluster and stack components (such as `alertmanager`, `config-reloaders`, `etcd`, `kube-state-metrics`, `kubernetes-apps`, `kubernetes-system-scheduler`, and `node-exporter`).

In the Prometheus Web UI under the **Alerts** tab, each rule is color-coded by its current state:

* **Green (`inactive` / `0 active`):** Normal state. The alert condition is currently false, so no action is needed.
* **Red (`firing` / `1 active`):** Problem state. The alert condition has been met and Prometheus has actively sent the alert to **Alertmanager** to trigger notifications.
  * **Action & Context:** When a rule turns red, inspect the expanded rule details to see which target/job triggered it and check Grafana dashboards to troubleshoot. *(Note: On managed clusters like AWS EKS, control-plane alerts such as `KubeSchedulerDown` or `KubeControllerManagerDown` may fire if the corresponding metrics endpoints are not exposed to Prometheus.)*

### Anatomy of a Prometheus Alert Rule

Expanding an alert rule in the Prometheus UI shows the YAML fields that define when an alert triggers, how severe it is, and what context gets sent in the notification:

```yaml
name: AlertmanagerFailedReload
expr: max_over_time(alertmanager_config_last_reload_successful{job="monitoring-kube-prometheus-alertmanager",namespace="monitoring"}[5m]) == 0
for: 10m
labels:
  severity: critical
annotations:
  description: Configuration has failed to load for {{ $labels.namespace }}/{{ $labels.pod }}.
  runbook_url: https://runbooks.prometheus-operator.dev/runbooks/alertmanager/alertmanagerfailedreload
  summary: Reloading an Alertmanager configuration has failed.
```

#### Key Fields Explained

* **`name`:** The unique identifier for the alert rule (e.g., `AlertmanagerFailedReload`).
* **`expr` (Query):** The PromQL expression Prometheus evaluates on every `evaluation_interval`. If the query returns a result (evaluates to true), the alert becomes active.
* **`for`:** The waiting duration (e.g., `10m`) for which the `expr` condition must remain continuously true before Prometheus transitions the alert from **Pending** (yellow) to **Firing** (red). This prevents noisy notifications from brief, self-healing spikes.
* **`labels`:** Key-value metadata attached to the alert (such as `severity: critical` or `severity: warning`). Alertmanager uses these labels to route alerts to the appropriate notification channel (for example, sending `critical` alerts to Slack and `warning` alerts to Email).
* **`annotations`:** Longer, human-readable informational fields attached to the alert payload so engineers know what broke and how to fix it:
  * **`summary`:** A brief one-line overview of the issue.
  * **`description`:** Detailed context explaining what happened, supporting dynamic template variables like `{{ $labels.namespace }}` and `{{ $labels.pod }}`.
  * **`runbook_url`:** A direct link to documentation or troubleshooting steps for resolving that specific alert.