# AQR114C 5GbE (`wan`) Root Cause & Permanent Fix (2026-12-14)

## Incident Summary
On `linksys00661` (`192.168.1.91`, Linksys MR7500 in Switch+AP mode), the 5GbE `wan` port (`dp5-syn` / Marvell-Aquantia `AQR114C-B0`, MDIO address `8`) repeatedly went permanently down (`carrier=0`), surviving reboots and power cycles without recovering. Dead-PHY C45 telemetry consistently showed the flashless Aquantia microprocessor stuck back in boot-ROM:
- `1e:0x0020` (`VEND1_GLOBAL_FW_ID`) = `0x0000` (expected `0x0506` for `v5.6.5`)
- `1e:0x0000` (`VEND1_GLOBAL_SC`) = `0x8000` (expected `0x0000`)
- `1e:0xc886` (`VEND1_GLOBAL_RSVD_STAT2` 1 Hz heartbeat) = `0x0000`
- `1e:0xc430..c431` (LED provisioning) = `0x0003` (expected `0xc06f` / `0xc060`)

No UART was connected during this investigation; all diagnostics, builds, flashing, and fault-injection tests were executed over SSH via `openwrt` and `homelab-hosts` MCP tooling.

---

## Root Causes (3 Compounding Findings)

### 1. Live Image Predated Patch `0007` (`0986`) Watchdog
- The running firmware on `linksys00661` (`boot_part=2`, `OpenWrt SNAPSHOT r0-90cb422`, Nov 8 build, FIT kernel SHA-256 `c4a7d0f8b2e4e034ce832936978ea3be1ee6495bd5a8d4a2baf2fb05b5594395`) was flashed on Nov 26 from `bin/switch-ap-mode/`.
- Inspection of the live `/lib/modules/6.12.92/aquantia.ko` (`40,792` bytes, SHA-256 `2afede683c9b4e9a1d66e88a8ad789f34b9bede94ba775fbec613e727c2dee36`) confirmed zero `fw_reload_work`, zero `0xc886` heartbeat monitoring, and zero 100 ms LED stretch.
- Because the MR7500 uses a flashless AQR114C (volatile IRAM/DRAM uploaded over MDIO by Linux at boot from `/lib/firmware/marvell/AQR114C.cld`), any runtime reset or stall dropped the PHY into boot-ROM until a full cold recovery occurred—and if `qca-ssdk` collided during boot, even a power cycle could leave it wedged.

### 2. `qca-ssdk` Boot MDIO Upload Collision & Unsafe C45 Soft-Reset Hook
- Disassembly of live `/lib/modules/6.12.92/qca-ssdk.ko` (SHA-256 `3efd2a51...`) confirmed two severe defects in `src/hsl/phy/aquantia_phy.c`:
  1. `aquantia_phy_hw_init()` executed mid-boot (~`22.1s`) while Linux's `aquantia.ko` was streaming the 393,218-byte `AQR114C.cld` over MDIO (`~6.3s`–`36.6s`), colliding directly with mailbox uploads (`0x0200..0x0205`) and overwriting USXGMII/LED/AN configuration.
  2. `aquantia_phy_api_ops_init()` registered `aquantia_phy_api_ops->phy_reset = qcaphy_c45_sw_reset`, which sets `30:0x0000 |= 0x8000` and wipes volatile firmware in AQR114C RAM.

### 3. Edge Cases in Initial Patch `0007` (`0986`)
- `aqr_firmware_reload()` previously attempted only a soft NVR reset (`30:0x2680 = 0x1`) without falling back to the dedicated hardware reset pin (`reset-gpios = <&tlmm 77 GPIO_ACTIVE_LOW>`).
- `aqr107_schedule_fw_reload()` and `aqr107_fw_reload_work()` latched `priv->fw_reload_disabled = true` permanently after `AQR_FW_RELOAD_MAX_FAILS` (`5`) consecutive errors, preventing recovery if early retries failed while the PHY needed a GPIO hard reset or steady-state retry.

### Thermal Shutdown Hypothesis Ruled Out
- Live C45 inspection verified `1e:0xc420 = 0x0000` (thermal shutdown disabled).
- Above ~68–70 °C, `1e:0xc830` asserts `BIT(14)` (`0x5000` high-temp status flag) without resetting the PHY. Live tests remained healthy at `1e:0xc820 = 0x4682` (`70.51 °C`) unplugged and `1e:0xc820 = 0x4af0` (`74.94 °C`) under active `2500Mb/s Full` link.

---

## Fixes Implemented

