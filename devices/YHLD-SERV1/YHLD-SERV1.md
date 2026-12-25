---
device_name: YHLD-SERV1
human_name: YHLD Server 1
location: [[../../racks/YHLR-SVRK1.md]]
subnet: ["10.1.5.0/24", "10.0.7.0/24"]
tags: ["server", "hypervisor", "nixos", "incus", "nas", "amd-epyc"]
---

# YHLD Server 1

## Hardware

| /    |                                 |
| ---- | ------------------------------- |
| CPU  | AMD EPYC 7532 (1.50 GHz – 3.31 GHz) |
| Board | Supermicro H11SSL-i (no onboard SAS controller; SATA only) |
| NIC  | Intel 82599ES (X520) 2× 10G SFP+: one to SWCH2, one free |
| HBA  | Dell H200E, flashed to LSI 9200-8e P20 IT; 2× SFF-8088 |
| GPU  | RTX 3090, on `vfio-pci` for a later VM (knode6) |
| Boot | Kingston A2000 1 TB NVMe. The WD Blue SN5100 2 TB on the M.2 carrier is free for the NVMe pool (homelab#7) |
| Chassis | Sliger CX4150a (4U, 15" deep) |
| Role | NixOS + Incus hypervisor, NAS |
| BMC  | [[../YHLD-IPMI1.md\|YHLD-IPMI1]] |

Config: nix-dotfiles [`hosts/yhld-serv1/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/yhld-serv1). Incus UI: `https://10.1.5.12:8443`.

## Network

| Name | Address | Source |
| ---- | ------- | ------ |
| `yhld-serv1.internal.yomitosh.media`, `pve.internal.yomitosh.media` | `10.1.5.12` | Firewall static DNS |
| `network-share.internal.yomitosh.media` (NAS) | `10.1.5.124` | Firewall static DNS |
| `network-share.cluster.internal.yomitosh.media` (NAS, k8s NFS) | `10.0.7.202` | |

Bridges: `vmbr0` (LAN, X520 port 2), `vmbr2` (k8s cluster, `10.0.7.1`).

## Storage

| Name | Use |
| ---- | --- |
| `yhlp-gues1` | ZFS pool on the boot disk: Incus guest disks |
| `mofp0` | btrfs: NAS data, Time Machine, k8s NFS |
| `mospeed`, `mopower`, `mocrucial` | ext4 data disks; `mocrucial` holds the weekly Incus exports |

The external 2U JBOD holds eight 4 TB SAS drives. See the [[JBOD.md|drive and bay map]] for serial numbers, HBA lanes and SMART results.

The NAS (NFS, SMB/Time Machine, FTP) runs on the host.

## CPU Tuning

| Setting | Value |
| ------- | ----- |
| Governor | `powersave` |
| Energy performance preference | `balance_power` |
| Boost | Supported but inactive |

Applied at boot by `cpu-tuning.service`. Check with `cpupower frequency-info` and `cat /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_available_preferences`.

## Guests (Incus)

| Name | Role | Management | Cluster | Config |
| ---- | ---- | ---------- | ------- | ------ |
| `knode1` | k3s server / init | `10.1.5.71` | `10.0.7.41` | [`hosts/knode/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) |
| `knode2` | k3s agent | `10.1.5.72` | `10.0.7.42` | [`hosts/knode/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) |
| `knode3` | k3s agent | `10.1.5.73` | `10.0.7.43` | [`hosts/knode/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/knode) |
| `mysterium-node` | Mysterium VPN node (container) | DHCP | | [`hosts/yhld-serv1/instances.nix`](https://github.com/abayomi185/nix-dotfiles/blob/main/hosts/yhld-serv1/instances.nix) |
| `sonamesh` | SonaMesh audio; USB controller passthrough for [[../YHLD-AUIF1.md\|YHLD-AUIF1]] | DHCP | | [`hosts/sonamesh/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/sonamesh) |
| `video-recorder` | MediaMTX camera recorder | `10.1.5.105` | | [`hosts/video-recorder/`](https://github.com/abayomi185/nix-dotfiles/tree/main/hosts/video-recorder) |

Kept as disk images, not running: see [[./MIGRATION-INCUS.md\|the migration doc]].

The `firewall` and `knode4` VMs run on [[../YHLD-SERV2/YHLD-SERV2.md|YHLD-SERV2]] (`pve-firewall`).

## Operations

- [Migration to NixOS + Incus](./MIGRATION-INCUS.md): remaining work (cleanup, knode6)
