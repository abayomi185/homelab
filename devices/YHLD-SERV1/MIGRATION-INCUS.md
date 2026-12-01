# Migration: Proxmox VE → NixOS + Incus

Plan and runbook for moving [[./YHLD-SERV1.md|YHLD-SERV1]] off Proxmox VE onto NixOS with Incus. Config: nix-dotfiles `hosts/yhld-serv1/` (build, flash and test commands in its README). Status: **not started**; open decisions are at the end.

## Target

| Area | New |
| ---- | --- |
| OS / name | NixOS 26.05, hostname `yhld-serv1`, same IP `10.1.5.12` (`pve` DNS name kept) |
| Boot disk | blank WD SN5100 2 TB (`nvme-WD_Blue_SN5100_2TB_254578801216`, M.2 carrier): ESP, ext4 root, ZFS pool `ssd` (Incus pool on `ssd/incus`) |
| Kingston (PVE) | untouched until cleanup; it is the rollback |
| Data disks | `mofp0`, `mospeed`, `mopower`, `mocrucial` mounted as today, same paths |
| Network | `vmbr0` on the X520 port 2 (10.1.5.12), `vmbr2` cluster (10.0.7.1). `vmbr1/3/4/5` dropped (D4) |
| NAS | NFS/SMB/Time Machine/FTP on the host, holding CT 202's IPs (`10.1.5.124`, `10.0.7.202`) and Bonjour/NetBIOS name `network-share`. CT 202 retired |
| Guests | Incus instances, same MACs; disks copied from the PVE LVs |
| GPU | host NVIDIA 595.71.05 (matches CT 250), `gpu` device into CT 250 |
| Backups | Incus daily snapshots kept 7 d (not CT 250); weekly export of sonamesh, video-recorder, mysterium-node to `mocrucial`. knodes rebuild from the flake. **CT 250 has no backup** (D7). PBS retired (D13) |
| UI | Incus UI on `https://10.1.5.12:8443` |

## Phases and downtime

Two windows: the trial (phase 1) and the cutover (phases 2–4), days apart.

| Phase | What | Downtime |
| ----- | ---- | -------- |
| 0. Pre-flight | decisions, build/test, flash stick, deploy firewall DNS + guest prep | none |
| 1. Trial + install | boot USB, checks, throwaway guests, install onto SN5100, boot it once (`trial` entry), back to PVE | all SERV1 guests, 1.5–2 h |
| 2+3. Cutover | PVE off, boot `yhld-serv1`, NAS up, import NixOS guests | NAS ~15 min, k3s ~50 min, sonamesh/video-recorder ~75 min |
| 4. Remaining guests | CT 250, CT 602, CT 290, PBS | down from cutover until imported (CT 250 ~2–3 h) |
| 5. Cleanup | after 2–4 stable weeks | none |

While SERV1 is down the k3s API is down (knode1 is the only server); knode4 on SERV2 keeps running and its NFS mounts stall.

## 0. Pre-flight

Close before building the stick: D3–D6, D11 (they change the build). D3 only matters if the trial fails. D9 and D13 before phase 4.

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
3. Log in (root autologin on the console, or SSH to the DHCP address). Run `yhld-serv1-trial-check`. Expect: X520 port 2 link at 10G, `vmbr0` up, `/dev/kvm`, `nvidia-smi` works, every internal disk `ro`, no dm devices, PVE's boot entry present. It must exit 0. If it warns the stick is on controller `0000:02:00.3`, move the stick before step 5.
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
   incus launch images:ubuntu/24.04 t2 -d root,size=4GiB
   incus config device add t2 gpu gpu pci=0000:81:00.0
   incus exec t2 -- ls -l /dev/nvidia0   # pass: device present
   incus delete -f t1 t2
   ```
   NIC order wrong: swap the knode NIC device names in `instances.nix` before cutover. No UMC1820: sonamesh can't move yet.
6. Install: `yhld-serv1-trial-install`. It refuses any disk but the SN5100, lifts read-only for that disk only, asks for a typed `yes`, installs the baked `yhld-serv1` system and asks for `yom`'s password. No network needed.
7. Reboot, pick `Linux Boot Manager` in F11, then **`trial`** in systemd-boot (30 s menu). It mounts no data disk, shares nothing, takes no secondary IP. Check `systemctl --failed`, `zpool status ssd`, `incus storage list`, `nvidia-smi`. This proves the firmware boots from the carrier.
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
2. Boot: F11 → `Linux Boot Manager`, default entry. Make it first: `efibootmgr -o <Linux Boot Manager>,<PVE>,…`. If `hosts/yhld-serv1` changed since the trial, boot `trial` first and `nixos-rebuild boot --flake .#yhld-serv1 --target-host root@10.1.5.12 --build-host root@10.1.5.12` (ml is down, so it builds on yhld-serv1; NVIDIA builds from source), then reboot.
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
7. Start CT 250 (phase 4) now; it reads `mospeed`, not the Kingston.

