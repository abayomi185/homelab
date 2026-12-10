---
device_name: YHLD-BTPX1
human_name: YHLD Bluetooth Proxy 1
location: studio
subnet: ["10.1.50.0/24"]
tags: ["iot", "esphome", "bluetooth"]
---

# YHLD Bluetooth Proxy 1

## Hardware

ESP32-S3 SuperMini (ESP32-S3FH4R2: 4 MB flash, 2 MB PSRAM). Powered from the
Godox LE300Bi's USB-A port.

## Network

| / | Value |
| --- | --- |
| Hostname | `studio-ble-proxy` |
| Segment | IoT / VLAN 50 |
| Subnet | `10.1.50.0/24` |

## Notes

ESPHome active Bluetooth proxy for Home Assistant. Lets the `godox_mesh`
integration drive the studio Godox LE300Bi (`light.studio_light`) over
Bluetooth Mesh. Config lives in the ESPHome dashboard on Home Assistant.
