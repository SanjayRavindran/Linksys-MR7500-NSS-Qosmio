# Linksys MR7500 — Upstream OpenWrt `main` (`6.18+`) + NSS 12.5 Migration & `@rea` Plan

**Last updated:** 2026-12-14
**Goal:** Eliminate dependency on `qosmio/openwrt-ipq` by building a clean, self-maintained repository directly on vanilla upstream `openwrt/openwrt` `main` (Linux `6.18+`), porting only the **IPQ6018 / Linksys MR7500** hardware layer + Qualcomm **NSS 12.5** (`qca-nss0-retail-12.5.bin`, frozen as the final NSS version for IPQ6018), performing complete `@rea` reverse engineering across all 21 hardware/firmware blobs, and replacing unsigned structured Wi-Fi Board Data Files (BDFs) with auditable open-source definitions.

> [!IMPORTANT]
> **Microcode / ASIC Policy:** Unsigned ASIC or DSP microcode (`phy/AQR114C.cld` Marvell DSP/SerDes firmware and `nss/{ifpp,ipue,ofpp,opue}.bin` EIP-197 VLIW crypto microcode) and signed firmware (`0_SBL1`, `0_DEVCFG`, `0_QSEE_trustzone`, `0_RPM`, `0_APPSBL_uboot`, `qca-nss0-retail-12.5.bin`, `q6_fw.mdt`/`m3_fw.mdt`, `amss.bin`/`m3.bin`) are **study-only via `@rea`**, NOT re-implemented from scratch. Only **unsigned structured configuration data** (Wi-Fi BDFs `bdwlan.b11`, `bdwlan.ba4`, `board-2.bin`) plus all Linux kernel/OpenWrt drivers, feeds, and DTS are open source-as-code targets.

---

## 1. Current Baseline Snapshot (2026-12-14)

- **Live Device (`linksys00661`, `192.168.1.91`, Switch+AP mode):**
  - **Slot 1 (`boot_part=1`, Active):** `OpenWrt SNAPSHOT r0+34923-92a2d10414`, `Linux 6.12.92`, NSS `12.5` (built from `qosmio/openwrt-ipq` `main-nss` `92a2d104145c8d265851c4b388a41bd8e9c21cd9`).
  - Image artifact: `openwrt-qualcommax-ipq60xx-linksys_mr7500-squashfs-sysupgrade.bin` (`18,032,913` bytes, SHA-256 `f0ae701a39cbf70af729df9aa56a56f2fefd60c20c1f68c2584a26799f4673d4`).
  - Active `patches/` fixes verified via binary gate, `24.7 s` fault-injection recovery, and live `2500Mb/s Full` `wan` link (`4:c441=0x0008`, `1e:c430=0xc06f`, `1e:c820=0x4af0` / `74.94 °C`):
    - `0007-qualcommax-mr7500-aqr114c-fw-watchdog-and-led-stretch.patch` (v3, SHA-256 `2b82a528d98aa7907e41ecc683196db236a97227a0ff2d4dc2d434321c8c1bf3`): GPIO 77 `phy_device_reset()` fallback + unbounded steady-state `300 s` retries.
    - `0009-qualcommax-mr7500-fix-ssdk-aquantia-init-race-and-reset.patch` (SHA-256 `08de5249c48a14abf48574de424220997f2e61836652ace8449ad9b233ae7dc3`): `qca-ssdk` `003` — skips `aquantia_phy_hw_init()` when `30:0x0020` is `0x0000`/`0xffff` and sets `phy_reset = NULL`.
  - **Slot 2 (`boot_part=2`, Untouched Fallback):** Still holds the Nov 8/26 image (`c4a7d0f8...`); **pending 24–72 h burn-in** before mirroring the verified Slot 1 build to Slot 2.
- **Build Host:** `ubuntu-gpu-docker` (`192.168.1.15`, 16 cores, 60 GiB RAM, `gcc-14`/`g++-14` wrappers in `$HOME/.local/openwrt-hostcc`, `qosmio` build tree at `/home/zero/openwrt-mr7500-build`).
- **Repositories:**
  - **Legacy Archive (Qosmio-based):** `https://github.com/SanjayRavindran/Linksys-MR7500-NSS-Qosmio` (tagged `v2026.12-qosmio-6.12.92-final`).
  - **New Upstream Repo (to become main upon Phase 7 completion):** `https://github.com/SanjayRavindran/Linksys-MR7500-OpenWrt-NSS`.

