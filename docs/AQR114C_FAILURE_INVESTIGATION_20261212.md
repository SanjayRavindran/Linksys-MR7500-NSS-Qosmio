# AQR114C (wan / 5G port) uP-death investigation, 2026-12-12

## Symptom
`wan` carrier lost; AQR114C on-chip CPU back in boot-ROM (`1e:0x0020=0`, HB `1e:0xc886=0`,
`1e:0x0000=0x8000`, `1e:0xc001=0x0020`, LED regs back to default `0xc430=0xc431=0x0003`).

## Verified facts
| # | Fact | Evidence |
|---|------|----------|
| 1 | `.cld` has **no signature/cert**; only integrity is CRC-16/CCITT (BE, last 2 bytes `e46c`, matches) plus per-segment mailbox CRC. | `blobs/phy/AQR114C.cld`, mainline `aquantia_firmware.c` (6.12) in `work/` |
| 2 | Container: primary=0x5000, header@0x5300, IRAM file+0x5400 len 0x3c224 -> PHY 0x40000000, DRAM file+0x41800 len 0x1e5b0 -> PHY 0x3FFE0000. Extracted to `work/aqr114c_{iram,dram}_*.bin`. DRAM holds `v5.6.5 Cybertan Divo 090221 14:43:44` and `Rhe-05.06-Candidate5: 2021 Jul 02`. | script in this session |
| 3 | The CRC left in mailbox reg `1e:0x0201` of the dead PHY (`0x3446`) equals the CRC of the **IRAM segment** = last step of a *successful* load. => FW loaded fine, CRC OK, ran, then the uP was reset **without** a pin/power reset (mailbox regs survived). | computed, matches live read |
| 4 | Death is abrupt (HB healthy 0x90 -> dead in one 2 s sample), with **no carrier ever present**, temp 64-67.7 C (threshold reg `0xc421`=70 C, shutdown `0xc420`=0), no kernel message. | `forensics/aqr-phy-after-reboot1.log` |
| 5 | Reproduced on 2 consecutive boots at **uptime 171 s and 185 s** (~135-150 s after FW start at ~36 s). | boot-1.log 16:22:56, aqr-phy.log 16:50:46 |
| 6 | `qca-ssdk.ko` registers its own Aquantia PHY ops: `aquantia_phy_reset()` == `hsl_phy_modify_mmd(0x1e, reg 0, 0x8000)` i.e. sets the global soft-reset bit (exactly the dead-state `1e:0x0000=0x8000`). `aquantia_phy_hw_init()` also writes `4:0xc441`, `7:0xd401`, `1e:0xff00/0xff01`, LED regs, AN adv, `1e:0x031e`. Static xrefs to the reset op are not resolved (called via function-pointer table). | REA/Ghidra on `qca-ssdk.ko` (sha256 3efd2a51...) |
| 7 | The **running** `aquantia.ko` has **no** `fw_reload`/watchdog code (patch 0007/0986 is not in the live kernel module), despite project docs. | `strings`/grep of `/lib/modules/6.12.92/aquantia.ko` |
| 8 | Userspace never writes `1e:0x0000`; `mr7500-log-watch`, `10-wan-aqr` only read/write `4:0xc441`. | scripts read from router |

## Not yet known
Who sets `1e:0x0000` bit15 (or whether the ARC's own watchdog/thermal logic resets itself). Prime suspects: `qca-ssdk` (`aquantia_phy_reset` via ops table), PHY-internal fault.

## Next-failure capture (installed)
`/usr/sbin/mr7500-aqr-watch` + `/etc/init.d/mr7500-aqr-log` (source in `files/`), log
`/root/boot-logs/aqr-phy.log` (persistent, 1 MiB x2). Read-only; 2 s samples, 5-min ring; on anomaly dumps
ring + 40 C45 regs + dmesg + syslog + irq/thermal. Events: `fw-dead`, `hb-stall`, `mdio-err`, carrier changes, STATUS every 10 min.

## Suggested next experiments (each changes behaviour, not yet done)
1. Reboot with `qca_ssdk` PHY ops for AQR disabled/patched so `aquantia_phy_reset` is a no-op -> does death at ~3 min stop?
2. Poll `1e:0x0000` at 100 ms for the first 4 min to catch the bit15 set edge.
3. Add the 0007 watchdog into the live image (needed regardless).

## Resolution (2026-12-14)
Resolved and verified in [AQR114C_ROOT_CAUSE_AND_FIX_20261214.md](./AQR114C_ROOT_CAUSE_AND_FIX_20261214.md):
- Confirmed the Nov 26 Slot 2 build omitted Patch `0007` (`0986`) and confirmed via disassembly that `qca-ssdk` called `aquantia_phy_hw_init()` mid-upload (~22 s) and wired `phy_reset = qcaphy_c45_sw_reset` (`1e:0x0000 |= 0x8000`). Thermal shutdown was ruled out (`1e:0xc420=0x0000`, healthy past `70.51 °C`–`74.94 °C`).
- Hardened Patch `0007` with GPIO 77 `phy_device_reset()` fallback and unbounded steady-state `300 s` retries, and added Patch `0009` (`qca-ssdk` `003`) to skip SSDK init while `30:0x0020` is `0x0000`/`0xffff` and set `phy_reset = NULL`.
- Flashed updated snapshot (`r0+34923-92a2d10414`, Linux `6.12.92`) to Slot 1 (`boot_part=1`), verified SSDK boot deferral, verified 24.7 s automatic recovery after fault injection, and confirmed live `2500Mb/s Full` link.

