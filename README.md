# HackiOS-OnePlus15 (infiniti)

Run iOS 26 natively on the **OnePlus 15 (PLK110)** — Snapdragon 8 Elite Gen 5 (SM8850 "canoe"),
Adreno 840v2, BOE AD296 1272×2772 @120 Hz, Synaptics S3910 touch. **RAM-only**: every boot is
`fastboot boot` + `xnuloader`; nothing is ever written to your phone's storage unless you
explicitly choose the dual-boot carve (step 4, requires root, fully reversible).

> Status: **pre-hardware**. Kernel (18.4 MB), UEFI (3.0 MB) and xnuloader (81 KB) all build on
> Linux/WSL; driver bring-up plan + staged patches are ready. Verified references: [HackiOS-byron]
> (Xiaomi 17 Max, same SM8850, Wi-Fi 7 / BT / 5G / cameras / sensors proven) and
> [infiniti-darwin] (OnePlus 15, Home Screen v160 proven).

> **[招募 / Contributing]** 过年前冲刺日用：认领任务见 [Issues](https://github.com/blublublublu888/HackiOS-OnePlus15/issues)（WiFi / 基带 / 相机 / 用户态 / 双系统 / 测试）与 [RECRUIT.zh-CN.md](RECRUIT.zh-CN.md)。

## Why this might be the easiest HackiOS port yet

| Shared with Xiaomi 17 Max (byron) | Value |
|---|---|
| SoC | SM8850 "canoe" (soc_id 660) — identical |
| GPU | Adreno 840v2, chipid 0x44050a01, gen80200 firmware |
| Wi-Fi | WCN786x "peach" on PCIe0, qca_cld3_peach_v2 |
| BT | WCN786x "Ganges" UART + LPASS SoundWire |
| Modem | SM8850 PAS @ 0x04080000 + IPA v5.5 |
| ADSP | dual-image PAS (dtb 0x24 + adsp 1), GLINK/QRTR/GPR |
| Kernel | XNU 12377.121.6 + HackiOS overlay, iOS 26.6.2 userland |

Only the **board wiring** differs from byron: ADSP carve (0x9F300000/80 MB), touch reset
(GPIO 159), speaker bus (I²C0, TFA98xx @0x34/0x35 + reset GPIO 2), charging (SMB1501 ×2
SuperVOOC — no discrete fuel gauge; battery comes from ADSP battmgr), haptics (SoundWire
`swr_haptics`, not SPMI). Every one of those deltas is catalogued in
`logs/byron-vs-op15-audit.txt` with a per-driver porting verdict.

## Repository layout

```
drivers/            100-file XNU driver set (this port's core work)
  infiniti_*.c      ADSP / CPU(SCMI) / GPU / modem / audio — addresses fixed for OnePlus 15
  wifi_peach.c      WCN786x Wi-Fi 7 bridge (from byron, board-agnostic parts)
  HakiosBaseband*   native CommCenter baseband stack (from byron)
  adsp_sensors.c    9/9 sensor streams (from byron)
  synaptics_s3910.c touch (device-verified on OnePlus 15 by infiniti-darwin)
scripts/
  make-infiniti-board.py   generates the kernel board package (board.dts + soc.dtsi)
  stage12i.py              byron-patch path rewriter (drivers/board → bsd/dev/board)
  extract-*.py             OTA / EROFS / DTBO extraction tooling
logs/               every finding, audit and runbook (see below)
patches/            staged byron kernel patches 0001-0019 (path-rewritten for our tree)
```

Key documents:
- `logs/op15-unlock-playbook.txt` — **the runbook**: unlock → first probe → desktop → staged
  peripherals → dual-boot carve → relock
- `logs/byron-porting-lessons.txt` — everything byron taught us (SCMI domain-map bug, 23G90
  build fixes, GPU Metal numbers)
- `logs/byron-vs-op15-audit.txt` — hardware delta audit, per-driver porting verdicts
- `logs/op15-flash-relock-guide.txt` — LUN map, never-touch list, relock procedure
- `logs/infiniti-drivers-check-v2.txt` — driver hygiene report (73 keep / 27 moved out)

## Build (WSL2/Ubuntu 22.04, also works on Linux/Intel Mac)

```sh
# 1. Assemble the XNU tree (Apple xnu-12377.121.6 + HackiOS overlay/patches)
git clone --bare --filter=blob:none https://github.com/apple-oss-distributions/xnu.git /tmp/xnu-mirror
cd hackios-xnu-kernel/kernel && ./assemble.sh --from /tmp/xnu-mirror /root/xnu-12377-hakios

# 2. Kernel (LLVM toolchain + theos iPhoneOS16.5 SDK)
export XNU_SRC=/root/xnu-12377-hakios XNU_CLANG_DIR=/usr/lib/llvm-21/bin
export XNU_SDK_VERSION=16.5 DARWIN_SDK=/path/to/theos/sdks/iPhoneOS16.5.sdk
./build.sh -j$(nproc)
#   → BUILD/obj/DEVELOPMENT_ARM64_BCM2837/mach.development.bcm2837 (18.4 MB)

# 3. Loader
export PATH=/usr/lib/llvm-21/bin:$PATH    # clang 14 miscompiles the loader (fixup bug)
../../arch/arm64/boot/build.sh            # → loader.efi (81 KB)

# 4. UEFI (Mu-Silicium infinitiPkg)
cd Mu-Silicium && python3 build_uefi.py -d infiniti -r RELEASE
#   → Build/infinitiPkg/RELEASE_CLANGPDB/FV/SILICIUM_UEFI.fd (3.0 MB)
```

Known build fixes (all applied in `scripts/`): strlcat shim for host SETUP tools, clang-14
loader fixup bug, mipisyst/brotli/libspdm/libfdt sub-dep fetch, Mu_Basecore git-init for
patch application, `DEVICE_STATE_PLATFORM_MODE_8/9/10` defines.

## First boot after unlock

```sh
adb reboot bootloader
fastboot boot SILICIUM_UEFI.fd          # UEFI: stripes on screen, xnuloader on USB
# then: stage kernel + root payload via xnuloader, `oem run`
```

RAM-only recovery: hold power 10 s. Nothing flashed.

## What works elsewhere (by-SoC evidence), what we're porting

| Subsystem | Evidence | Port status |
|---|---|---|
| Display 60 Hz + touch | infiniti-darwin v160 (this exact phone) | driver in tree |
| GPU Metal | byron 0009/0011 (same GPU) | A840 bring-up done, staged |
| Wi-Fi 7 | byron 0005 (same chip) | `wifi_peach.c` merged, firmware staged |
| Bluetooth A2DP | byron 0006 | patch staged, board wiring pending live FDT |
| 5G/LTE data | byron 0008+0016 (same modem) | patches staged |
| Sound (TFA98xx + WCD939x) | byron 0010 (same amp family) | bus numbers to be swapped |
| Cameras 4/4 | byron 0012-0015 (Titan 1080) | framework port, sensor drivers to write |
| Sensors 9/9 | byron 0018/0019 | patch staged |

## Contributing

Issues with logs > guesses. Boot log format: xnuloader USB + `swaplog=1`. PRs against the
staged patch series (`patches/`) with one subsystem per patch. Join the discussion in Issues —
the porting plan has explicit `help-wanted` items (camera sensor drivers, BT UART mapping,
haptics SoundWire).

## License / credits

Driver code carries its upstream licenses (HackiOS/byron/infiniti-darwin authors, UniXNU,
iceland). Apple XNU under APSL. **Bring your own**: iOS IPSW, device firmware extracted from
your own phone, theos SDK. No Apple or OnePlus proprietary files are included in this repo.
