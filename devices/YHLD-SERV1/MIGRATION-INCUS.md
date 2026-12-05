# Migration: Proxmox VE → NixOS + Incus

Plan and runbook for moving [[./YHLD-SERV1.md|YHLD-SERV1]] off Proxmox VE onto NixOS with Incus. Config: nix-dotfiles `hosts/yhld-serv1/` (build, install and test commands in its README). Status: **cut over 2026-12-04: yhld-serv1 runs the NAS and the NixOS guests; the Kingston is copied to `mofp0`**. Open decisions are at the end.

## Target

| Area | New |
| ---- | --- |
| OS / name | NixOS 26.05, hostname `yhld-serv1`, same IP `10.1.5.12` (`pve` DNS name kept) |
| Boot disk | blank WD SN5100 2 TB (`nvme-WD_Blue_SN5100_2TB_254578801216`, M.2 carrier): ESP, ext4 root, ZFS pool `yhlp-gues1` (Incus pool on `yhlp-gues1/incus`). 889 G of it used, so it fits the Kingston later ([Moving to the Kingston](#6-moving-to-the-kingston)) |
| Kingston (PVE) | untouched until cleanup; it is the rollback. Then the host is cloned onto it (phase 6) |
| Data disks | `mofp0`, `mospeed`, `mopower`, `mocrucial` mounted as today, same paths |
| Network | `vmbr0` on the X520 port 2 (10.1.5.12), `vmbr2` cluster (10.0.7.1). `vmbr1/3/4/5` dropped (D4) |
| NAS | NFS/SMB/Time Machine/FTP on the host, holding CT 202's IPs (`10.1.5.124`, `10.0.7.202`) and Bonjour/NetBIOS name `network-share`. CT 202 retired |
| Guests | Incus instances, same MACs; disks copied from the PVE LVs |
| GPU | RTX 3090 on `vfio-pci`, for a later VM `knode6` (k3s GPU agent, phase 7). No host GPU driver. CT 250 is not migrated; LLM/ComfyUI are down until phase 7 |
| Backups | Incus daily snapshots kept 7 d; weekly export of sonamesh, video-recorder, mysterium-node to `mocrucial`. knodes (incl. knode6) rebuild from the flake. PBS retired (D13) |
| UI | Incus UI on `https://10.1.5.12:8443` |

## Phases and downtime

Phases 0–4 are done. Left: cleanup, the move to the Kingston and knode6.

| Phase | What | Downtime |
| ----- | ---- | -------- |
| 0. Pre-flight ✅ | decisions, deploy firewall DNS + guest prep | none |
| 1. Install + check ✅ | install from a VM on PVE, boot the SN5100 once, checks, test imports, back to PVE | all SERV1 guests ~30 min (done) |
| 2+3. Cutover ✅ | PVE off, boot `yhld-serv1`, NAS up, import NixOS guests | NAS ~15 min, k3s ~50 min, sonamesh/video-recorder ~75 min |
| 4. Remaining guests ✅ | Kingston copied to `mofp0`; nothing else runs | – |
| 5. Cleanup | after a few stable days | none |
| 6. Kingston | clone the SN5100 onto the Kingston offline, free the SN5100 | all guests ~30 min |
| 7. knode6 | any time after cutover, no rush | LLM/ComfyUI down from cutover until done |

While SERV1 is down the k3s API is down (knode1 is the only server); knode4 on SERV2 keeps running and its NFS mounts stall.

## 0. Pre-flight

Close before cutover: D4, D6, D11 (they change the config; redeploy with `nixos-rebuild boot` on yhld-serv1). D9 and D13 before phase 4.

1. **Guest prep** (nix-dotfiles branch with `hosts/yhld-serv1`): deploy knode1–3, sonamesh and video-recorder while still on PVE. Use `nixos-rebuild boot` and reboot each one: sonamesh's NIC becomes `eth0` only after a reboot (until then PTP is broken). Check `ip link` on sonamesh shows `eth0`.
2. **Firewall** (production): deploy `hosts/firewall`. It adds DNS records `yhld-serv1.internal…` → `10.1.5.12`, `network-share.internal…` → `10.1.5.124`, and reserves `.124`. Without it `network-share.internal…` disappears ≤4 h after CT 202 stops. Check `dig +short yhld-serv1.internal.yomitosh.media`.
3. **Build** on `ml` (README): the VM test passes. Config changes since the install go on at cutover step 2.
4. **Record** on PVE:
   ```bash
   qm list; pct list; lvs; efibootmgr -v
   tar czf /mnt/mocrucial/pve-etc-$(date +%F).tgz /etc/pve
   efibootmgr -v | grep -i d523c389   # PVE's entry (Kingston ESP); note its number
   ```
5. PVE API tokens `astrysk`, `datacentre-manager`, `tofu` (PR #60) stop working at cutover.
6. Optional: `btrfs scrub start /mnt/mofp0` (never scrubbed). Must finish or be cancelled before cutover.
7. IPMI console ready (`10.1.5.173`). CSM is on: always pick `UEFI:` entries.

## 1. Install + check (done 2026-12-01)

Installed from a throwaway VM on PVE (VM 990, `livecd.iso`, the SN5100 as its only disk; nix-dotfiles README "Install"), then booted once with F11 while PVE was off. PVE and its NVRAM order were untouched; the firmware added its own `UEFI OS` entry for the SN5100 (`Boot0006`, ESP `36dfa42a…`), after PVE's (`Boot0005`, ESP `d523c389…`).

Checked on the hardware, all passing:
- `yhld-serv1-check`: X520 port 2 at 10G on `vmbr0` (.12, .124), `vmbr2` (.1, .202), `/dev/kvm`, IOMMU (USB controller `02:00.3` alone in its group; 3090 only with its bridge), both 3090 functions on `vfio-pci`, guest pool healthy, data disks mounted, no Proxmox LV active.
- Services: no failed units; NFS, Samba, wsdd, FTP (2020), avahi, Incus, smartd, CPU tuning. From the LAN: exports listed on `.124`, SMB/FTP open, `network-share` in Bonjour.
- Throwaway VM: NICs in MAC order, UMC1820 (`1397:0503`) behind the passed-through controller, 3090 + audio inside the VM; all three back on the host afterwards.
- Test imports: video-recorder and sonamesh copied (`dd` + `cmp`, Kingston read-only), booted with their MACs and leases; sonamesh sees the UMC1820. Deleted again before returning to PVE.

To repeat the check: shut down PVE, F11 → the SN5100's `UEFI OS`, `ssh yom@10.1.5.12`, `sudo yhld-serv1-check`; `sudo reboot` returns to PVE. A throwaway VM:
```bash
sudo incus init images:debian/13 t1 --vm -c security.secureboot=false -c limits.memory=2GiB -d root,size=8GiB
sudo incus config device add t1 eth0 nic nictype=bridged parent=vmbr0 hwaddr=02:00:00:00:00:01 name=eth0
sudo incus config device add t1 eth1 nic nictype=bridged parent=vmbr2 hwaddr=02:00:00:00:00:02 name=eth1
sudo incus config device add t1 usb pci address=0000:02:00.3
sudo incus config device add t1 gpu gpu gputype=physical pci=0000:81:00.0
sudo incus start t1          # wait for `incus exec t1 -- true`
sudo incus exec t1 -- ip -br link                                         # ...:01 first, ...:02 second
sudo incus exec t1 -- sh -c 'grep -l 1397 /sys/bus/usb/devices/*/idVendor' # UMC1820
sudo incus exec t1 -- sh -c 'grep -l 0x10de /sys/bus/pci/devices/*/vendor' # GPU + audio
sudo incus delete -f t1
```
Test imports that ran under Incus must be deleted (`incus delete <name>`) before cutover, or import refuses them without `--force`.

## 2+3. Cutover

1. On PVE, turn autostart off so an accidental PVE boot starts nothing:
   ```bash
   for id in 150 301 302 701 702 703; do qm set $id --onboot 0; done
   for id in 202 250 290 602; do pct set $id --onboot 0; done
   shutdown -h now
   ```
2. Boot: F11 → the SN5100's `UEFI OS`. Make it first: `efibootmgr -o <SN5100>,0005,…`; `yhld-serv1-check` shows which entry is which by ESP GUID (the reinstall for the pool rename gave the SN5100 ESP `79648940…`, so `Boot0006` is stale and the firmware adds a new one on first boot). If `hosts/yhld-serv1` changed since the install: `nixos-rebuild switch --flake .#yhld-serv1 --target-host root@10.1.5.12 --build-host root@10.1.5.12` (ml is down, so it builds on yhld-serv1).
3. `ssh-keygen -R pve.internal.yomitosh.media; ssh-keygen -R 10.1.5.12`. Check:
   ```bash
   ip -br a show vmbr0; ip -br a show vmbr2     # .12 + .124, .1 + .202
   findmnt /mnt/mofp0 /mnt/mospeed /mnt/mopower /mnt/mocrucial
   exportfs -v
   systemctl status nfs-server samba-smbd samba-wsdd vsftpd avahi-daemon
   ```
4. NAS credentials: set from nix-secrets on boot (`nas-credentials.nix`; sambayom NT hash and ftpyom hash taken from CT 202). Check an SMB login and a Time Machine backup.
5. NixOS guests, one at a time. For each `<name> <lv>`: video-recorder `vm-302-disk-1`, sonamesh `vm-301-disk-1`, knode3 `vm-703-disk-1`, knode2 `vm-702-disk-1`, knode1 `vm-701-disk-1`:
   ```bash
   yhld-serv1-instances apply <name>
   sudo yhld-serv1-import-disk pve/<lv> <name>   # dd + cmp, ~2–6 min
   incus start <name>
   ```
   Checks without the k3s API (knode1 comes last):
   ```bash
   incus list <name>                              # IPs on the right NICs (knode3: 10.1.5.73 eth0, 10.0.7.43 eth1)
   incus exec <name> -- systemctl is-system-running
   incus exec knode3 -- showmount -e 10.0.7.202
   ```
   **knode1's first boot under Incus is the point of no lossless return** (only etcd member). Before it, rollback loses nothing. After knode1: `kubectl get nodes` shows all four Ready.
6. knode4 (SERV2): restart pods with NFS mounts if they don't recover.

`yhld-serv1-import-disk` refuses an instance that has already run under Incus (`--force` overrides). Don't override it after cutover: it would replace a live guest with its cutover-day copy.

## 4. Remaining guests

Nothing else runs on yhld-serv1 for now. What's kept from the Kingston is copied to `/mnt/mofp0/backups/pve-kingston-2026-12-04/` (191 G): one `<lv>.raw.zst` + `<lv>.sha256` per LV (PVE `root`, 101, 106, 107, 109, 211, 290, 299, 601, 602, 4000), plus `partition-table.sfdisk`, `lvm-pve.vgcfg`, `esp.img.zst` and `pve-config.db` (guest configs). Restore one with `zstd -dc <lv>.raw.zst > <target>`.

CT 602 mysterium-node (later, not pressing): take its credentials from `vm-602-disk-0.raw.zst`, or import it as declared in `instances.nix`.

| Guest | Action |
| ----- | ------ |
| CT 290 testbench | kept as an image, not run |
| CT 602 mysterium-node | kept as an image; later |
| VM 150 PBS | retired; raw file on `mofp0` until cleanup |
| VM 191 gpu-powersave, VMs 102/103 (HiveOS) | dropped |
| 101, 106, 107, 109, 211, 601 | kept as images |

## Rollback

Until cleanup the Kingston gets no data writes: guest LVs are activated one at a time and set read-only (`blockdev --setro`) before they are read. Activating the thin pool can still update its metadata.

1. On yhld-serv1, stop guests and keep them from coming back:
   ```bash
   for i in $(incus list -c n -f csv); do incus config set $i boot.autostart false; done
   incus stop --all
   efibootmgr -o 0005,<SN5100>,…   # PVE (Kingston ESP d523c389) first
   poweroff
   ```
   If yhld-serv1 doesn't boot: F11 → the Kingston's `UEFI OS`, then `efibootmgr -o 0005,…` on PVE. Its guests have `onboot 0`, so nothing starts by itself.
2. Boot PVE, restore autostart for the guests that had it:
   ```bash
   for id in 150 301 302 701 702 703; do qm set $id --onboot 1; done
   for id in 202 250 290 602; do pct set $id --onboot 1; done
   ```
   Start them, or reboot.

Caveats:
- PVE guest disks are as of cutover: k3s state and recordings made on yhld-serv1 are lost. To keep k3s state: `k3s etcd-snapshot save` on yhld-serv1's knode1 to an NFS path first, then restore on PVE's knode1 with `k3s server --cluster-reset --cluster-reset-restore-path=<file>`.
- Shared data on `mofp0`/ext4 stays current; both systems use the same paths.
- After phase 7, also revert the home-ops `llm`/`comfyui` service change so they point at CT 250 again.
- yhld-serv1 never exports `yhlp-gues1`, so PVE won't import it. If it ever does: `zpool export yhlp-gues1` on PVE, `zpool import -f yhlp-gues1` on yhld-serv1.

## 5. Cleanup gate

Before phase 6 (it wipes the Kingston, so Proxmox goes): a few stable days on yhld-serv1 and the Kingston copy (phase 4) verified against its checksums. After it, rollback means restoring that copy. CT 250's raw file is not on the Kingston: keep it until its data is copied (phase 7).

## 6. Moving to the Kingston

After cleanup. The host is cloned onto the Kingston offline and the SN5100 is freed for the NVMe pool on the carrier (homelab#7). The layout is 889 G, so the Kingston (931 G) takes the same partitions.

Boot `livecd.iso` from the Mac through the IPMI's HTML5 console (iKVM → Virtual Media, pick the ISO; F11 → the virtual CD's `UEFI` entry), so neither disk is in use. Keep the console open until the clone is done. Get the ISO onto the Mac beforehand (`scp yom@pve:/var/lib/vz/template/iso/livecd.iso .`, or build `hosts/livecd`); the BMC's own SMB mount doesn't work with this NAS, which is down during the clone anyway. Check the by-id names with `ls /dev/disk/by-id`.

```bash
S=/dev/disk/by-id/nvme-WD_Blue_SN5100_2TB_254578801216
K=/dev/disk/by-id/nvme-KINGSTON_SA2000M81000G_50026B7685016BB8
sgdisk --zap-all $K
sgdisk $S -R $K && sgdisk -e -G $K   # same partitions and names, new GUIDs
partprobe $K && udevadm settle
for p in 1 2 3; do dd if=$S-part$p of=$K-part$p bs=16M conv=fsync status=progress; done
sgdisk --zap-all $S                  # before booting: names and pool must exist once
```
Unmount the virtual media, reboot, F11 → the Kingston's `UEFI OS`, then put it first with `efibootmgr -o`. Check `findmnt / /boot`, `zpool status yhlp-gues1`, `sudo yhld-serv1-check`. Then point `disko-config.nix` at the Kingston and commit.

## 7. knode6 (later)

Any time after cutover. Needs nix-dotfiles #37 merged (knode6 config, DHCP reservation `10.1.5.76`; deploy the firewall after it), the home-ops LLM/ComfyUI deployments on the `gpu` RuntimeClass, and D14. Fresh install (NixOS installer ISO, then nixos-anywhere):

```bash
curl -Lo /root/nixos-minimal.iso https://channels.nixos.org/nixos-26.05/latest-nixos-minimal-x86_64-linux.iso
yhld-serv1-instances apply knode6
incus config device add knode6 installer disk source=/root/nixos-minimal.iso boot.priority=10
incus start knode6 && incus console knode6   # `passwd` for the installer's root
```
From the Mac: install `.#knode6` to `root@10.1.5.76` and copy its SOPS key (`hosts/knode/README.md`). Then `incus config device remove knode6 installer`. Then point the `llm`/`comfyui` services at the knode6 pods (home-ops). Check:
```bash
kubectl get node knode6                        # Ready
incus exec knode6 -- nvidia-smi                # 3090 listed
incus exec knode6 -- ls /exports               # CT 250's shared data
curl -sI https://llm.local.yomitosh.media https://comfyui.local.yomitosh.media
```

CT 250's historic data: its rootfs stays at `/mnt/mospeed/images/250/vm-250-disk-0.raw` (on a data disk, untouched by the migration). Read it with `mount -o ro,loop,noload` and copy what's wanted to knode6 or `mofp0`; owners inside are PVE-shifted (+100000, except uid 1001 and gid 100).

## Per-guest table

| ID | Guest | New | Phase | Notes |
| -- | ----- | --- | ----- | ----- |
| 701-703 | knode1-3 | VM, disk copied, NICs `eth0` vmbr0 / `eth1` vmbr2 | 3 | knode1 last |
| new | knode6 | VM, fresh install, 3090 passthrough, `/exports` shared from the host | 7 | later |
| 301 | sonamesh | VM + `pci 0000:02:00.3` | 3 | NIC `eth0` (guest prep) |
| 302 | video-recorder | VM, disk copied | 3 | |
| 202 | network-share | retired; host serves NAS | 2 | credentials in nix-secrets |
| 250 | machine-learning | not migrated; apps move to knode6 | 7 | raw file on `mospeed` kept for its historic data |
| 602 | mysterium-node | image on `mofp0`; later | 4 | |
| 290 | testbench | image on `mofp0`, not run | 4 | |
| 150 | PBS | retired | – | |
| 191, 102, 103 | gpu-powersave, HiveOS | dropped | – | obsolete |
| 101, 106-112, 211, 601 | legacy | images on `mofp0` (112 is a raw file there) | – | D10 |

## Open decisions

- D1 PR #60 (terranix Proxmox): close its `pve` half? Instances are now `yhld-serv1-instances` (Nix data, applied by hand).
- D2 ~~Hostname~~ decided: `yhld-serv1`, `pve` DNS name kept.
- D3 ~~Carrier boot~~ settled: the firmware boots the SN5100 on the carrier.
- D4 Drop `vmbr1/3/4/5`?
- D5 ~~Host NVIDIA~~ decided: no host GPU driver; the 3090 goes to knode6.
- D6 ~~EPP~~ decided: `balance_power`, as Proxmox's crontab set it.
- D7 Backups of `mofp0` (btrfs `single`): restic target, before or after RAIDZ2 (homelab#7)? k3s etcd snapshots to NFS?
- D8 Mail alerts: host age key in nix-secrets?
- D9 ~~testbench~~ decided: kept as an image, not run.
- D10 ~~Legacy guests~~ decided: keep the images (101, 106, 107, 109, 211, 601; 112's raw file); move them to the JBOD when it arrives.
- D11 `incus-lts` 7.0 or `incus` 7.6?
- D12 Builder: `ml` goes away at cutover; until then build on yhld-serv1 itself (`--build-host`). Later: the `builder` VM from #37 as an Incus VM?
- D13 ~~PBS~~ decided: retired. Remove it from SERV2's storage; delete its raw file at cleanup.
- D14 knode6 (phase 7): `/exports` shared from the host (as in CT 250) or NFS from `network-share`? RAM (32 GiB declared; CT 250 had 64)?
- D15 ~~NVMe pool's 4th drive~~ decided: clone the host onto the Kingston (phase 6) and give the SN5100 to the NVMe pool.
