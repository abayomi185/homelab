---
device_name: YHLD-ACPT2
human_name: YHLD UniFi Access Point 2
location: [[../../racks/YHLR-SVRK1.md]]
subnet: ["10.1.5.0/24", "10.1.10.0/24", "10.1.50.0/24"]
tags: ["ap", "access-point", "networking", "wifi", "unifi"]
---

# YHLD UniFi Access Point 2

Managed by the UniFi controller on [[../YHLD-FRWL1.md|YHLD-FRWL1]]; management
on Infra VLAN as `yhld-acpt2`. Powered by PoE from YHLD-SWCH2 port 21.

## Hardware

| / | |
| --- | --- |
| Model | UniFi U6 Lite |
| MAC | `d0:21:f9:b1:8e:74` |

## Wireless Networks

| SSID | Band | Segment |
| --- | --- | --- |
| `Airport` | 2.4 and 5 GHz | Main (VLAN 10) |
| `Airport_IOT` | 2.4 GHz | IoT (VLAN 50) |

Neither SSID uses the captive portal. The Guest network (VLAN 20) has no
assigned SSID. Verified against UniFi on 20 December 2026.