`yhld-serv1-import-disk` refuses an instance that has already run under Incus (`--force` overrides), and `yhld-serv1-trial-install` refuses to wipe an existing install without `--reinstall`. Don't override either after cutover: they would replace live guests with cutover-day copies. Wipe or put away the stick.

## 4. Remaining guests

CT 250 machine-learning:
```bash
yhld-serv1-instances apply machine-learning
sudo yhld-serv1-import-disk /mnt/mospeed/images/250/vm-250-disk-0.raw machine-learning \
  u:0:100000:1001 u:1002:101002:64534 g:0:100000:100 g:101:100101:65435
```
The ranges undo PVE's idmap (1001/100 are passed through unshifted). Before starting, check the copy is unshifted:
```bash
d=$(mktemp -d); mount -t zfs ssd/incus/containers/machine-learning $d
find $d/rootfs -xdev \( -uid +65535 -o -gid +65535 \) | head   # prints nothing
stat -c %u:%g $d/rootfs                                         # 0:0
umount $d
```
Then `incus start machine-learning`; check `nvidia-smi`, `/exports`, llama-server.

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
- yhld-serv1 never exports `ssd`, so PVE won't import it. If it ever does: `zpool export ssd` on PVE, `zpool import -f ssd` on yhld-serv1.

## 5. Cleanup gate

Before wiping the Kingston, CT 250's raw file or CT 202's LV: 2–4 weeks without rollback, one full weekly export run, D7 decided, and anything wanted from the legacy guests archived (D10).

## Per-guest table

| ID | Guest | New | Phase | Notes |
| -- | ----- | --- | ----- | ----- |
| 701-703 | knode1-3 | VM, disk copied, NICs `eth0` vmbr0 / `eth1` vmbr2 | 3 | knode1 last |
| 301 | sonamesh | VM + `pci 0000:02:00.3` | 3 | NIC `eth0` (guest prep) |
| 302 | video-recorder | VM, disk copied | 3 | |
| 202 | network-share | retired; host serves NAS | 2 | LV kept until cleanup |
| 250 | machine-learning | container, idmap 1001/100, nesting, `gpu` | 4 | 507 G copy, no backup |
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
- D5 Host NVIDIA pinned to CT 250's 595.71.05, or `nvidia.runtime`?
- D6 EPP `balance_power` (live) or `power` (YHLD-SERV1.md)?
- D7 Backups of `mofp0` (btrfs `single`) and CT 250: restic target, before or after RAIDZ2 (homelab#7)? k3s etcd snapshots to NFS?
- D8 Mail alerts: host age key in nix-secrets?
- D9 testbench: drop or import?
- D10 Legacy VMs/CTs/orphan LVs: drop, or archive first (`mofp0` 87% full)?
- D11 `incus-lts` 7.0 or `incus` 7.6?
- D12 Builder: `ml` has no KVM (builds run emulated) and is a SERV1 guest. Add a KVM builder?
- D13 PBS: SERV2 has it as storage, no job. Retire (archive disk) or run as an Incus VM on its raw file?