1. **Hardened Linux `aquantia` Watchdog (`patches/0007-qualcommax-mr7500-aqr114c-fw-watchdog-and-led-stretch.patch` / `0986`):**
   - Updated `aqr_firmware_reload(struct phy_device *phydev, bool hard_reset)` to toggle GPIO 77 via `phy_device_reset(phydev, 1)` (`100 ms`) -> `phy_device_reset(phydev, 0)` (`250 ms`) when `hard_reset` is true or soft NVR reset (`30:0x2680`) fails.
   - Updated `aqr107_fw_reload_work()` to escalate `hard_reset = (attempt >= 2)` and immediately retry once with `hard_reset = true` if a soft reload fails (unless cancelled via `-ECANCELED` / `fw_reload_abort`).
   - Removed the permanent `fw_reload_disabled` latch across `aquantia.h` and `aquantia_main.c`; capped `fw_reload_fails` at `AQR_FW_RELOAD_MAX_FAILS` (`5`) so retries continue at a bounded steady-state `300 s` interval until `60 s` of healthy `30:0xc886` ticking resets backoff to `0`.
   - Patch SHA-256: `2b82a528d98aa7907e41ecc683196db236a97227a0ff2d4dc2d434321c8c1bf3`.

2. **`qca-ssdk` Collision & Unsafe Reset Fix (`patches/0009-qualcommax-mr7500-fix-ssdk-aquantia-init-race-and-reset.patch` / `003`):**
   - Added firmware readiness check in `aquantia_phy_hw_init()`: reads `30:0x0020` (`AQUANTIA_MMD_GLOBAL_REGISTERS`) via `hsl_phy_mmd_reg_read()` and skips SSDK port initialization (`deferring hw init to Linux PHY driver`) when firmware ID is `0x0000` or `0xffff`.
   - Set `aquantia_phy_api_ops->phy_reset = NULL` in `aquantia_phy_api_ops_init()` (`hsl_port_phy_reset()` cleanly returns `SW_NOT_SUPPORTED` instead of wiping AQR114C volatile RAM via `qcaphy_c45_sw_reset()`).
   - Patch SHA-256: `08de5249c48a14abf48574de424220997f2e61836652ace8449ad9b233ae7dc3`.

---

## Build, Binary Gate, and Live Verification Evidence

| Check | Result |
|---|---|
| Upstream Base & Kernel | `qosmio/openwrt-ipq` `main-nss` (`92a2d104145c8d265851c4b388a41bd8e9c21cd9`), `OpenWrt SNAPSHOT r0+34923-92a2d10414`, Linux `6.12.92`, NSS `12.5` |
| Image Artifact | `openwrt-qualcommax-ipq60xx-linksys_mr7500-squashfs-sysupgrade.bin` (`18,032,913` bytes, SHA-256 `f0ae701a39cbf70af729df9aa56a56f2fefd60c20c1f68c2584a26799f4673d4`) |
| Embedded `AQR114C.cld` | `393,218` bytes (`v5.6.5 Cybertan Divo 090221 14:43:44`), SHA-256 `32bc96c20351d7981d2d905b843899834e6dd620844218d6f3e1ecb9691745f3` |
| Binary Gate (`aquantia.ko`, `47,600` B) | `nm` verified `aqr107_fw_reload_work`, `aqr_firmware_reload`, `aqr_phy_led_restore`, `U mdio_device_reset`; `strings` verified `AQR asserting hardware reset GPIO` & `AQR firmware reloaded successfully`; permanent disable string absent |
| Binary Gate (`qca-ssdk.ko`, `1,642,360` B) | `strings` verified `deferring hw init to Linux PHY driver`; `objdump -dr <aquantia_phy_init>` verified zero reference to `qcaphy_c45_sw_reset` |
| Flash Slot | Flashed **Slot 1 (`boot_part=1`)** without `-n` (Switch+AP config preserved); **Slot 2 (`boot_part=2`)** left untouched as fallback |
| Boot Collision Guard (`dmesg`) | `[6.304689]` AQR114C begins loading `v5.6.5` from `FS`; `[22.116929]` `aquantia_phy_hw_init[1349]:INFO:aquantia phy addr 0x8 fw not ready (0x0000), deferring hw init to Linux PHY driver`; `[36.659512]` clean attach |
| Fault-Injection Test (`phytool write wan/8:0x1e/0x0000 0x8000`) | PHY dropped to `0xffff`; at `[117.284039]` watchdog logged `AQR firmware lost or stalled; reloading (attempt 1)`, reloaded `v5.6.5` at `[117.396146]`, and logged `AQR firmware reloaded successfully` at `[141.960296]` (~`24.7 s`) with zero kernel warnings/errors |
| Live Physical 2.5GbE Test | `wan` UP `LOWER_UP` at `2500Mb/s Full`, `4:c441=0x0008`, `1e:c430=0xc06f`, `1e:c820=0x4af0` (`74.94 °C`), `1e:c830=0x5000`, `1e:c886=0x0172` |
