# YHLD-SERV1 JBOD drive map

The external 2U chassis holds eight Seagate ST4000NM0034 SAS drives (32 TB raw).
Two SFF-8088 to 4× SFF-8482 breakout cables connect them to the Dell H200E in
[[YHLD-SERV1.md|YHLD-SERV1]].

## Locate a drive

Match the eight characters on the drive's end barcode to the **Label** column.
Confirm the serial before pulling a drive. Linux device names can change after
a reboot and the HBA lane follows the cable if a drive is moved.

Cage positions are as seen from the front. The table combines the physical
labels recorded on 2026-12-15 with the serials read from the HBA after
reconnecting the chassis.

| Cage | Location | Upper drive | Upper lead | Lower drive | Lower lead |
| --- | --- | --- | --- | --- | --- |
| F1 | Front left, behind removable grille | `Z4F0S05Q` | B · P4 | `Z4F0RPB5` | B · P3 |
| F2 | Front centre | `Z4F0RYT4` | A · P3 | `Z4F0RR44` | A · P4 |
| F3 | Front right | `Z4F19P80` | B · P2 | `Z4F19Q65` | B · P1 |
| F4 | Rear right, sideways | `Z4F0S04Y` | A · P1 | `Z4F0RYTM` | A · P2 |

Each breakout repeats P1–P4. **A** and **B** identify the HBA lane groups
in this document. A covers PHY 0–3 (F2 and F4), B covers PHY 4–7 (F1 and F3).
On each cable the leads run P4, P3, P2, P1 in ascending PHY order. To identify
a cable, trace a known lead before marking both ends. The external port
positions haven't been verified.

## HBA lanes and health baseline

Verified on 2026-12-15. All eight passed short and extended SMART tests
and reported zero uncorrected read and write errors. Temperatures were
sampled at 11:52 GMT after the tests. These readings exclude the earlier peaks.

| PHY | Label | Full serial | WWN | Linux then | °C | Grown defects |
| --- | --- | --- | --- | --- | ---: | ---: |
| 0 | `Z4F0RR44` | `Z4F0RR440000R632ZV39` | `0x5000c50085336b3f` | `sdd` | 35 | 0 |
| 1 | `Z4F0RYT4` | `Z4F0RYT40000R633SLHZ` | `0x5000c5008533e0b3` | `sdg` | 35 | 2 |
| 2 | `Z4F0RYTM` | `Z4F0RYTM0000R633SK4A` | `0x5000c5008533e047` | `sdf` | 36 | 8 |
| 3 | `Z4F0S04Y` | `Z4F0S04Y0000R633SK8Y` | `0x5000c5008533a767` | `sde` | 35 | 0 |
| 4 | `Z4F0S05Q` | `Z4F0S05Q0000R633SJYV` | `0x5000c5008533a693` | `sdk` | 40 | 0 |
| 5 | `Z4F0RPB5` | `Z4F0RPB50000R633RDS6` | `0x5000c5008533a4d3` | `sdj` | 40 | 0 |
| 6 | `Z4F19P80` | `Z4F19P800000C705AC8D` | `0x5000c50085fb5da3` | `sdh` | 30 | 0 |
| 7 | `Z4F19Q65` | `Z4F19Q650000R704E7XE` | `0x5000c50085fb2d3b` | `sdi` | 31 | 0 |

F1 held both warmest drives at this reading. Check F1 airflow during a scrub
against the 45°C target. Track the existing defects on `Z4F0RYT4` and
`Z4F0RYTM` by serial.

## Idle power states

All eight drives have `idle_a` and `idle_b` on: after 4 minutes without access
they park the heads and wake in about 0.3 s. `idle_c` (lower speed, 7 s wake)
and standby are off, as the wait isn't worth the small saving.

The setting is saved on each drive, so set it on a replacement:

```sh
sudo nix shell nixpkgs#sdparm -c sdparm --page=po --set=IDLE_A=1,IDLE_B=1 --save /dev/disk/by-id/wwn-<WWN>
```

Check it with `sdparm --page=po -l <device>`.

## Refresh the mapping

Run this read-only check on `yhld-serv1` after a reboot or cable change.
It lists the HBA lane (`phyN`), current device name, serial and WWN.

```sh
for path in /dev/disk/by-path/pci-0000:41:00.0-sas-phy*-lun-0; do
  [ -b "$path" ] || continue
  printf '%s  ' "${path##*/}"
  lsblk -dn -o NAME,SERIAL,WWN "$path"
done
```
