---
device_name: YHLD-SERV1
human_name: YHLD Server 1
location: [[../../racks/YHLR-SVRK1.md]]
subnet: ["10.1.5.0/24", "10.0.7.0/24"]
tags: ["server", "hypervisor", "proxmox", "amd-epyc"]
---

# YHLD Server 1

## Hardware

| /    |                                 |
| ---- | ------------------------------- |
| CPU  | AMD EPYC 7532 (1.50 GHz – 3.31 GHz) |
| Board | Supermicro H11SSL-i (no onboard SAS controller; SATA only) |
| NIC  | Intel 82599ES (X520) 2× 10G SFP+: one to SWCH2, one free |
| HBA  | Dell H200E, flashed to LSI 9200-8e P20 IT; 2× SFF-8088 |
| Chassis | Sliger CX4150a (4U, 15" deep) |
| Role | Proxmox VE hypervisor           |
| BMC  | [[../YHLD-IPMI1.md\|YHLD-IPMI1]] |

## Network

| Name | Address | Source |
| ---- | ------- | ------ |
| `pve.internal.yomitosh.media` | `10.1.5.12` | Firewall static DNS |

## CPU Tuning

| Setting | Value |
| ------- | ----- |
| Governor target | `powersave` |
| Energy performance preference target | `power` |
| Available governors | `conservative`, `ondemand`, `userspace`, `powersave`, `performance`, `schedutil` |
| Boost | Supported but inactive |

Applied at boot via crontab `@reboot` entries (see Notes below).

## Virtual Machines

| VMID | VM | Role | Management | Cluster | Config |
| ---- | -- | ---- | ---------- | ------- | ------ |
| 701 | `knode1` | k3s server / init | `10.1.5.71` | `10.0.7.41` | [`hosts/knode/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) |
| 702 | `knode2` | k3s agent | `10.1.5.72` | `10.0.7.42` | [`hosts/knode/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) |
| 703 | `knode3` | k3s agent | `10.1.5.73` | `10.0.7.43` | [`hosts/knode/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) |
| 150 | `PBS` | Proxmox Backup Server | | | |
| 191 | `gpu-powersave` | GPU power saving | | | |
| 301 | `sonamesh` | SonaMesh audio; USB passthrough of [[../YHLD-AUIF1.md\|YHLD-AUIF1]] | | | [`hosts/sonamesh/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/sonamesh) |
| 302 | `video-recorder` | MediaMTX camera recorder | `10.1.5.105` | | [`hosts/video-recorder/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/video-recorder) |

Stopped / occasional: 101 `Windows`, 102 `HiveOS-NVI`, 103 `HiveOS-CPU`, 106 `Kali`,
107 `zorin-desktop`, 109 `Ubuntu-desktop`, 112 `ros-vm`.

The `firewall` and `knode4` VMs run on [[../YHLD-SERV2/YHLD-SERV2.md|YHLD-SERV2]] (`pve-firewall`).

## LXC Containers

| CTID | Hostname | Role | Privileged | Cluster | Config |
| ---- | -------- | ---- | ---------- | ------- | ------ |
| 202 | `network-share` | NAS (NFS/SMB/FTP), Time Machine, k8s NFS | Yes | `10.0.7.202` | [`hosts/lxc/network-share/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/lxc/network-share) |
| 250 | `machine-learning` | GPU compute / llama-server | No | `10.0.7.250` | [`hosts/lxc/machine-learning/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/lxc/machine-learning) |
| 290 | `testbench` | Ubuntu test container | No | | |
| 602 | `mysterium-node` | Mysterium node | No | | |

Stopped / occasional: 211 `ros-docker`, 601 `render-farm`.

`machine-learning.internal.yomitosh.media` has a NixOS config and Home Manager config, but its
`nixosConfigurations` flake entry is currently commented out because the NVIDIA
driver-in-LXC path is not working yet.

## Notes

```sh
# To see CPU frequency information on Linux:
cpupower frequency-info
```

Crontab has been set up as follows:

```sh
# Set CPU governor to powersave on reboot
@reboot cpupower frequency-set -g powersave
# Set energy performance preference (AMD pstate) to "power" on reboot
@reboot /bin/bash -c 'echo "power" | tee /sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference'
```

To check energy performance preference options:

```sh
cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_available_preferences
```

## Operations

- [Temporary root SSH access](./TEMPORARY-ROOT-SSH.md)
- [Migration to NixOS + Incus](./MIGRATION-INCUS.md) (planned)
