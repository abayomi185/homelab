# Migration: Proxmox VE → NixOS + Incus

Plan and runbook for moving [[./YHLD-SERV1.md|YHLD-SERV1]] off Proxmox VE onto NixOS with Incus. Config: nix-dotfiles `hosts/yhld-serv1/` (build, flash and test commands in its README). Status: **not started**; open decisions are at the end.

## Target

| Area | New |
| ---- | --- |
| OS / name | NixOS 26.05, hostname `yhld-serv1`, same IP `10.1.5.12` (`pve` DNS name kept) |
| Boot disk | blank WD SN5100 2 TB (`nvme-WD_Blue_SN5100_2TB_254578801216`, M.2 carrier): ESP, ext4 root, ZFS pool `ssd` (Incus pool on `ssd/incus`). 889 G of it used, so it fits the Kingston later ([Moving to the Kingston](#6-moving-to-the-kingston)) |
| Kingston (PVE) | untouched until cleanup; it is the rollback |
| Data disks | `mofp0`, `mospeed`, `mopower`, `mocrucial` mounted as today, same paths |
| Network | `vmbr0` on the X520 port 2 (10.1.5.12), `vmbr2` cluster (10.0.7.1). `vmbr1/3/4/5` dropped (D4) |
| NAS | NFS/SMB/Time Machine/FTP on the host, holding CT 202's IPs (`10.1.5.124`, `10.0.7.202`) and Bonjour/NetBIOS name `network-share`. CT 202 retired |
| Guests | Incus instances, same MACs; disks copied from the PVE LVs |
| GPU | RTX 3090 on `vfio-pci`, for a later VM `knode6` (k3s GPU agent, phase 7). No host GPU driver. CT 250 is not migrated; LLM/ComfyUI are down until phase 7 |
| Backups | Incus daily snapshots kept 7 d; weekly export of sonamesh, video-recorder, mysterium-node to `mocrucial`. knodes (incl. knode6) rebuild from the flake. PBS retired (D13) |
| UI | Incus UI on `https://10.1.5.12:8443` |

## Phases and downtime

Two windows: the trial (phase 1) and the cutover (phases 2–4), days apart.

| Phase | What | Downtime |
| ----- | ---- | -------- |
| 0. Pre-flight | decisions, build/test, flash stick, deploy firewall DNS + guest prep | none |
| 1. Trial + install | boot USB, checks, throwaway guests, install onto SN5100, boot it once (`trial` entry), back to PVE | all SERV1 guests, 1.5–2 h |
| 2+3. Cutover | PVE off, boot `yhld-serv1`, NAS up, import NixOS guests | NAS ~15 min, k3s ~50 min, sonamesh/video-recorder ~75 min |
| 4. Remaining guests | CT 602, CT 290, PBS | down from cutover until imported |
| 5. Cleanup | after 2–4 stable weeks | none |
| 6. Kingston | move the host to the Kingston, free the SN5100 | all guests ~20 min |
| 7. knode6 | any time after cutover, no rush | LLM/ComfyUI down from cutover until done |

While SERV1 is down the k3s API is down (knode1 is the only server); knode4 on SERV2 keeps running and its NFS mounts stall.

## 0. Pre-flight

Close before building the stick: D3, D4, D6, D11 (they change the build). D3 only matters if the trial fails. D9 and D13 before phase 4.

1. **Guest prep** (nix-dotfiles branch with `hosts/yhld-serv1`): deploy knode1–3, sonamesh and video-recorder while still on PVE. Use `nixos-rebuild boot` and reboot each one: sonamesh's NIC becomes `eth0` only after a reboot (until then PTP is broken). Check `ip link` on sonamesh shows `eth0`.
2. **Firewall** (production): deploy `hosts/firewall`. It adds DNS records `yhld-serv1.internal…` → `10.1.5.12`, `network-share.internal…` → `10.1.5.124`, and reserves `.124`. Without it `network-share.internal…` disappears ≤4 h after CT 202 stops. Check `dig +short yhld-serv1.internal.yomitosh.media`.
3. **Build** on `ml` (README): VM test passes, then the USB image; flash a ≥32 GB stick (room for the throwaway guests). Any change to `hosts/yhld-serv1` after this means rebuild and reflash: the stick installs the system baked into it.
4. **Record** on PVE:
   ```bash
   qm list; pct list; lvs; efibootmgr -v
   tar czf /mnt/mocrucial/pve-etc-$(date +%F).tgz /etc/pve
   efibootmgr -v | grep -i d523c389   # PVE's entry (Kingston ESP); note its number
   ```
5. PVE API tokens `astrysk`, `datacentre-manager`, `tofu` (PR #60) stop working at cutover.
6. Optional: `btrfs scrub start /mnt/mofp0` (never scrubbed). Must finish or be cancelled before phase 1.
7. IPMI console ready (`10.1.5.173`). CSM is on: always pick `UEFI:` entries.

## 1. USB trial + install

The stick is safe by construction: udev sets every internal disk read-only at the block layer, nothing is imported, activated or mounted, Incus is socket-activated with a pool on the stick. `vmbr0` uses DHCP.

1. Shut down PVE: `shutdown -h now` (guests stop with it).
2. Plug the stick into a rear port. Power on, F11 on the IPMI console, pick `UEFI: <stick>`.
3. Log in (root autologin on the console, or SSH to the DHCP address). Run `yhld-serv1-trial-check`. Expect: X520 port 2 link at 10G, `vmbr0` up, `/dev/kvm`, both 3090 functions on `vfio-pci`, every internal disk `ro`, no dm devices, PVE's boot entry present. It must exit 0. If it warns the stick is on controller `0000:02:00.3`, move the stick before step 5.
4. Optional read-only data check (unmount before step 6):
   ```bash
   d=$(mktemp -d); mount -o ro,rescue=nologreplay UUID=4451c98c-4577-43ab-b4c2-59832905d010 $d; ls $d; umount $d
   ```
5. Throwaway guests (required; the VM test can't start VMs). Needs internet via DHCP.
   ```bash
   incus init images:debian/13 t1 --vm -c security.secureboot=false -d root,size=8GiB
   incus config device add t1 eth0 nic nictype=bridged parent=vmbr0 hwaddr=02:00:00:00:00:01
   incus config device add t1 eth1 nic nictype=bridged parent=vmbr2 hwaddr=02:00:00:00:00:02
   incus config device add t1 usb pci address=0000:02:00.3
   incus start t1 && sleep 60
   incus exec t1 -- ip -br link   # pass: ...:01 is the first NIC, ...:02 the second
   incus exec t1 -- lsusb         # pass: 1397:0503 (UMC1820) listed
   incus init images:debian/13 t2 --vm -c security.secureboot=false -d root,size=8GiB
   incus config device add t2 gpu gpu gputype=physical pci=0000:81:00.0
   incus start t2 && sleep 60
   incus exec t2 -- sh -c 'grep -l 0x10de /sys/bus/pci/devices/*/vendor'   # pass: two devices (GPU + audio)
   incus delete -f t1 t2
   ```
   NIC order wrong: swap the knode NIC device names in `instances.nix` before cutover. No UMC1820: sonamesh can't move yet. No GPU in t2: passthrough needs fixing before phase 7; not a cutover blocker.
6. Install: `yhld-serv1-trial-install`. It refuses any disk but the SN5100, lifts read-only for that disk only, asks for a typed `yes`, installs the baked `yhld-serv1` system and asks for `yom`'s password. No network needed.
7. Reboot, pick `Linux Boot Manager` in F11, then **`trial`** in systemd-boot (30 s menu). It mounts no data disk, shares nothing, takes no secondary IP. Check `systemctl --failed`, `zpool status ssd`, `incus storage list`. This proves the firmware boots from the carrier.
   - Install or boot fails: F11 → the Kingston entry, boot PVE, then step 9's ZFS check. D3.
8. Put PVE first again (the install put yhld-serv1 first): `efibootmgr -o <PVE>,<rest…>` with the number from pre-flight step 4.
9. Power off, remove the stick, boot PVE. Check guests are back. `zpool list` on PVE must not show `ssd`; `zfs-import-scan.service` failing on PVE from now on is expected (it refuses `ssd`).

## 2+3. Cutover

1. On PVE, turn autostart off so an accidental PVE boot starts nothing:
   ```bash
   for id in 150 301 302 701 702 703; do qm set $id --onboot 0; done
   for id in 202 250 290 602; do pct set $id --onboot 0; done
   shutdown -h now
   ```
2. Boot: F11 → `Linux Boot Manager`, default entry. Make it first: `efibootmgr -o <Linux Boot Manager>,<PVE>,…`. If `hosts/yhld-serv1` changed since the trial, boot `trial` first and `nixos-rebuild boot --flake .#yhld-serv1 --target-host root@10.1.5.12 --build-host root@10.1.5.12` (ml is down, so it builds on yhld-serv1), then reboot.
3. `ssh-keygen -R pve.internal.yomitosh.media; ssh-keygen -R 10.1.5.12`. Check:
   ```bash
   ip -br a show vmbr0; ip -br a show vmbr2     # .12 + .124, .1 + .202
   findmnt /mnt/mofp0 /mnt/mospeed /mnt/mopower /mnt/mocrucial
   exportfs -v
   systemctl status nfs-server samba-smbd samba-wsdd vsftpd avahi-daemon
   ```
4. NAS credentials from CT 202's rootfs:
   ```bash
   lvchange -ay -K --config 'activation/read_only_volume_list=[]' pve/vm-202-disk-0
   blockdev --setro /dev/pve/vm-202-disk-0
   d=$(mktemp -d); mount -o ro,noload /dev/pve/vm-202-disk-0 $d
   systemctl stop samba-smbd
   cp $d/var/lib/samba/private/{passdb,secrets}.tdb /var/lib/samba/private/
   usermod -p "$(awk -F: '$1=="ftpyom"{print $2}' $d/etc/shadow)" ftpyom
   systemctl start samba-smbd
   umount $d; lvchange -an pve/vm-202-disk-0
   ```
   Fallback: `smbpasswd -a sambayom`, `passwd ftpyom`. Check an SMB login and a Time Machine backup.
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

`yhld-serv1-import-disk` refuses an instance that has already run under Incus (`--force` overrides), and `yhld-serv1-trial-install` refuses to wipe an existing install without `--reinstall`. Don't override either after cutover: they would replace live guests with cutover-day copies. Wipe or put away the stick.

## 4. Remaining guests

CT 602 mysterium-node: `yhld-serv1-instances apply mysterium-node; sudo yhld-serv1-import-disk pve/vm-602-disk-0 mysterium-node; incus start mysterium-node` (default shift is detected).

| Guest | Action |
| ----- | ------ |
| CT 290 testbench | D9 |
| VM 150 PBS | D13 |
| VM 191 gpu-powersave | drop |
| legacy stopped VMs/CTs | D10 |

## Rollback

Until cleanup the Kingston gets no data writes: guest LVs are activated one at a time and set read-only (`blockdev --setro`) before they are read. Activating the thin pool can still update its metadata.

1. On yhld-serv1, stop guests and keep them from coming back:
   ```bash
   for i in $(incus list -c n -f csv); do incus config set $i boot.autostart false; done
   incus stop --all
   efibootmgr -o <PVE>,<Linux Boot Manager>,…
   poweroff
   ```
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
- yhld-serv1 never exports `ssd`, so PVE won't import it. If it ever does: `zpool export ssd` on PVE, `zpool import -f ssd` on yhld-serv1.

## 5. Cleanup gate

Before wiping the Kingston or CT 202's LV: 2–4 weeks without rollback, one full weekly export run, D7 decided, and anything wanted from the legacy guests archived (D10). CT 250's raw file is not on the Kingston: keep it until its data is copied (phase 7).

## 6. Moving to the Kingston

After cleanup: frees the SN5100 for the NVMe pool (homelab#7). The layout is 889 G, so the Kingston (931 G) takes an identical partition table. Check the by-id names with `ls /dev/disk/by-id`.

```bash
K=/dev/disk/by-id/nvme-KINGSTON_SA2000M81000G_50026B7685016BB8
S=/dev/disk/by-id/nvme-WD_Blue_SN5100_2TB_254578801216
sgdisk --zap-all $K
sgdisk $S -R $K && sgdisk -e -G $K             # same partitions and names, new GUIDs
zpool attach ssd $S-part3 $K-part3             # guests keep running
zpool wait -t resilver ssd
```
Short window (~20 min, all guests down):
```bash
incus stop --all; systemctl stop incus
mkfs.vfat -F32 $K-part1; mkfs.ext4 -F $K-part2
m=$(mktemp -d); mount $K-part2 $m; mkdir -p $m/boot; mount $K-part1 $m/boot
rsync -aHAXx / $m/; rsync -a /boot/ $m/boot/
zpool detach ssd $S-part3
umount $m/boot $m; umount /boot; sgdisk --zap-all $S; udevadm trigger --settle
mount /boot && bootctl install                 # /boot is now the Kingston's ESP; registers it in the firmware
reboot
```
Root and ESP are mounted by partition name, which the Kingston now carries, so no rebuild is needed to boot. Afterwards point `disko-config.nix` at the Kingston and commit. Check `findmnt / /boot` and `zpool status ssd`.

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
| 202 | network-share | retired; host serves NAS | 2 | LV kept until cleanup |
| 250 | machine-learning | not migrated; apps move to knode6 | 7 | raw file on `mospeed` kept for its historic data |
| 602 | mysterium-node | container, rootfs copied | 4 | |
| 290 | testbench | D9 | 4 | rootfs full |
| 150 | PBS | D13 | 4 | |
| 191 | gpu-powersave | drop | – | obsolete |
| 101-112, 211, 601 | legacy | D10 | 5 | |

## Open decisions

- D1 PR #60 (terranix Proxmox): close its `pve` half? Instances are now `yhld-serv1-instances` (Nix data, applied by hand).
- D2 ~~Hostname~~ decided: `yhld-serv1`, `pve` DNS name kept.
- D3 If the carrier won't boot: ESP on a small SATA/USB device, root on SN5100.
- D4 Drop `vmbr1/3/4/5`?
- D5 ~~Host NVIDIA~~ decided: no host GPU driver; the 3090 goes to knode6.
- D6 EPP `balance_power` (live) or `power` (YHLD-SERV1.md)?
- D7 Backups of `mofp0` (btrfs `single`): restic target, before or after RAIDZ2 (homelab#7)? k3s etcd snapshots to NFS?
- D8 Mail alerts: host age key in nix-secrets?
- D9 testbench: drop or import?
- D10 Legacy VMs/CTs/orphan LVs: drop, or archive first (`mofp0` 87% full)?
- D11 `incus-lts` 7.0 or `incus` 7.6?
- D12 Builder: `ml` goes away at cutover; until then build on yhld-serv1 itself (`--build-host`). Later: the `builder` VM from #37 as an Incus VM?
- D13 PBS: SERV2 has it as storage, no job. Retire (archive disk) or run as an Incus VM on its raw file?
- D14 knode6 (phase 7): `/exports` shared from the host (as in CT 250) or NFS from `network-share`? RAM (32 GiB declared; CT 250 had 64)?
- D15 ~~NVMe pool's 4th drive~~ decided: move the host to the Kingston (phase 6) and give the SN5100 to the NVMe pool.