---

## 2. Upstream `openwrt/openwrt` `main` Delta (`ff8b0ea7cf`, Linux `6.18`)

- Upstream `openwrt/openwrt` `main` (`target/linux/qualcommax/Makefile`) uses **`KERNEL_PATCHVER:=6.18`** and **already includes `Device/linksys_mr7500`** (`target/linux/qualcommax/dts/ipq6018-mr7500.dts`, `image/ipq60xx.mk`).
- Upstream replaced `qca-ssdk` + `qca-nss-dp` with mainline `CONFIG_QCOM_PPE` / `CONFIG_QCOM_EDMA` / `CONFIG_PCS_QCA_UNIPHY` / `CONFIG_QCA807X_PHY`.
- Upstream `ipq6018-mr7500.dts` still has two hardware defects that our MR7500 DTS layer must carry:
  1. `qca8075` and `lan1..lan4` still specify `qsgmii` instead of `psgmii` (`switch_mac_mode = MAC_MODE_PSGMII`).
  2. `aqr114c` still binds `nvmem-cells = <&aqr_fw>` (`mtd9` OEM `v5.4.B`) instead of forcing `/lib/firmware/marvell/AQR114C.cld` (`v5.6.5`).

---

## 3. Complete Inventory of `blobs/` & `@rea` Classification (21 Files)

| Category | Files in `blobs/` | Auth / Format | Plan Action |
|---|---|---|---|
| **5GbE PHY Firmware** | `phy/AQR114C.cld` (`393,218` B) | **Unsigned** (ARC IRAM `0x40000000` + DRAM `0x3FFE0000`, CRC-16) | **Study-only (`@rea`)**: document ARC reset/stall paths, `30:0xc886` heartbeat, `30:0xc420`/`0xc830` thermal logic, USXGMII C37 AN (`4:0xc441`), and LED provisioning (`30:0xc430..c43a`). |
| **EIP-197 Inline Crypto Microcode** | `nss/ifpp.bin` (`12 KB`), `ipue.bin` (`6 KB`), `ofpp.bin` (`6 KB`), `opue.bin` (`4 KB`) | **Unsigned** VLIW microcode | **Study-only (`@rea`)**: understand packet parser/engine offload capabilities and driver register contracts. |
| **NSS Coprocessor Firmware** | `nss/qca-nss0-retail-12.5.bin` (`862 KB`), `qca-nss0-stock-11.5.bin` (`848 KB`) | **Signed** (QSEE, UBICOM32 ELF/MBN) | **Study-only (`@rea`)**: diff `11.5` vs `12.5` symbols; document frozen `12.5` `nss_if_msg` ABI, ring layouts, pbuf sizing, and PPE/EDMA expectations. |
| **SoC Boot Chain** | `boot/{0_SBL1, 0_DEVCFG, 0_QSEE_trustzone, 0_RPM, 0_APPSBL_uboot}.bin`, `0_CDT.bin` | **Signed** (`0_CDT` metadata) | **Study-only (`@rea`)**: document QSEE SCM call table, memory carveouts (TZ/NSS/Q6/ramoops), CPR/clocks, U-Boot `boot_part`, and GPIO 75/77 resets. |
| **Wi-Fi SoC & Radio Firmware** | `wifi/IPQ6018/{q6_fw.mdt, m3_fw.mdt}`, `wifi/QCN9074/{amss.bin, m3.bin}` | **Signed** (QSEE) | **Study-only (`@rea`)**: map WMI/CE ring/IRQ contracts (including `ce3` behavior) and `nss_wifili` offload ABI. |
| **Wi-Fi Board Data Files (BDFs)** | `wifi/IPQ6018/{bdwlan.b11, board-2.bin}`, `wifi/QCN9074/{bdwlan.ba4, board-2.bin}` | **Unsigned** structured calibration/config tables | **`@rea` + Open Source-as-Code:** decode fields into structured source + deterministic `board-2.bin` builder verified bit-for-bit identical first. |

