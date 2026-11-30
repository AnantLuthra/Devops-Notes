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