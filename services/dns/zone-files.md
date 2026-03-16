# DNS Zone Files

## Overview

This document describes the DNS zone configuration used by the **home.lab** infrastructure.

The DNS service is implemented with **BIND9** and provides:

- forward DNS resolution for internal hosts
- reverse DNS resolution for infrastructure IP addresses

These zone files define how systems in the `home.lab` environment are resolved by name and by IP address.

---

# Zone Definition

Zone declarations are configured in:

```conf
/etc/bind/named.conf.local
```

Configuration:

```conf
zone "home.lab" {
    type master;
    file "/etc/bind/db.home.lab";
    allow-update { none; };
};

zone "0.10.10.in-addr.arpa" {
    type master;
    file "/etc/bind/db.10.10.0";
    allow-update { none; };
};
```

## Purpose

- `home.lab` provides **forward lookups**
- `0.10.10.in-addr.arpa` provides **reverse lookups** for the `10.10.0.0/24` network



---

# Forward Zone File

File location:

```text
/etc/bind/db.home.lab
```

Configuration:

```dns
$TTL 604800
@   IN  SOA dns1.home.lab. michel.home.lab. (
        2026030701
        604800
        86400
        2419200
        604800 )

@               IN  NS  dns1.home.lab.

zob-ubuntu      IN  A   10.10.0.10
ubuntu-laptop   IN  A   10.10.0.11
dns1            IN  A   10.10.0.20
r610            IN  A   10.10.0.2
```

## Purpose

This zone maps internal hostnames to infrastructure IP addresses.

## Defined Records

| Hostname | Record Type | IP Address |
|---|---|---|
| `zob-ubuntu.home.lab` | A | `10.10.0.10` |
| `ubuntu-laptop.home.lab` | A | `10.10.0.11` |
| `dns1.home.lab` | A | `10.10.0.20` |
| `r610.home.lab` | A | `10.10.0.2` |

📷 **Screenshot**

![alt text](../../screenshot/dns/f-zone.png)

---

# Reverse Zone File

File location:

```text
/etc/bind/db.10.10.0
```

Configuration:

```dns
$TTL 604800
@   IN  SOA dns1.home.lab. michel.home.lab. (
        1
        604800
        86400
        2419200
        604800 )

@   IN  NS  dns1.home.lab.

10  IN  PTR zob-ubuntu.home.lab.
11  IN  PTR ubuntu-laptop.home.lab.
2   IN  PTR r610.home.lab.
```

## Purpose

This zone maps infrastructure IP addresses back to hostnames.

## Defined Records

| IP Address | PTR Record |
|---|---|
| `10.10.0.10` | `zob-ubuntu.home.lab.` |
| `10.10.0.11` | `ubuntu-laptop.home.lab.` |
| `10.10.0.2` | `r610.home.lab.` |

📷 **Screenshot**

![alt text](../../screenshot/dns/reverse-zone.png)


---

# Record Design Notes

## SOA Record

The SOA record defines the primary authoritative server and administrative contact for the zone.

Example:

- primary name server: `dns1.home.lab.`
- administrative mailbox: `michel.home.lab.`

## NS Record

The NS record identifies the authoritative DNS server for the zone:

```dns
@   IN  NS  dns1.home.lab.
```

## A Records

A records map hostnames to IPv4 addresses and allow systems to be reached by name instead of by raw IP.

## PTR Records

PTR records support reverse DNS and are useful for:

- diagnostics
- logging clarity
- infrastructure verification
- service identification

---

# Operational Use

These zone files allow the infrastructure to resolve hosts such as:

```text
zob-ubuntu.home.lab
r610.home.lab
dns1.home.lab
```

They also allow reverse resolution from IP addresses such as:

```text
10.10.0.10
10.10.0.2
```

This makes the DNS server a core service for internal infrastructure communication.



# Summary

The DNS zone configuration for the **home.lab** environment consists of:

- a forward zone for hostname-to-IP resolution
- a reverse zone for IP-to-hostname resolution
- static infrastructure records for core systems

These files define the authoritative internal naming structure used by the lab environment.