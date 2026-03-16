# Linux Production Infrastructure Platform

Production-style Linux infrastructure environment built in a homelab to simulate real operational systems used by infrastructure and DevOps teams.

This project demonstrates **Linux system administration, infrastructure architecture, monitoring, logging, load balancing, and troubleshooting workflows** within a virtualized environment.

The platform is designed to resemble a **small production environment** where services are monitored, logged, backed up, and maintained using operational procedures.

---


## Technology Stack

- Proxmox VE
- Linux (Debian / Ubuntu / Fedora / Almalinux)
- VyOS
- Prometheus
- Grafana
- Loki
- HAProxy / Nginx

---

# Project Objectives

The goal of this project is to demonstrate practical infrastructure engineering skills including:

- Linux server administration
- infrastructure architecture design
- system monitoring and observability
- centralized logging
- load-balanced services
- backup and recovery workflows
- incident investigation and troubleshooting

The platform also serves as a **hands-on environment for practicing real operational scenarios.**

---

# Infrastructure Overview

The infrastructure is hosted on a **Proxmox hypervisor** running on a physical server.

Multiple Linux virtual machines simulate typical production infrastructure services such as monitoring systems, web servers, logging infrastructure, and backup services.

The system is connected to an internal lab network behind a router and can be accessed from Linux workstations.

---

# Network Topology

The infrastructure uses a **two-router design** separating the ISP network from the internal lab network.
IMAGE HERE

---

# Infrastructure Components

## Hypervisor

**Proxmox VE**

Responsibilities:

- virtual machine management
- storage management
- virtual networking
- infrastructure hosting

---

## Router VM

**VyOS**

Responsibilities:

- internal routing
- firewall rules
- traffic control between services
- simulating enterprise network infrastructure

---

## Monitoring Server

Monitoring stack built using:

- Prometheus
- Grafana

Capabilities:

- system metrics collection
- infrastructure monitoring
- service health visualization

---

## Logging Server

Centralized logging platform using:

- Loki
- systemd journald integration

Capabilities:

- centralized log aggregation
- system troubleshooting
- service log analysis

---

## Load Balancer

Implemented with **HAProxy or Nginx**

Responsibilities:

- distributing traffic between web servers
- improving service availability
- demonstrating load balancing concepts

---

## Web Servers

Two Linux servers simulating application infrastructure.

Responsibilities:

- hosting web services
- responding to load-balanced requests
- generating logs and metrics

---

## Backup Server

Responsible for infrastructure backups.

Responsibilities:

- configuration backups
- VM snapshot backups
- backup validation and restoration testing

---

# Skills Demonstrated

This project demonstrates skills relevant to Linux infrastructure engineering.

## Linux System Administration

- systemd service management
- journald log analysis
- process monitoring
- filesystem management
- SSH administration

## Networking

- IP addressing and subnetting
- NAT configuration
- internal service networking
- router configuration

## Observability

- metrics monitoring with Prometheus
- dashboard visualization with Grafana
- centralized logging with Loki
## Infrastructure Design

- service segmentation
- load-balanced architecture
- monitoring integration
- backup design

---

## Troubleshooting

Operational troubleshooting scenarios include:

- service failure investigation
- resource exhaustion analysis
- network connectivity issues
- log-based root cause analysis

---

## Repository Structure
........


---

## Example Operational Scenarios

The platform is used to practice real-world operational workflows such as:

- investigating failed services
- analyzing system logs
- monitoring infrastructure health
- verifying network connectivity
- restoring backups

---

## Incident Documentation

The repository includes documented incident investigations demonstrating operational problem solving.

Each incident report contains:

- symptoms
- diagnostic commands
- root cause analysis
- resolution
- prevention strategies

Example incidents:

- disk space exhaustion
- service crash
- monitoring alert investigation
- network connectivity failure

---

## Automation

Automation tools and scripts are included for operational tasks such as:

- system checks
- service verification
- configuration management
- backup procedures

---

## Future Improvements

Planned improvements include:

- infrastructure automation using Ansible
- containerized services
- improved monitoring dashboards
- automated infrastructure provisioning
- disaster recovery testing

---

## Author

Michel Zogbelemou

Infrastructure Engineering Portfolio Project

---

## Portfolio Context

This project is part of a technical portfolio demonstrating readiness for roles such as:

- Linux System Administrator
- Infrastructure Engineer
- Junior DevOps Engineer

---

## Documentation

Detailed documentation for each component is available in the repository.

Sections include:

- architecture
- infrastructure configuration
- service deployment
- operational procedures
- incident investigations
