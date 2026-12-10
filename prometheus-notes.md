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
  - [Creating \& Testing Custom Alert Rules](#creating--testing-custom-alert-rules)
    - [1. Defining Custom Rules via `PrometheusRule` (`alert-rules.yaml`)](#1-defining-custom-rules-via-prometheusrule-alert-rulesyaml)
      - [Breakdown of `alert-rules.yaml`](#breakdown-of-alert-rulesyaml)
      - [Understanding the PromQL Expressions](#understanding-the-promql-expressions)
    - [2. How the Prometheus Operator Loads New Rules Behind the Scenes](#2-how-the-prometheus-operator-loads-new-rules-behind-the-scenes)
    - [3. Testing Alerts \& Understanding Alert Lifecycle States](#3-testing-alerts--understanding-alert-lifecycle-states)
  - [Configuring Alertmanager for Email Notifications](#configuring-alertmanager-for-email-notifications)
    - [1. Inspecting the Alertmanager UI \& Default Configuration](#1-inspecting-the-alertmanager-ui--default-configuration)
    - [2. Configuring Email Alerts with `AlertmanagerConfig`](#2-configuring-email-alerts-with-alertmanagerconfig)
      - [Step A: Generate a Gmail App Password \& Create a Secret](#step-a-generate-a-gmail-app-password--create-a-secret)
      - [Step B: Apply the `AlertmanagerConfig` Manifest](#step-b-apply-the-alertmanagerconfig-manifest)
      - [Breakdown of `AlertmanagerConfig`](#breakdown-of-alertmanagerconfig)
    - [3. Live Reload \& End-to-End Alert Delivery](#3-live-reload--end-to-end-alert-delivery)
  - [Monitoring Third-Party Applications: Redis with Redis Exporter](#monitoring-third-party-applications-redis-with-redis-exporter)
    - [1. Current Monitoring Coverage vs. Application-Level Monitoring](#1-current-monitoring-coverage-vs-application-level-monitoring)
    - [2. How the Redis Exporter Works](#2-how-the-redis-exporter-works)
      - [Why Use the Helm Chart Instead of Manual Deployment?](#why-use-the-helm-chart-instead-of-manual-deployment)
    - [3. Installing `prometheus-redis-exporter` via Helm](#3-installing-prometheus-redis-exporter-via-helm)
      - [Step A: Configure `redis-value.yaml`](#step-a-configure-redis-valueyaml)
      - [Step B: Install the Helm Chart](#step-b-install-the-helm-chart)
      - [Step C: Verify in Prometheus UI](#step-c-verify-in-prometheus-ui)
    - [4. Creating Custom Alert Rules for Redis (`redis-rules.yaml`)](#4-creating-custom-alert-rules-for-redis-redis-rulesyaml)
    - [5. Importing a Pre-Built Redis Dashboard in Grafana](#5-importing-a-pre-built-redis-dashboard-in-grafana)
      - [Steps to Import into Grafana](#steps-to-import-into-grafana)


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


## Creating & Testing Custom Alert Rules

### 1. Defining Custom Rules via `PrometheusRule` (`alert-rules.yaml`)

Instead of editing Prometheus configuration files directly, you define custom alerting rules as a Kubernetes Custom Resource (`PrometheusRule`):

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
          expr: 100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100 > 50
          for: 2m
          labels:
            severity: warning
            namespace: monitoring
          annotations:
            description: "CPU load on host is over 50%\n Value = {{ $value }}\n Instance = {{ $labels.instance }}\n"
            summary: "Host CPU load high"

        - alert: KubernetesPodCrashLooping
          expr: kube_pod_container_status_restarts_total > 5
          for: 0m
          labels:
            severity: critical
            namespace: monitoring
          annotations:
            description: "Pod - {{ $labels.pod }} is CrashLooping\nTimes Restarted = {{ $value }}"
            summary: "Kubernetes pod crash looping"
```

#### Breakdown of `alert-rules.yaml`

* **`apiVersion` & `kind`:** Uses the Prometheus Operator API (`[monitoring.coreos.com/v1](https://monitoring.coreos.com/v1)`) and `PrometheusRule` resource type. *(Full schema details for `PrometheusRule` and `AlertmanagerConfig` are documented in the Prometheus Operator / OpenShift Monitoring APIs reference.)*
* **`metadata.labels`:** Including `release: monitoring` is critical because the Prometheus Operator uses label selectors (`ruleSelector`) to decide which `PrometheusRule` objects belong to this Prometheus instance.
* **`spec.groups`:** Organizes rules into named evaluation groups (`main.rules`).
* **`for`:** Sets how long the condition must stay true before firing (`2m` for CPU spikes to ignore brief bursts; `0m` for CrashLooping so it fires immediately).
* **`labels` & `annotations`:** Attach routing metadata (`severity`) and human-readable alert text using Go template variables (`{{ $value }}` for the evaluated metric result and `{{ $labels.<key> }}` for label values).

#### Understanding the PromQL Expressions

1. **High Host CPU Load (`HostHighCpuLoad`):**
   ```promql
   100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100 > 50
   ```
   * `node_cpu_seconds_total{mode="idle"}` tracks cumulative CPU idle seconds per core (from Node Exporter).
   * `rate(...[2m])` calculates the per-second idle rate over the last 2 minutes.
   * `avg by (instance) (...) * 100` averages idle time across all CPU cores per node (`instance`) and converts it to an idle percentage.
   * `100 - ... > 50` inverts idle percentage into active CPU usage percentage and triggers if it exceeds `50%`.

2. **Pod CrashLooping (`KubernetesPodCrashLooping`):**
   ```promql
   kube_pod_container_status_restarts_total > 5
   ```
   * Uses a metric from `kube-state-metrics` that counts total container restarts, triggering whenever any container restarts more than `5` times.

---

### 2. How the Prometheus Operator Loads New Rules Behind the Scenes

In the generated Prometheus configuration, `rule_files` points to a mounted directory backed by a Kubernetes `ConfigMap` (`prometheus-monitoring-kube-prometheus-prometheus-rulefiles-0/*.yaml`):

* **Why Manual Edits Fail:** You cannot manually edit that `ConfigMap` or the mounted YAML files because the **Prometheus Operator** runs a continuous reconciliation loop. If you modify the `ConfigMap` directly, the Operator detects configuration drift and overwrites your changes with its desired state.
* **How CRDs Solve This:**
  1. You apply your manifest with `kubectl apply -f alert-rules.yaml`.
  2. The **Prometheus Operator** watches the Kubernetes API for `PrometheusRule` CRDs matching `release: monitoring`, validates the YAML, and automatically writes your rules into the managed `rulefiles` `ConfigMap`.
  3. Inside the Prometheus pod (`prometheus-monitoring-kube-prometheus-prometheus-0`), the **`config-reloader`** sidecar container detects the updated `ConfigMap` file and triggers a live reload via Prometheus's HTTP reload endpoint (`/-/reload`).
* **Verifying the Reload:** You can check the sidecar container logs to confirm the reload succeeded:
  ```bash
  kubectl logs prometheus-monitoring-kube-prometheus-prometheus-0 -n monitoring -c config-reloader
  ```

---

### 3. Testing Alerts & Understanding Alert Lifecycle States

Once applied, the new rules (`HostHighCpuLoad` and `KubernetesPodCrashLooping`) appear under the **Alerts** tab in the Prometheus UI.

To test `HostHighCpuLoad`, spin up a temporary stress-test pod that saturates 4 CPU cores for 120 seconds:

```bash
kubectl run cpu-test --image=containerstack/cpustress -- --cpu 4 --timeout 120s --metrics-brief
```

As CPU usage spikes above 50% on Grafana dashboards, the alert moves through three states in the Prometheus UI:

1. **Inactive (Green):** The PromQL expression is false (CPU is under 50%).
2. **Pending (Yellow):** The PromQL expression evaluated to true, and Prometheus is waiting for the `for: 2m` timer to complete before escalating.
3. **Firing (Red):** The condition remained true for the full `2m` duration. Prometheus now actively pushes the firing alert to **Alertmanager**.

---

## Configuring Alertmanager for Email Notifications

### 1. Inspecting the Alertmanager UI & Default Configuration

Forward local port `9093` to the internal Alertmanager service to inspect its Web UI (`http://localhost:9093`):

```bash
kubectl port-forward service/monitoring-kube-prometheus-alertmanager 9093:9093 -n monitoring &
```

Under **Status** in the Alertmanager UI, you can view the active default configuration flow:

* **`global:`** Defines global settings such as `resolve_timeout` (how long Alertmanager waits before marking an alert resolved if Prometheus stops sending it).
* **`route:`** The root routing tree that receives all incoming alerts, groups related alerts together (`group_by`), waits briefly to batch simultaneous alerts (`group_wait`), and controls re-notification frequency (`repeat_interval`).
* **`receivers:`** Defines notification endpoints. By default, `kube-prometheus-stack` routes unmatched alerts to a `null` receiver (a blackhole receiver used for the always-firing `Watchdog` health-check alert).

### 2. Configuring Email Alerts with `AlertmanagerConfig`

To send real notifications via Gmail SMTP, create a Kubernetes Secret holding your credentials and an `AlertmanagerConfig` CRD:

#### Step A: Generate a Gmail App Password & Create a Secret

* Standard Gmail passwords are blocked by SMTP clients when 2-Step Verification (2FA) is enabled. Enable **2-Step Verification** in your Google Account security settings and generate a 16-character **App Password**.
* Store that App Password in a Kubernetes `Secret` inside the `monitoring` namespace:
  ```bash
  kubectl create secret generic gmail-auth \
    --from-literal=password='<YOUR_16_CHAR_APP_PASSWORD>' \
    -n monitoring
  ```

> Notes: You can also see all the alerts that have been fired in json format in alert manager on this - ```http://localhost:9093/api/v2/alerts```
> This has all the details of the alert like the labels, annotations, start time, end time, etc.

#### Step B: Apply the `AlertmanagerConfig` Manifest

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: main-rules-alert-config
  namespace: monitoring
  labels:
    release: monitoring
spec:
  route:
    receiver: 'email'
    repeatInterval: 30m
    routes:
      - matchers:
          - name: alertname
            value: HostHighCpuLoad
      - matchers:
          - name: alertname
            value: KubernetesPodCrashLooping
        repeatInterval: 10m
  receivers:
    - name: 'email'
      emailConfigs:
        - to: 'your-email@gmail.com'
          from: 'your-email@gmail.com'
          smarthost: 'smtp.gmail.com:587'
          authUsername: 'your-email@gmail.com'
          authIdentity: 'your-email@gmail.com'
          authPassword:
            name: gmail-auth
            key: password
```

#### Breakdown of `AlertmanagerConfig`

* **`apiVersion` & `kind`:** Uses `[monitoring.coreos.com/v1alpha1](https://monitoring.coreos.com/v1alpha1)` and `AlertmanagerConfig`, allowing declarative Alertmanager routing without manually editing the main Alertmanager Secret.
* **`metadata.labels`:** `release: monitoring` ensures the Prometheus Operator discovers and merges this config into the running Alertmanager instance.
* **`spec.route`:**
  * Sets `'email'` as the default `receiver` and sets a default `repeatInterval: 30m` (resending notifications every 30 minutes if an alert stays firing).
  * **`routes` (Child Routes):** Uses `matchers` to match specific `alertname` labels (`HostHighCpuLoad` inherits the 30-minute repeat interval, while `KubernetesPodCrashLooping` overrides it to `10m` for faster reminders).
* **`spec.receivers` (`emailConfigs`):**
  * Configures Gmail's SMTP server (`smtp.gmail.com:587`), sender/recipient addresses, and authentication details.
  * `authPassword` securely references the `password` key inside the `gmail-auth` Kubernetes `Secret` rather than hardcoding credentials in YAML.

### 3. Live Reload & End-to-End Alert Delivery

1. Apply the configuration with `kubectl apply -f alertmanager-config.yaml`.
2. Just like with Prometheus, the **Prometheus Operator** detects the new `AlertmanagerConfig` CRD, updates Alertmanager's configuration `Secret`, and the **`config-reloader`** sidecar container inside the Alertmanager pod (`alertmanager-monitoring-kube-prometheus-alertmanager-0`) detects the file change and triggers a live reload of Alertmanager.
3. Once an alert transitions to **Firing** in Prometheus, Prometheus pushes it to Alertmanager, which matches the route and dispatches an email containing the alert's `summary`, `description`, metric `$value`, and target `$labels` directly to your inbox.



## Monitoring Third-Party Applications: Redis with Redis Exporter

### 1. Current Monitoring Coverage vs. Application-Level Monitoring

Up to this point, the stack covers infrastructure and platform layers out of the box:
* **Monitored:** Kubernetes components, Cluster Node resource consumption (CPU/RAM/Disk), and the Prometheus stack itself.
* **Not Yet Monitored:** Third-party services (such as **Redis**) and custom microservices (such as the `online-shop` app).

While Kubernetes tracks whether the `redis-cart` pod is running, it has no visibility into **application-level** Redis health—such as whether Redis is experiencing too much load, hitting max client connections, or failing internally.

### 2. How the Redis Exporter Works

Because Redis does not natively expose a Prometheus `/metrics` endpoint, we deploy the community **Redis Exporter** ([redis_exporter](https://github.com/oliver006/redis_exporter)):

1. **Fetch:** `redis-exporter` connects to the `redis-cart` service and queries internal Redis stats (`INFO` metrics).
2. **Translate:** It converts Redis-specific metrics into the Prometheus text format.
3. **Expose:** It exposes those metrics on its own HTTP `/metrics` endpoint.
4. **Discover & Scrape:** A **`ServiceMonitor`** custom resource tells the Prometheus Operator about the exporter service so Prometheus automatically scrapes `/metrics`.

#### Why Use the Helm Chart Instead of Manual Deployment?

Deploying `redis_exporter` manually requires writing and wiring multiple Kubernetes objects (`Deployment`, `Service`, `ServiceMonitor`, `Secret` for Redis credentials, and RBAC rules). Using the official community Helm chart (`prometheus-redis-exporter`) packages all of these resources into a single configurable release.

### 3. Installing `prometheus-redis-exporter` via Helm

#### Step A: Configure `redis-value.yaml`

Create a custom values file (`redis-value.yaml`) to enable the `ServiceMonitor` and point the exporter to your Redis service:

```yaml
serviceMonitor:
  enabled: true
  labels:
    release: monitoring
redisAddress: redis://redis-cart.default.svc.cluster.local:6379
# redisAddress: redis://redis-cart:6379
```

* **Cross-Namespace vs. Same-Namespace DNS:**
  * Because `redis-exporter` is installed inside the `monitoring` namespace while the `redis-cart` service runs in the `default` namespace, `redisAddress` uses the full Kubernetes cluster DNS name (`redis://redis-cart.default.svc.cluster.local:6379`).
  * If both `redis-exporter` and `redis-cart` are deployed in the **same** namespace, you can use the short service name instead (`redis://redis-cart:6379`).
* **Additional Chart Options:** Only minimal required settings are overridden here, but the chart supports many production configurations—such as passing Redis username/password authentication via Secrets, TLS certificates, custom annotations, and resource limits. Full options are documented in the chart README: `[https://github.com/prometheus-community/helm-charts/blob/main/charts/prometheus-redis-exporter/README.md](https://github.com/prometheus-community/helm-charts/blob/main/charts/prometheus-redis-exporter/README.md)`.

#### Step B: Install the Helm Chart

Run the Helm install command inside the `monitoring` namespace:

```bash
helm install redis-exporter oci://ghcr.io/prometheus-community/charts/prometheus-redis-exporter -f redis-value.yaml -n monitoring
```

#### Step C: Verify in Prometheus UI

1. **Status -> Targets:** A new `serviceMonitor/monitoring/redis-exporter/...` target entry appears in the `UP` state.
2. **Graph (Query Editor):** All Redis metrics (prefixed with `redis_`, such as `redis_up`, `redis_connected_clients`, and `redis_memory_used_bytes`) become available for querying and alerting.

---

### 4. Creating Custom Alert Rules for Redis (`redis-rules.yaml`)

Using the newly exposed Redis metrics, define a `PrometheusRule` CRD to alert when Redis goes down or approaches its connection limit:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: redis-rules
  namespace: monitoring
  labels:
    app: kube-prometheus-stack
    release: monitoring
spec:
  groups:
    - name: redis-rules
      rules:
        - alert: RedisDown
          expr: 'redis_up == 0'
          for: 1m
          labels:
            severity: critical
          annotations:
            summary: Redis down (instance {{ $labels.instance }})
            description: "Redis instance is down\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"

        - alert: RedisTooManyConnections
          expr: 'redis_connected_clients / redis_config_maxclients * 100 > 90 and redis_config_maxclients > 0'
          for: 2m
          labels:
            severity: warning
          annotations:
            summary: Redis too many connections (instance {{ $labels.instance }})
            description: "Redis is running out of connections (> 90% used)\n  VALUE = {{ $value }}\n  LABELS = {{ $labels }}"
```

* **`RedisDown`:** Fires a `critical` alert if `redis_up == 0` continuously for `1m`.
* **`RedisTooManyConnections`:** Calculates active client percentage (`redis_connected_clients / redis_config_maxclients * 100`) and fires a `warning` alert if usage exceeds `90%` for `2m` (provided `maxclients` is configured above `0`).
* **Community Alert Rule Templates:** Rather than writing every PromQL alert from scratch, you can browse ready-made rule templates for Redis and other databases in the Awesome Prometheus Alerts catalog: `[https://samber.github.io/awesome-prometheus-alerts/rules/databases/redis/](https://samber.github.io/awesome-prometheus-alerts/rules/databases/redis/)`.

---

### 5. Importing a Pre-Built Redis Dashboard in Grafana

Instead of building Redis charts panel-by-panel, you can import a community-maintained Grafana dashboard designed specifically for `redis_exporter`:

* **Dashboard Reference:** `[https://grafana.com/grafana/dashboards/763-redis-dashboard-for-prometheus-redis-exporter-1-x/](https://grafana.com/grafana/dashboards/763-redis-dashboard-for-prometheus-redis-exporter-1-x/)` (Dashboard ID: **`763`**).

#### Steps to Import into Grafana

1. Open the Grafana UI and navigate to **Dashboards** in the left sidebar.
2. Click the **New** dropdown button (top right) and select **Import**.
3. Enter the dashboard ID **`763`** (or paste the full Grafana dashboard URL) into the **Import via grafana.com** field and click **Load**.
4. Select your **Prometheus** data source (`default`) from the dropdown menu, choose a folder, and click **Import**.
5. Grafana immediately renders full time-series panels for Redis uptime, connected clients, memory usage, commands per second, and cache hit/miss ratios.

## Monitoring Your Own Application (Node.js with `prom-client`)

### 1. Overview & Workflow

At this stage, cluster nodes, Kubernetes components, the Prometheus stack, and third-party services like Redis are monitored. To monitor your own custom application (such as a Node.js web service), you instrument the source code using a Prometheus client library matching your programming language (`prom-client` for Node.js).

The end-to-end workflow follows four steps:
1. Expose a `/metrics` endpoint in your Node.js application using `prom-client`.
2. Containerize and deploy the application inside your Kubernetes cluster.
3. Create a **`ServiceMonitor`** custom resource so Prometheus automatically scrapes the new target.
4. Build custom alerting rules and Grafana dashboards using the scraped application metrics.

---

### 2. Instrumenting the Node.js Application (`server.js`)

As a developer, your job is to **define the metrics** you want to track and **record values inside your route logic**. Below is the instrumented Express application:

```javascript
const express = require('express');
const path = require('path');
const fs = require('fs');
const app = express();

const client = require('prom-client');
const collectDefaultMetrics = client.collectDefaultMetrics;
// Probe every 5th second.
collectDefaultMetrics({ timeout: 5000 });

const httpRequestsTotal = new client.Counter({
  name: 'http_request_operations_total',
  help: 'Total number of Http requests'
});

const httpRequestDurationSeconds = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of Http requests in seconds',
  buckets: [0.1, 0.5, 2, 5, 10]
});

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.end(await client.register.metrics());
});

app.get('/', function (req, res) {
  // Simulate sleep for a random number of milliseconds
  var start = new Date();
  var simulateTime = Math.floor(Math.random() * (10000 - 500 + 1) + 500);

  setTimeout(function (argument) {
    // Simulate execution time
    var end = new Date() - start;
    httpRequestDurationSeconds.observe(end / 1000); // convert to seconds
  }, simulateTime);

  httpRequestsTotal.inc();
  res.sendFile(path.join(__dirname, "index.html"));
});

app.get('/profile-picture-andrea', function (req, res) {
  const img = fs.readFileSync(path.join(__dirname, "images/profile-andrea.jpg"));
  res.writeHead(200, { 'Content-Type': 'image/jpg' });
  res.end(img, 'binary');
});

app.get('/profile-picture-ari', function (req, res) {
  const img = fs.readFileSync(path.join(__dirname, "images/profile-ari.jpeg"));
  res.writeHead(200, { 'Content-Type': 'image/jpg' });
  res.end(img, 'binary');
});

app.listen(3000, function () {
  console.log("app listening on port 3000!");
});
```

#### Code Breakdown & Purpose

* **Default Metrics (`collectDefaultMetrics`):**
  * Automatically collects standard Prometheus-recommended process metrics alongside Node.js runtime metrics (such as event loop lag, heap memory usage, active handles, and garbage collection).
  * *(Note: In newer versions of `prom-client`, `collectDefaultMetrics()` runs automatically without needing a `timeout` option.)*
* **Custom Counter (`http_request_operations_total`):**
  * A cumulative metric that only increases (and resets to `0` if the Node.js process restarts).
  * Calling `httpRequestsTotal.inc()` inside the `/` route increments the counter by `1` on every incoming request.
* **Custom Histogram (`http_request_duration_seconds`):**
  * Samples request durations and sorts observations into configurable latency buckets (`[0.1, 0.5, 2, 5, 10]` seconds) to track response-time distribution and frequency.
  * **Why random delay is simulated:** In a simple local app, responses finish in a few milliseconds, producing a flat graph. Adding a random delay (`500ms` to `10,000ms`) imitates realistic, variable production processing times so latency graphs and histogram buckets show meaningful variation. `httpRequestDurationSeconds.observe(end / 1000)` records the elapsed duration in seconds.
* **Exposing `/metrics` (`client.register`):**
  * Registers a dedicated HTTP `GET /metrics` route that sets the proper Prometheus content-type header (`client.register.contentType`) and outputs all collected default and custom metrics (`await client.register.metrics()`). Running the app locally and visiting `http://localhost:3000/metrics` displays this raw text output.

---

### 3. Deploying to Kubernetes & Configuring `ServiceMonitor`

#### Step A: Build Image & Create Registry Pull Secret

1. Build the Docker image for your Node.js app and push it to your private Docker Hub repository.
2. Create a Kubernetes `docker-registry` Secret (`my-registry-key`) in the `default` namespace so Kubernetes nodes can authenticate and pull the private image:
   ```bash
   kubectl create secret docker-registry my-registry-key \
     --docker-server=https://index.docker.io/v1/ \
     --docker-username=<DOCKERHUB_USERNAME> \
     --docker-password=<DOCKERHUB_PASSWORD_OR_TOKEN> \
     --docker-email=<YOUR_EMAIL>
   ```

#### Step B: Apply `Deployment`, `Service`, and `ServiceMonitor`

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodeapp
  labels:
    app: nodeapp
spec:
  selector:
    matchLabels:
      app: nodeapp
  template:
    metadata:
      labels:
        app: nodeapp
    spec:
      imagePullSecrets:
        - name: my-registry-key
      containers:
        - name: nodeapp
          image: <your-dockerhub-username>/<image-name>:<tag>
          ports:
            - containerPort: 3000
          imagePullPolicy: Always
---
apiVersion: v1
kind: Service
metadata:
  name: nodeapp
  labels:
    app: nodeapp
spec:
  type: ClusterIP
  selector:
    app: nodeapp
  ports:
    - name: service
      protocol: TCP
      port: 3000
      targetPort: 3000
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: monitoring-node-app
  labels:
    release: monitoring
    app: nodeapp
spec:
  endpoints:
    - path: /metrics
      port: service
      targetPort: 3000
  namespaceSelector:
    matchNames:
      - default
  selector:
    matchLabels:
      app: nodeapp
```

#### Breakdown of the Kubernetes & `ServiceMonitor` Manifests

* **`Deployment` (`nodeapp`):**
  * Runs your containerized Node.js app on port `3000`, attaches the `app: nodeapp` pod label, and references `imagePullSecrets: [name: my-registry-key]` to pull from your private Docker Hub repository.
* **`Service` (`nodeapp`):**
  * Exposes the `nodeapp` pods internally via a `ClusterIP` service on port `3000`.
  * **Important:** Notice the named port `name: service` under `ports:`—`ServiceMonitor` references ports by their **string name** rather than numeric port number.
* **`ServiceMonitor` (`monitoring-node-app`):**
  * **`metadata.labels` (`release: monitoring`):** Required so the Prometheus Operator's `serviceMonitorSelector` discovers this resource and adds it to your `monitoring` Prometheus server.
  * **`spec.endpoints`:** Tells Prometheus to scrape `/metrics` on the service port named `service` (which maps to container `targetPort: 3000`).
  * **`spec.namespaceSelector` (`matchNames: [default]`):** Tells Prometheus to look for the target `Service` inside the `default` namespace (even if the `ServiceMonitor` itself is created in `monitoring` or `default`).
  * **`spec.selector` (`matchLabels: app: nodeapp`):** Matches the `Service` labeled `app: nodeapp`, allowing Prometheus to dynamically discover all backing pod IPs.

---

### 4. Verifying Targets, Alerts & Grafana Dashboards

1. **Prometheus UI (`Status -> Targets`):** Once applied, `serviceMonitor/default/monitoring-node-app/0` (or `monitoring/...`) appears as an `UP` target.
2. **Prometheus UI (`Graph`):** Your custom metrics (`http_request_operations_total`, `http_request_duration_seconds_bucket`, `_sum`, `_count`) and Node.js default metrics (`nodejs_eventloop_lag_seconds`, `process_resident_memory_bytes`, etc.) become queryable via PromQL.
3. **Custom Alerts & Grafana Panels:** You can now write `PrometheusRule` alerts on your app's request rate or p95 latency (using `histogram_quantile()`) and build custom Grafana dashboard panels visualizing request traffic and response-time distributions over time.