---

## 4. Master Phased Execution Plan (AI-Assisted Timelines)

```mermaid
flowchart LR
    P0["Phase 0 (Done)<br/>Commit, Tag, Push &<br/>Rename Legacy / Create New Repo"] --> P1["Phase 1 (2-4d)<br/>Full @rea of All 21 Blobs<br/>(Signed + Unsigned)"]
    P0 --> P2["Phase 2 (3-5h)<br/>OpenWrt main (6.18)<br/>No-NSS Baseline"]
    P2 --> P3["Phase 3 (1-2d)<br/>qca-ssdk + qca-nss-dp<br/>+ skb_recycler on 6.18"]
    P3 --> P4["Phase 4 (2-3d)<br/>NSS 12.5 Core<br/>(drv, ecm, clients, cfi)"]
    P4 --> P5["Phase 5 (2-3d)<br/>ath11k_nss on<br/>6.18+ mac80211"]
    P1 --> P6["Phase 6 (0.5-1d)<br/>Open Wi-Fi BDF<br/>Source & Builder"]
    P5 --> P7["Phase 7 (1d + 72h Soak)<br/>CI Binary Gates &<br/>Primary Repo Cutover"]
    P6 --> P7
```

### Phase 0 — Freeze Baseline, Push Fixes, Rename Legacy Repo & Create Upstream Repo *(Completed 2026-12-14; Slot 2 mirror pending 24–72 h burn-in)*
- Sync docs + Patches `0007` v3 & `0009` into `Linksys-MR7500-NSS`, tag `v2026.12-qosmio-6.12.92-final`, push to GitHub.
- Rename `SanjayRavindran/Linksys-MR7500-NSS` -> `SanjayRavindran/Linksys-MR7500-NSS-Qosmio`.
- Create `SanjayRavindran/Linksys-MR7500-OpenWrt-NSS` seeded with this master plan and current verified docs.
- *Remaining burn-in action:* After 24–72 h clean physical runtime on Slot 1, mirror the verified `6.12.92` build to Slot 2 as a permanent dual-slot fallback.

### Phase 1 — Deep `@rea` Reverse Engineering of All 21 Blobs *(2–4 active AI days)*
- Run structured REA/Ghidra sessions on `.15` (`/home/zero/rea-projects/`):
  - **1A (`AQR114C.cld`):** Disassemble ARC IRAM/DRAM; catalog every reset/watchdog trigger writing `30:0x0000`, `30:0xc886` heartbeat loop, `30:0xc420`/`0xc830` thermal handlers, USXGMII C37 AN, and LED state machine.
  - **1B (`boot/`):** QSEE SCM calls, TZ/NSS/Q6 memory map, `0_DEVCFG`/`0_RPM` clocks, U-Boot `boot_part` & hardware reset behavior.
  - **1C (`nss/`):** `qca-nss0-retail-12.5.bin` vs `11.5` diff, UBICOM32 `nss_if_msg` ABI, ring descriptors, pbuf sizing, EIP-197 microcode parser/crypto capabilities.
  - **1D (`wifi/`):** IPQ6018 WCSS Q6 + QCN9074 `amss.bin`/`m3.bin` WMI/CE (`ce3`) contracts, `nss_wifili` offload rings, BDF schema decode.
- **Deliverable:** Per-subsystem `@rea` specifications under `docs/rea/` in `Linksys-MR7500-OpenWrt-NSS`.

### Phase 2 — Vanilla `openwrt/openwrt` `main` (`6.18`) Baseline Without NSS *(3–5 active hours)*
- Pin upstream `openwrt/openwrt` `main` (`6.18`) + official feeds only (`packages`, `luci`, `routing`).
- Port MR7500 DTS fixes (`psgmii` for `qca8075` & `lan1..lan4`, drop `nvmem-cells = <&aqr_fw>`), Aquantia `0983`/`0986` patches, and `ath11k_ahb` `ce_irq_lock` (if still needed on `6.18` backports).
- **Exit Gate:** Boots on Slot 1 (`6.18`), all 4 LAN ports (`psgmii`), `wan` 2.5G/5G + fault-injection watchdog recovery, and 2.4/5/6 GHz Wi-Fi. *(Slot 2 preserves proven `6.12.92` NSS fallback.)*

