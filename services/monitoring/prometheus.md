# Prometheus — monitoring01

## Overview

This document describes the deployment, configuration, and validation of **Prometheus** on the server **monitoring01** in the **Linux Production Infrastructure Platform**.

Prometheus is the central metrics collection service of the monitoring platform. It collects metrics from monitored systems, stores time-series data, and provides the query engine used by dashboards and alerting systems.

In this infrastructure environment, Prometheus works together with:

| Component | Role |
|---|---|
| Node Exporter | Provides system metrics from Linux hosts |
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes metrics and dashboards |

Prometheus forms the **metrics collection layer** of the observability architecture.

---

# Infrastructure Context

Prometheus runs on the monitoring server inside the **server infrastructure network**.

| Parameter | Value |
|---|---|
| Hostname | monitoring01 |
| IP Address | 10.20.0.20 |
| Operating System | Ubuntu Server 24.04 LTS |
| Network | 10.20.0.0/24 |
| Service | Prometheus |
| Default Port | 9090 |

Prometheus communicates with monitored systems across the **server network**.

---

# Role of Prometheus

Prometheus performs several key functions in the monitoring platform.

Responsibilities include:

- collecting metrics from monitored hosts
- storing time-series monitoring data
- executing queries using **PromQL**
- evaluating alert rules
- providing the data source for Grafana dashboards

Prometheus is the **central metrics collector** for the infrastructure.

---

# Prometheus Service

Prometheus runs as a **systemd service** on the monitoring server.

![Preparation](../../screenshots/monitoring/prometheus-1.png)

![copy](../../screenshots/monitoring/prometheus-2.png)

![Prometheus Unit file](../../screenshots/monitoring/prometheus-3.png)


Service verification command:

```bash
systemctl status prometheus
```

This confirms that the service is installed, enabled, and running.

📸 Screenshot  
![`screenshots/monitoring/prometheus-service-status.png`](../../screenshots/monitoring/prometheus-5.png)

---

# Network Port Verification

Prometheus listens on **TCP port 9090**.

Verification command:

```bash
ss -tulpn | grep 9090
```

This confirms that Prometheus is accepting incoming connections on the expected port.

| Port | Service |
|---|---|
| 9090 | Prometheus Web Interface |



---

# Prometheus Web Interface

The Prometheus web interface provides access to:

- metrics queries
- monitoring targets
- configuration status
- time-series visualization

Web interface URL:

```
http://monitoring01.home.lab:9090
```

This interface is used to verify monitoring targets and execute **PromQL queries**.

![alt text](../../screenshots/monitoring/prometheus-web-interface.png)
---

# Scrape Configuration

Prometheus collects metrics by periodically scraping exporter endpoints.

The configuration is defined in:

```
/etc/prometheus/prometheus.yml
```

Example scrape configuration:

```yaml
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]

  - job_name: "dns1_node_exporter"
    static_configs:
      - targets: ["dns1.home.lab:9100"]
```

Current monitored targets include:

| Target | Description |
|---|---|
| localhost:9090 | Prometheus internal metrics |
| localhost:9100 | monitoring01 node exporter |
| dns1.home.lab:9100 | DNS server node exporter |

📸 Screenshot 
![alt text](../../screenshots/monitoring/prometheus-config.png)

---

# Metrics Collection Model

Prometheus uses a **pull-based monitoring model**.

Metrics flow through the monitoring system as follows:

```
Node Exporter on monitored host
        │
        │ HTTP endpoint :9100/metrics
        ▼
Prometheus Server
        │
        │ time-series storage
        ▼
Grafana Dashboards
```

Prometheus periodically requests metrics from exporters and stores the results in its internal database.

---

# Target Verification

Prometheus targets can be validated using the query:

```
up
```

This query returns the status of each monitored target.

Expected results:

| Target | Status |
|---|---|
| localhost:9090 | UP |
| localhost:9100 | UP |
| dns1.home.lab:9100 | UP |

If a target becomes unreachable, its status will change to **DOWN**.

📸 Screenshot location  
![alt text](../../screenshots/monitoring/prometheus-target.png)

---

# Operational Use

Prometheus provides critical infrastructure visibility.

Typical operational use cases include:

- verifying exporter health
- confirming host availability
- checking resource utilization trends
- supporting dashboard visualization
- enabling alert rule evaluation

Prometheus therefore serves as the **core monitoring data source** of the platform.

---

# Current Deployment Status

| Component | Status |
|---|---|
| Prometheus Service | Running |
| Port 9090 | Listening |
| Local Node Exporter | Operational |
| Remote Node Exporter | Operational |
| Monitoring Targets | Verified |

Prometheus is actively collecting metrics from infrastructure systems.

---

# Related Documentation

Additional monitoring documentation:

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
| node-exporter.md | Linux metrics exporter configuration |
| grafana.md | Dashboard and visualization platform |

Architecture documentation:

```
architecture/observability-architecture.md
```

---

# Summary

Prometheus is deployed on **monitoring01** as the central metrics collection service for the Linux Production Infrastructure Platform.

It scrapes metrics from monitored hosts using exporters, stores time-series data, and provides the query backend used by Grafana dashboards.

This deployment establishes the **metrics monitoring foundation** of the infrastructure observability platform.
