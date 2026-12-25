---
device_name: YHLD-WRPT1
human_name: YHLD Travel Router 1
location: mobile
subnet: ["172.31.250.0/24", "10.13.13.20/32"]
tags: ["wifi", "travel-router", "wireguard", "raspberry-pi", "nixos"]
---

# YHLD Travel Router 1

Portable travel router (GL.iNet style). Joins hotel/cafe WiFi or ethernet,
runs its own AP, and tunnels AP clients to [[./YHLD-VPSR1.md|YHLD-VPSR1]].

## Hardware

| / | Value |
| --- | --- |
| Host hardware | Raspberry Pi 4B |
| AP radio | Onboard CYW43455 (`brcmfmac`) |
| Uplink radio | ALFA AWUS036ACS (RTL8811AU, `rtw88_8821au`, USB 2.0 port) |
| Storage | SD card, 16 GB+ |

## Network

| / | Value |
| --- | --- |
| Hostname | `travel-router` (on the AP), `travel-router.local`, `travel-router.internal.yomitosh.media` (on the AP and home DHCP) |
| Uplinks | `wlan-up` (Alfa) or `eth0`, NetworkManager, random MAC per network |
| AP | `wlan-ap`, SSID `Airport-Travel`, 5 GHz ch 36, `172.31.250.1/24` |
| AP DHCP | `172.31.250.10`–`172.31.250.200` |
| WireGuard | `10.13.13.20`, peer `travel-router` on the VPSR1 hub |
| UI | Cockpit, `https://travel-router`, user `yomi` |

VPN profiles (one at a time, switched in Cockpit):

- `wg-split` "VPN: home only" (default): `10.13.13.0/24` via the hub.
- `wg-full` "VPN: everything": all traffic via the hub, hub-only DNS, kill
  switch until `wg-split` is brought up.

AP passphrase and Cockpit password: sops, `hosts/travel-router/secrets.enc.yaml`.

## Configuration Management

NixOS flake: `travel-router`; host directory:
[`hosts/travel-router/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/travel-router)
(README covers use, image build and first boot).

```bash
nixos-rebuild switch --flake .#travel-router --target-host root@<ip>
```

`<ip>`: `travel-router.internal.yomitosh.media` at home (native/Main VLAN,
not IoT), `172.31.250.1` on the AP, or `10.13.13.20` via the tunnel.
