---
device_name: YHLR-SVRK1
human_name: YHLR Server Rack 1
tags: ["server-rack", "YHLR", "rack"]
---

# YHLR Server Rack 1

| Device | Role | Stable network facts |
| ------ | ---- | -------------------- |
| [[../devices/YHLD-SERV1/YHLD-SERV1.md\|YHLD-SERV1]] | NixOS + Incus hypervisor, NAS | hostname `yhld-serv1` |
| [[../devices/YHLD-SERV2/YHLD-SERV2.md\|YHLD-SERV2]] | Proxmox host for firewall VM | hostname `pve-firewall`; OOB `10.1.99.2` |
| [[../devices/YHLD-FRWL1.md\|YHLD-FRWL1]] | Firewall VM on Proxmox | hostname `firewall`; LAN gateways + WireGuard |
| [[../devices/YHLD-SWCH2/YHLD-SWCH2.md\|YHLD-SWCH2]] | Core switch (UniFi) | hostname `yhld-swch2` |
| [[../devices/YHLD-ACPT2/YHLD-ACPT2.md\|YHLD-ACPT2]] | WiFi access point (UniFi) | hostname `yhld-acpt2`; PoE from SWCH2 |
| [[../devices/YHLD-MSDO1.md\|YHLD-MSDO1]] | Mac Studio workstation | flake `Mac-Studio` |
| [[../devices/YHLD-GMBX1.md\|YHLD-GMBX1]] | Gaming PC | FQDN `GameBox.internal.yomitosh.media` |
| [[../devices/YHLD-IPMI1.md\|YHLD-IPMI1]] | BMC for SERV1 | FQDN `supermicro-ipmi.internal.yomitosh.media` |
| [[../devices/YHLD-3DPR2.md\|YHLD-3DPR2]] | Bambu Lab X2D 3D printer | hostname `x2d` |
| [[../devices/YHLD-SLZB1.md\|YHLD-SLZB1]] | Zigbee coordinator | hostname `SLZB-MR2` |

## Space

StarTech 4POSTRACK12U open frame (12U, 4-post), set to its shortest depth
(~22"/560mm mounting depth).

| Units | Occupant |
| ----- | -------- |
| 4U | [[../devices/YHLD-SERV1/YHLD-SERV1.md\|YHLD-SERV1]] |
| 2U | [[../devices/YHLD-SERV1/JBOD.md\|JBOD]], eight SAS drives cabled to YHLD-SERV1 |
| 3U | [[../devices/YHLD-MSDO1.md\|YHLD-MSDO1]] + [[../devices/YHLD-GMBX1.md\|YHLD-GMBX1]] |
| 1U | Firewall ([[../devices/YHLD-SERV2/YHLD-SERV2.md\|YHLD-SERV2]]), with the patch keystones in its 3D-printed rack ears |
| 1U | [[../devices/YHLD-SWCH2/YHLD-SWCH2.md\|YHLD-SWCH2]] |
| 1U | Audio interface ([[../devices/YHLD-AUIF1.md\|YHLD-AUIF1]]) |
