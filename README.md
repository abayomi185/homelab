# Yomi's Homelab (YHL)

Stable context for the homelab: what exists, where it is, how it connects, and
why. Configuration lives in the repos below and is the source of truth; these
docs don't repeat it.

## Index

| Document | Purpose |
| --- | --- |
| [NETWORKING.md](./NETWORKING.md) | Segments, physical topology, network devices |
| [POWER.md](./POWER.md) | Power |
| [devices/](./devices/) | Per-device notes (YHLD-*) |
| [racks/](./racks/) | Rack notes (YHLR-*) |

## Architecture

- **Rack**: `YHLR-SVRK1`.
- **Hypervisors**: `YHLD-SERV1` (`yhld-serv1`, NixOS + Incus, also the NAS) and `YHLD-SERV2` (`pve-firewall`, standalone Proxmox host for the firewall, Home Assistant and `knode4`).
- **Firewall**: `YHLD-FRWL1`, NixOS VM on `YHLD-SERV2`. Router, DHCP, DNS, WireGuard, UniFi controller. Replaced OPNsense.
- **Cluster**: k3s on `knode1`–`knode4`; `knode1` is the server/init node.
- **VPS**: `YHLD-VPSR1`, off-site. WireGuard hub and public k3s ingress.
- **Audio**: `sonamesh` VM on `YHLD-SERV1` with the `YHLD-AUIF1` interface.
- **Storage**: `network-share` on `YHLD-SERV1` (Samba, NFS, FTP, Time Machine).

## Repositories

| Repo | Purpose |
| --- | --- |
| [`nix-dotfiles`](https://github.com/abayomi185/nix-dotfiles) | NixOS/nix-darwin/LXC/firewall config. Source of truth for network config |
| [`home-ops`](https://github.com/abayomi185/home-ops) | Flux CD Kubernetes manifests |
| `nix-secrets` (private) | SOPS/age secrets for the above |

## Naming

- **YHLR** rack, **YHLD** device. Suffix = 4-char device type + sequence, e.g. `FRWL1`, `AUIF1`. Use the generic type, not the product name, except in special cases.
- Kubernetes nodes: `knodeN`. Internal domain: `*.internal.yomitosh.media`.
- **YHLP** storage pool, lowercase since it's a ZFS name: `yhlp-` + 4-char role + sequence, e.g. `yhlp-gues1` (Incus guest disks on YHLD-SERV1). Name pools by role, not by disk: they outlive the drives (`zpool replace`, moving to another disk). Older filesystems keep their `mo*` labels (`mofp0`, `mospeed`, …).
- Retired devices keep their doc with `status: decommissioned` in frontmatter.

## Editorial Rules

- Record stable facts config can't hold: hardware, physical location and cabling, roles, why things are set up as they are.
- Don't copy config (IPs, DHCP ranges, reservations, interface names, ports). Link to it.
- Never commit unencrypted secrets.
