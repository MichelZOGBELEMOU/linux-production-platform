# DNS Service — home.lab Infrastructure

## Overview

This document describes the deployment of the internal DNS service used in the **home.lab infrastructure environment**.

The DNS server provides centralized name resolution for infrastructure hosts and enables both **forward and reverse DNS lookups** across the internal network.

The service is implemented using **BIND9** running on a **Debian virtual machine** hosted on the Proxmox hypervisor.

This DNS server acts as the authoritative name resolution service for the `home.lab` domain and also provides recursive resolution for external domains.

---

# DNS Server Installation

The DNS service was installed using Debian package management.

```
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

After installation, the BIND service is automatically enabled.

Verify the service status:

```
systemctl status bind9
```

📷 **Screenshot**


![alt text](../../screenshot/dns/bind-runing.png)


---

# DNS Zone Configuration

The DNS zones are defined in:

```
/etc/bind/named.conf.local
```

Configured zones:

```
home.lab
0.10.10.in-addr.arpa
```

These zones provide:

- forward hostname resolution
- reverse IP resolution

📷 **Screenshot**


![alt text](../../screenshot/dns/zone-configuration.png)
---

# Infrastructure Host Records

The DNS server maintains records for infrastructure hosts.

| Hostname | IP Address |
|---|---|
| dns1.home.lab | 10.10.0.20 |
| zob-ubuntu.home.lab | 10.10.0.10 |
| ubuntu-laptop.home.lab | 10.10.0.11 |
| r610.home.lab | 10.10.0.2 |

This enables systems to communicate using **stable hostnames rather than IP addresses**.

---

# DNS Integration with the Network

The router DHCP service distributes the DNS server address to clients.

Clients therefore automatically receive:

```
DNS Server → 10.10.0.20
```

This ensures that all systems within the network use the infrastructure DNS server.

---

# Operational Testing

After configuration, the DNS server was verified using the `dig` utility.

Example forward lookup:

```
dig @10.10.0.20 zob-ubuntu.home.lab
```

Example reverse lookup:

```
dig @10.10.0.20 -x 10.10.0.2
```

Example recursive lookup:

```
dig @10.10.0.20 google.com
```

These tests confirm that the DNS server successfully resolves:

- internal hostnames
- internal reverse lookups
- external domains

📷 **Screenshots**


![alt text](../../screenshot/dns/bind-test1.png)

![alt text](../../screenshot/dns/bind-test2.png)
---

# System Time Configuration

The server timezone was configured to match the local infrastructure environment.

```
timedatectl set-timezone Asia/Seoul
```

Verification:

```
timedatectl
```

Accurate system time is important for infrastructure services such as logging, monitoring, and authentication.

📷 **Screenshot**

![alt text](../../screenshot/dns/time-zone.png)


---

# Secure Remote Administration

Remote administration of the DNS server is performed through SSH.

Security improvements were applied to the SSH configuration:

```
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
MaxAuthTries 3
```

These settings enforce secure key-based authentication and limit brute-force attempts.

📷 **Screenshot**

![alt text](../../screenshot/dns/ssh-security.png)

---

# Operational Result

The DNS infrastructure now provides:

- centralized hostname resolution
- reverse DNS resolution
- recursive internet DNS
- DHCP DNS integration
- secure remote administration

The DNS server functions as a **core infrastructure service** supporting all systems in the **Linux Production Infrastructure Platform**.

---

# Related Documentation

Additional technical details are documented separately:

```
services/dns/
├── README.md
├── zone-files.md
```

| File | Description |
|---|---|
| zone-files.md | Forward and reverse DNS zone configuration |

