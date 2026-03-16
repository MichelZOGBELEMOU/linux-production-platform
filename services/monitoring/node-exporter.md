# Node Exporter — Infrastructure Metrics Exporter

## Overview

This document describes the deployment and validation of **Node Exporter** in the **Linux Production Infrastructure Platform**.

Node Exporter is responsible for exposing **system-level metrics from Linux hosts** so that they can be collected by **Prometheus**.

It provides visibility into system resources such as:

- CPU utilization
- memory usage
- disk usage
- filesystem statistics
- network traffic
- system load

These metrics are essential for monitoring infrastructure health and diagnosing system performance issues.

Node Exporter runs on each monitored Linux server and exposes metrics through an HTTP endpoint.

---

# Infrastructure Context

Node Exporter is deployed on monitored infrastructure hosts.

Current monitored hosts include:

| Host | Role |
|---|---|
| monitoring01 | Monitoring platform |
| dns1 | DNS infrastructure server |

Metrics from these hosts are scraped by **Prometheus running on monitoring01**.

---

# Node Exporter Service

Node Exporter runs as a **systemd service** on each monitored host.

Screenshoot:

![alt text](../../screenshots/monitoring/node-service-unit.png)

Service verification command:

```bash
systemctl status node_exporter
```

This confirms that the exporter service is installed, enabled, and running.

📸 Screenshot location  
![alt text](../../screenshots/monitoring/node-exporter-status.png)

---

# Metrics Endpoint

Node Exporter exposes metrics via an HTTP endpoint.

Default endpoint:

```
http://host:9100/metrics
```

Example local validation:

```bash
curl http://localhost:9100/metrics
```

This endpoint exposes metrics in a format compatible with Prometheus.

📸 Screenshot  
![`screenshots/monitoring/node-exporter-metrics-local.png`](../../screenshots/monitoring/node-exporter-metrics.png.png)

---

# Network Port

Node Exporter listens on **TCP port 9100**.

Verification command:

```bash
ss -tulpn | grep 9100
```

| Port | Service |
|---|---|
| 9100 | Node Exporter |


---

# Remote Metrics Verification

Metrics exposure from remote hosts can be verified from the monitoring server.

Example verification from **monitoring01**:

```bash
curl http://dns1.home.lab:9100/metrics
```

This confirms that the monitoring platform can retrieve metrics from remote infrastructure hosts.

📸 Screenshot  
![alt text](../../screenshots/monitoring/dns1-metric.png)

---

# Metrics Collected

Node Exporter provides a large number of infrastructure metrics.

Examples include:

### CPU Metrics

- CPU usage
- CPU idle time
- CPU load averages

Example metric:

```
node_cpu_seconds_total
```

---

### Memory Metrics

- total memory
- free memory
- cached memory
- swap usage

Example metric:

```
node_memory_MemAvailable_bytes
```

---

### Disk Metrics

- disk usage
- filesystem availability
- disk I/O statistics

Example metric:

```
node_filesystem_size_bytes
```

---

### Network Metrics

- network traffic
- packets transmitted
- packets received
- network errors

Example metric:

```
node_network_receive_bytes_total
```

---

# Integration with Prometheus

Prometheus collects metrics from Node Exporter using scrape targets defined in its configuration.

Example scrape configuration:

![alt text](../../screenshots/monitoring/prometheus-config.png)

Prometheus periodically scrapes the `/metrics` endpoint of each exporter.

---

# Metrics Flow

The monitoring pipeline operates as follows:

```
Linux Host
   │
Node Exporter
   │
HTTP metrics endpoint :9100
   │
Prometheus
   │
Grafana dashboards
```

This architecture separates:

- metric collection
- storage
- visualization

---

# Operational Use

Node Exporter metrics support multiple operational workflows.

Examples include:

- monitoring system resource usage
- detecting abnormal CPU load
- identifying low disk space
- observing memory pressure
- analyzing network activity

These metrics help administrators detect issues before they impact infrastructure stability.

---

# Current Deployment Status

| Component | Status |
|---|---|
| monitoring01 Node Exporter | Running |
| dns1 Node Exporter | Running |
| Prometheus scraping | Operational |
| Metrics endpoint | Verified |

Node Exporter is currently operational across the monitored infrastructure hosts.

---

# Related Documentation

Monitoring documentation:

```
services/monitoring/
├── README.md
├── prometheus.md
├── grafana.md
└── node-exporter.md
```

| File | Description |
|---|---|
| README.md | Monitoring platform overview |
| prometheus.md | Metrics collection service |
| grafana.md | Dashboard visualization platform |

Architecture documentation:

```
architecture/observability-architecture.md
```

---

# Summary

Node Exporter provides system-level metrics for Linux hosts within the infrastructure environment.

These metrics are collected by **Prometheus** and visualized through **Grafana dashboards**, forming the foundation of the monitoring platform.

This exporter enables real-time visibility into system performance and supports proactive infrastructure monitoring.
