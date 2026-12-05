# Migration: Proxmox VE → NixOS + Incus (remaining work)

[[./YHLD-SERV1.md|YHLD-SERV1]] runs NixOS 26.11 with Incus since the cutover on 2026-12-04 (config: nix-dotfiles `hosts/yhld-serv1/`). How the install and cutover went is in homelab PR #8 and the git history. It boots from the Kingston since 2026-12-05. Left: cleanup and knode6 (phase 7).

While SERV1 is down the k3s API is down (knode1 is the only server); knode4 on SERV2 keeps running and its NFS mounts stall.

## Kingston copy

What's kept from the old Proxmox install (wiped when the host moved onto the Kingston) is in `/mnt/mofp0/backups/pve-kingston-2026-12-04/` (191 G, checksums verified):

- one `<lv>.raw.zst` + `<lv>.sha256` per LV: PVE `root`, guests 101, 106, 107, 109, 211, 290 (testbench), 601, 602 (mysterium-node), and the templates 299 and 4000
- `partition-table.sfdisk`, `lvm-pve.vgcfg`, `esp.img.zst`: the Kingston's layout
- `pve-config.db`: Proxmox's config database (guest configs, storage, jobs)

Restore one with `zstd -dc <lv>.raw.zst > <target>`. Import one into an Incus instance: decompress it to a file, then `yhld-serv1-import-disk /path/to/file <name>`.

Not copied: knode1-3, sonamesh, video-recorder (live on Incus), 202 network-share (retired), PBS, 191, 102, 103 (dropped). Outside the Kingston: PBS's disk (`/mnt/mofp0/images/150/`), 112's disk (`/mnt/mofp0/images/112/`), CT 250's rootfs (`/mnt/mospeed/images/250/`).

CT 602 mysterium-node: later. Its credentials are in `vm-602-disk-0.raw.zst`; it is declared in `instances.nix` if it should run again.

## 5. Cleanup

- Free the SN5100 for the NVMe pool (homelab#7): `blkdiscard -f /dev/disk/by-id/nvme-WD_Blue_SN5100_2TB_254578801216`.
- Remove PBS from SERV2's storage; delete PBS's disk.
- D1: close PR #60's `pve` half.

## 7. knode6 (later)

Needs nix-dotfiles #37 merged (knode6 config, DHCP reservation `10.1.5.76`; deploy the firewall after it), knode6 declared in `instances.nix` (MAC `bc:24:11:76:ba:30`, `eth1` on `vmbr2`, GPU `0000:81:00.0`), the home-ops LLM/ComfyUI deployments on the `gpu` RuntimeClass, and D14. Fresh install:

```bash
curl -Lo /root/nixos-minimal.iso https://channels.nixos.org/nixos-26.11/latest-nixos-minimal-x86_64-linux.iso
yhld-serv1-instances apply knode6
incus config device add knode6 installer disk source=/root/nixos-minimal.iso boot.priority=10
incus start knode6 && incus console knode6 --type=vga   # `passwd` for the installer's root
```

From the Mac: install `.#knode6` to `root@10.1.5.76` and copy its SOPS key (`hosts/knode/README.md`). Then `incus config device remove knode6 installer`, and point the `llm`/`comfyui` services at the knode6 pods (home-ops). Check `kubectl get node knode6`, `incus exec knode6 -- nvidia-smi` (3090, 100 W cap), `curl -sI https://llm.local.yomitosh.media https://comfyui.local.yomitosh.media`.

CT 250's historic data: read its rootfs with `mount -o ro,loop,noload /mnt/mospeed/images/250/vm-250-disk-0.raw` and copy what's wanted; owners inside are PVE-shifted (+100000, except uid 1001 and gid 100).

## Open decisions

- D1 PR #60 (terranix Proxmox): close its `pve` half? Instances are now `yhld-serv1-instances`.
- D4 `vmbr1/3/4/5` are not in the config; only the kept legacy images (101, 107, 112) used them. Add back if one of those runs again.
- D7 Backups of `mofp0` (btrfs `single`): restic target, before or after RAIDZ2 (homelab#7) and the JBOD? k3s etcd snapshots to NFS?
- D8 Alerts (smartd, ZFS, scrubs, failed units): nix-dotfiles #70.
- D11 `incus-lts` (running) or `incus`?
- D12 Builder: `ml` is gone; builds run on yhld-serv1. Later: the `builder` VM from #37?
- D14 knode6: `/exports` shared from the host (as in CT 250) or NFS from `network-share`? RAM?
