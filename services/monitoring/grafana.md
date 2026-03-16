# Grafana — monitoring01

## Overview

This document describes the deployment and validation of **Grafana** on the server **monitoring01** in the **Linux Production Infrastructure Platform**.

Grafana is the visualization layer of the monitoring platform. It provides dashboards that allow administrators to analyze infrastructure metrics collected by **Prometheus**.

Grafana enables operators to:

- visualize system performance
- monitor infrastructure health
- analyze resource utilization
- create operational dashboards
- configure monitoring alerts

In this infrastructure environment, Grafana queries metrics from **Prometheus** and displays them through interactive dashboards.

---

# Infrastructure Context

Grafana runs on the monitoring server inside the **server infrastructure network**.

| Parameter | Value |
|---|---|
| Hostname | monitoring01 |
| IP Address | 10.20.0.20 |
| Operating System | Ubuntu Server 24.04 LTS |
| Network | 10.20.0.0/24 |
| Service | Grafana |
| Default Port | 3000 |

Grafana communicates with Prometheus over the internal infrastructure network.

---

# Role of Grafana

Grafana is responsible for providing **visual insights into infrastructure metrics**.

Key responsibilities include:

- dashboard visualization
- time-series metric exploration
- operational monitoring
- alert rule configuration
- infrastructure health visualization

Grafana does not collect metrics directly. Instead, it queries Prometheus to retrieve monitoring data.

---

# Grafana Service

Grafana runs as a **systemd service** on the monitoring server.

Service verification command:

```bash
systemctl status grafana-server
```

This confirms that the Grafana service is installed, enabled, and running.

📸 Screenshot  
![alt text](../../screenshots/monitoring/grafana-service-status.png)

---

# Network Port Verification

Grafana listens on **TCP port 3000**.

Verification command:

```bash
ss -tulpn | grep 3000
```

| Port | Service |
|---|---|
| 3000 | Grafana Web Interface |



---

# Grafana Web Interface

The Grafana web interface allows administrators to access dashboards and monitoring tools.

Access URL:

```
http://monitoring01.home.lab:3000
```

Through this interface administrators can:

- create dashboards
- configure data sources
- explore metrics
- manage alert rules
- monitor infrastructure status

📸 Screenshot:  
![alt text](../../screenshots/monitoring/grafana-login.png)

---

# Prometheus Data Source

Grafana uses **Prometheus** as its primary data source.

Data source configuration:

| Parameter | Value |
|---|---|
| Data Source Type | Prometheus |
| Prometheus URL | http://localhost:9090 |

This configuration allows Grafana to retrieve metrics stored in Prometheus.

---

# Dashboard Creation

Grafana dashboards provide visual monitoring of infrastructure metrics.

Example dashboard created for **dns1** displays:

- available memory
- total memory
- CPU usage
- system load averages

Dashboards allow administrators to observe system performance trends and detect anomalies.

📸 Screenshot   
![](../../screenshots/monitoring/grafana-dashboard.png.png)

---

# Alert Rules

Grafana supports alerting rules that trigger notifications when metrics exceed defined thresholds.

Example alert rule:

```
node_memory_MemFree_bytes{job="dns1_node_exporter"} / 1073741824
```

Alert condition:

```
memory < 0.1
```

This alert triggers when available system memory drops below the defined threshold.

📸 Screenshot location  
![](../../screenshots/monitoring/grafana-alert.png)

---

# Operational Use

Grafana dashboards provide real-time visibility into infrastructure systems.

Operational monitoring examples include:

- observing CPU utilization
- monitoring memory usage
- tracking disk usage
- analyzing system load
- identifying abnormal resource consumption

Grafana dashboards allow administrators to quickly understand the current health of the infrastructure.

---

# Current Deployment Status

| Component | Status |
|---|---|
| Grafana Service | Running |
| Port 3000 | Listening |
| Prometheus Data Source | Connected |
| Infrastructure Dashboard | Operational |
| Alert Rules | Configured |

Grafana is currently used to visualize metrics from the monitoring platform.

---

# Related Documentation

Monitoring platform documentation:

```
services/monitoring/
├── README.md
├── prometheus.md
├── node-exporter.md
└── grafana.md
```

| File | Description |
|---|---|
| README.md | Monitoring platform overview |
| prometheus.md | Metrics collection service |
| node-exporter.md | Linux metrics exporter |

Architecture documentation:

```
architecture/observability-architecture.md
```

---

# Summary

Grafana is deployed on **monitoring01** as the visualization layer of the monitoring platform.

It connects to Prometheus to retrieve infrastructure metrics and provides dashboards that allow administrators to monitor system health and performance.

This component enables clear operational visibility across the Linux Production Infrastructure Platform.
