# Migration: Proxmox VE → NixOS + Incus (remaining work)

[[./YHLD-SERV1.md|YHLD-SERV1]] runs NixOS 26.11 with Incus since the cutover on 2026-12-04 (config: nix-dotfiles `hosts/yhld-serv1/`). How the install and cutover went is in homelab PR #8 and the git history. Left: cleanup, moving the host onto the Kingston (phase 6) and knode6 (phase 7).

While SERV1 is down the k3s API is down (knode1 is the only server); knode4 on SERV2 keeps running and its NFS mounts stall.

## Kingston copy

The old Proxmox install is still on the Kingston, untouched, and what's kept from it is copied to `/mnt/mofp0/backups/pve-kingston-2026-12-04/` (191 G, checksums verified):

- one `<lv>.raw.zst` + `<lv>.sha256` per LV: PVE `root`, guests 101, 106, 107, 109, 211, 290 (testbench), 601, 602 (mysterium-node), and the templates 299 and 4000
- `partition-table.sfdisk`, `lvm-pve.vgcfg`, `esp.img.zst`: the Kingston's layout
- `pve-config.db`: Proxmox's config database (guest configs, storage, jobs)

Restore one with `zstd -dc <lv>.raw.zst > <target>`. Import one into an Incus instance: decompress it to a file, then `yhld-serv1-import-disk /path/to/file <name>`.

Not copied: knode1-3, sonamesh, video-recorder (live on Incus), 202 network-share (retired), PBS, 191, 102, 103 (dropped). Outside the Kingston: PBS's disk (`/mnt/mofp0/images/150/`), 112's disk (`/mnt/mofp0/images/112/`), CT 250's rootfs (`/mnt/mospeed/images/250/`).

CT 602 mysterium-node: later. Its credentials are in `vm-602-disk-0.raw.zst`; it is declared in `instances.nix` if it should run again.

## Rollback (until phase 6)

1. On yhld-serv1:
   ```bash
   for i in $(incus list -c n -f csv); do incus config set $i boot.autostart false; done
   incus stop --all
   efibootmgr -o 0005,<SN5100 entry>,…   # PVE (Kingston ESP d523c389) first
   poweroff
   ```
   If yhld-serv1 doesn't boot: F11 → the Kingston's `UEFI OS`, then `efibootmgr -o 0005,…` on PVE.
2. On PVE, start the guests by hand. Their disks are as of cutover: k3s state and recordings made since are lost (keep k3s state with `k3s etcd-snapshot save` on yhld-serv1's knode1 to NFS first, then `k3s server --cluster-reset --cluster-reset-restore-path=<file>` on PVE's knode1). Data on the data disks is shared and stays current.

yhld-serv1 never exports `yhlp-gues1`, so PVE won't import it. If it ever does: `zpool export yhlp-gues1` on PVE, `zpool import -f yhlp-gues1` on yhld-serv1.

## 5. Cleanup

- Before phase 6: a few stable days on yhld-serv1.
- Remove PBS from SERV2's storage; delete PBS's disk.
- D1: close PR #60's `pve` half.

## 6. Moving to the Kingston

Clones the host onto the Kingston offline, then frees the SN5100 for the NVMe pool on the carrier (homelab#7). The layout is 889 G, so the Kingston (931 G) takes the same partitions. Down: the host, the NAS, every guest and the k3s API, about an hour.

Boot `livecd.iso` (on the Mac in `~/Downloads`; else build `hosts/livecd` on yhld-serv1) through the IPMI's HTML5 console: iKVM → Virtual Media, pick the ISO; F11 → the virtual CD's `UEFI` entry. The BMC's own SMB mount doesn't work with this NAS. Keep the console open until the end. Check the by-id names with `ls /dev/disk/by-id`. Then, as root:

```bash
set -euo pipefail
S=/dev/disk/by-id/nvme-WD_Blue_SN5100_2TB_254578801216
K=/dev/disk/by-id/nvme-KINGSTON_SA2000M81000G_50026B7685016BB8

# The livecd auto-activates the Kingston's Proxmox LVM: release it.
vgchange -an pve || true
[ -z "$(find /sys/block/$(basename "$(readlink -f $K)")/ -mindepth 2 -path "*/holders/*")" ]  # nothing holds it
[ "$(blockdev --getss $S)" = "$(blockdev --getss $K)" ]                  # same sector size

# The SN5100's table, to undo the zap at the end: copy it to the Mac now.
sgdisk --backup=/root/sn5100.gpt $S

wipefs -a $K-part* || true
sgdisk --zap-all $K
sgdisk --replicate=$K $S   # "secondary header beyond the disk's limits" is expected
sgdisk -e $K               # move the backup header to the Kingston's end
partprobe $K && udevadm settle
lsblk -bno SIZE,PARTLABEL $S $K                    # same three partitions on both

for p in 1 2 3; do dd if=$S-part$p of=$K-part$p bs=16M conv=fsync status=progress; done
for p in 1 2 3; do cmp $S-part$p $K-part$p; done   # ~45 min for all three

sgdisk --zap-all $S   # names and pool must exist once at boot
```

The partition GUIDs are copied too, so the firmware's existing `UEFI OS` entry for the SN5100's ESP now finds the Kingston's. Unmount the virtual media, reboot into it. Check `findmnt / /boot`, `zpool status yhlp-gues1`, `sudo yhld-serv1-check`.

If the Kingston doesn't boot: livecd again, `sgdisk --load-backup=sn5100.gpt $S`, boot the SN5100.

Afterwards, in nix-dotfiles: point `disko-config.nix` at the Kingston, drop the LVM half of `storage-base.nix` and the Kingston section of `check.nix`. Before the SN5100 joins the NVMe pool: `blkdiscard -f $S`. The Kingston copy on `mofp0` is then the only rollback.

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
