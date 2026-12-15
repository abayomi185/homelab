# YHLD-SERV1 JBOD drive map

The external 2U chassis holds eight Seagate ST4000NM0034 SAS drives (32 TB raw).
Two SFF-8088 to 4× SFF-8482 breakout cables connect them to the Dell H200E in
[[YHLD-SERV1.md|YHLD-SERV1]].

## Locate a drive

Match the eight characters on the drive's end barcode to the **Label** column.
Confirm the serial before pulling a drive. Linux device names can change after
a reboot and the HBA lane follows the cable if a drive is moved.

Cages are numbered looking at the front of the chassis. The two F1 labels
were readable in the assembly photo.

| Cage | Location | Upper | Lower |
| --- | --- | --- | --- |
| F1 | Front left, behind removable grille | `Z4F0S05Q` | `Z4F0RPB5` |
| F2 | Front centre | Unknown | Unknown |
| F3 | Front right | Unknown | Unknown |
| F4 | Rear right, sideways | Unknown | Unknown |

F1 may use **P3 and P4** on the same breakout. The cable and upper/lower
order are unconfirmed. The printed P numbers cannot yet be inferred from
the HBA lane numbers. When the case is next open, mark each breakout at
both ends and record the cable, P number and drive label for each bay.

## HBA lanes and health baseline

Verified on 2026-12-15. All eight passed short and extended SMART tests
and reported zero uncorrected read and write errors. Temperatures were
sampled at 11:52 GMT after the tests. Peak temperatures were not recorded.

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