### Phase 3 — Self-Hosted `qca-ssdk`, `qca-nss-dp` & `skb_recycler` on Linux `6.18` *(1–2 active AI days)*
- Stand up our trimmed `feeds/mr7500-nss/` inside the new repo (no `qosmio` feed dependency), baking in Patch `0009` (`003-aquantia-avoid-fw-upload-collision-and-unsafe-reset.patch`) from day one.
- Port IPQ6018-only `skb_recycler` + NSS/clock/reserved-memory DTS overlay, disable conflicting mainline `QCOM_PPE`/`QCOM_EDMA` cleanly for NSS builds, and fix `6.12 -> 6.18` netdev/phylink/timer API shifts in `qca-ssdk` and `qca-nss-dp`.
- **Exit Gate:** `qca-ssdk.ko` + `qca-nss-dp.ko` load cleanly on `6.18`; 4× LAN `psgmii` + `wan` 2.5G/5G passing traffic; fault-injection self-healing passes.

### Phase 4 — Port NSS 12.5 Core (`drv`, `ecm`, `clients`, `cfi`, `sqm`) to Linux `6.18` *(2–3 active AI days)*
- Trim the `06xx` kernel hook patches strictly to MR7500 features (core ECM, bridge/VLAN filtering, qdisc, IPv6/PPPoE/crypto as needed; drop IPQ807x/IPQ50xx and unused tunnel modules).
- Port `qca-nss-drv`, `qca-nss-ecm`, `qca-nss-clients` (`bridge-mgr`/`vlan-mgr`/`qdisc`), `qca-nss-cfi`, `nss-ifb`, and `sqm-scripts-nss` in `feeds/mr7500-nss/` against `6.18` netfilter/nf_conntrack/bridge/rtnl APIs, cross-checked with Phase 1C ABI findings.
- **Exit Gate:** `qca-nss0-retail-12.5.bin` initializes cleanly, pbufs allocate, wired 2.5G/5G `iperf3` offloads in hardware with near-0% CPU load and zero warnings.

### Phase 5 — Port `ath11k_nss` Offload onto Upstream `6.18+` `mac80211` Backports *(2–3 active AI days)*
- Extract only `subsys/` + `ath11k/` NSS patches (dropping `ath10k/`), integrate `ath11k_ahb` `ce_irq_lock`, and rebase onto upstream OpenWrt `main`'s `mac80211` backports.
- **Exit Gate:** 2.4/5/6 GHz radios run with `nss_wifili` offload enabled, multi-client `iperf3` throughput verified, responsive `hostapd`/LuCI `/ubus`, zero `ce3` hangs or panics.

### Phase 6 — Open Wi-Fi BDF Source-as-Code & Deterministic Builder *(0.5–1 active AI day)*
- Store decoded `IPQ6018` (`bdwlan.b11`) and `QCN9074` (`bdwlan.ba4`) BDFs as human-readable structured config + deterministic `board-2.bin` packer.
- **Exit Gate:** Bit-for-bit identical SHA-256 rebuild against extracted stock/open BDFs first, followed by live 3-band RF & throughput validation.

### Phase 7 — Automated Binary Verification Gates, 72 h Soak & Primary Repo Cutover *(1 active day + 72 h passive soak)*
- Wire mandatory binary verification gates (`nm`, `strings`, `objdump -dr`, `unsquashfs`) for `aquantia.ko`, `qca-ssdk.ko`, `qca-nss-drv.ko`, `ath11k.ko`, and `AQR114C.cld` directly into `scripts/build.sh` (supporting both `switch-ap` and `router` profiles).
- Execute full hardware test matrix (TC-01..TC-10) + 72 h continuous soak + cold power-cycle verification.
- Flash **both Slot 1 and Slot 2** with the verified upstream `6.18+` NSS `12.5` image and promote `Linksys-MR7500-OpenWrt-NSS` as the primary repository.

---

**Total Estimated Active AI-Assisted Engineering Time (Phases 1–7):** **~9–14 active days** (plus passive burn-in/soak windows).
