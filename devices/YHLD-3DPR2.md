---
device_name: YHLD-3DPR2
human_name: YHLD 3D Printer 2
location: [[../racks/YHLR-SVRK1.md]]
subnet: ["10.1.50.0/24"]
tags: ["iot", "printer", "3d-printer"]
---

# YHLD 3D Printer 2

## Hardware

| / | Value |
| --- | --- |
| Model | Bambu Lab X2D |

## Network

| / | Value |
| --- | --- |
| Hostname | `x2d` |
| Segment | IoT / VLAN 50 |
| Subnet | `10.1.50.0/24` |
| Static reservation | `10.1.50.114` / `80:9d:65:5e:3a:34` |

## Print management

[Bambuddy](https://bambubuddy.local.yomitosh.media/) manages this printer as
`X2D-Mark-I` (printer ID `1`). Check the live AMS slots and nozzle sizes
before selecting a slicing profile. Confirm the build plate is empty before
clearing the previous job.

See the [home-ops guide](https://github.com/abayomi185/home-ops/blob/main/apps/production/maker/bambubuddy/README.md)
for the slicer, queue API and virtual printer setup.
