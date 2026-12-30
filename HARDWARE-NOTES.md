# OnePlus 15 (PLK110) hardware notes — verified values only

Sources: OnePlus 15 OTA payload (17.0.2.301) partitions + DTBO decompile (25,533 lines),
mainline kaanapali FDT, adb live reads, infiniti-darwin device-verified notes, byron live-FDT
cross-check. Every value below carries its source tag.
`🔒 live` = needs one post-unlock FDT pull to be 100% (flagged where it matters).

## SoC / cores
- SM8850 "canoe", soc_id 660, 8× Oryon: 6× Oryon-M (cluster 0, MPIDR 0x000..0x500)
  + 2× Oryon-L Prime (cluster 1, MPIDR 0x10000/0x10100)
- GICv3: dist 0x17000000, redist 0x17080000, size 0x200000, stride 0x40000
- PSCI smc; CPU_SUSPEND(0x4) core retention (byron-proven on this SoC)

## Clocks / power
- GCC 0x100000 (disp_ahb_cbcr +0x27004); dispcc 0x9ba2000 (gdscr +0x9000, ahb +0x80c4)
- RPMh: cmd-db 0x81c60000; RSC drv-2 0x18920000 (tcs-offset 0xd00)
- SCMI perf: shmem pdp_tx 0x81f08100, mailbox 0x19980000, doorbell 0x104
- SPMI v8 arbiter: core 0xc400000, chnl_map 0xc403000, cnfg 0xc42a000, cnfg1 0xc43b000
- TLMM base 0x0f100000 — **0x0f0xxxxx hangs the bus** (pinctrl-canoe quirk)

## Storage / IPC
- UFS 0x1d84000; SMMU apps 0x15000000; SMEM 0x81d00000 (2 MB), lock hwlock3 @0x1f43000
- IPCC 0x1106000; AOSS QMP 0xc300000

## Display
- Panel BOE AD296 1272×2772 DSC cmd 120 Hz (`mdss_dsi_panel_AD296_P_3_A0020_dsc_cmd`)
- MDSS 0x9800000; DSI0 0x9ac0000 (ctrl2/3 @0x9ac0000/0x9ac3000 in DTBO); intf1 0x998f000
- pingpong stride **0x8000** (SM8850 change vs 0x800 on SM8750)
- splash FB 0xFC800000 (43 MB, proven on screen by infiniti-darwin)
- panel reset GPIO, TE GPIO: from DTBO fragments 245/249 (🔒 live check for the active panel cell)

## Touch
- Synaptics S3910 (non-P), TCM over SPI @0x1a80000 (GPI DMA 0x1a00000)
- IRQ GPIO 158, reset GPIO **159** (vs byron 66), enable2v8 via GPIO 71:9
- rx/tx 18×39? (🔒 live: DTBO says 0x12/0x27 = 18/39 ✓ matches)
- device-verified driver: `drivers/touch/synaptics.c` (infiniti-darwin, correct coords v90+)

## GPU — Adreno 840v2
- chipid 0x44050a01 (full fuse id …0a31), gen8_2_1, gmu_chipid 0x08020100
- gpu 0x3d00000, GMU 0x3d37000, gpucc 0x3d90000, cx-misc 0x3d9e000, rscc 0x3d50000,
  gpu smmu 0x3da0000, pdc 0x3d61000, qfprom 0x221c8000
- firmware: gen80200_gmu.bin / sqe.fw / aqe.fw / zap.mbn (staged, sha256 recorded)
- UBWC 6.0 HBB 16; GMEM_PROTECT 0x12000000; pwrlevels 19 (160–1200 MHz), HFI gx_votes cap 16
- A840 deltas vs A830 all applied in `infiniti_gpu.c` (see gpu-chipcheck log)

## Wi-Fi / BT (FastConnect 7800 family)
- CNSS node qcom,cnss-peach@b0000000; driver qca_cld3_peach_v2.ko (WCN7880/81 build);
  kiwi (WCN7850/51) module also present — final chip id via PCI probe (17cb:110e) 🔒 live
- firmware staged: `ota/firmware/wifi/{peach,kiwi,board}` (amss20/bdwlan.elf/phy_ucode/regdb)
- wlan_ko_insmod.sh: `insmod qca_cld3_peach_v2.ko` (odm/bin)
- BT: WCN786x "Ganges"; bt_en PMH0104 GPIO 5, sw-ctrl GPIO 18 (matches byron!);
  UART SE + firmware filename 🔒 live (btfm modules carry no firmware names — userspace/TMEL load)
- BT firmware candidates: not in vendor_dlkm/vendor/modem FAT — likely staged by HAL from
  /vendor/firmware/bt/ at runtime; capture from live device

## Audio
- Codec WCD939x (rx-macro 0x6AC0000, va-macro 0x7660000, tx-macro 0x6AE0000,
  tx-swr 0x7630000 SWRM v2.0, lpi 0x7760000)
- Speakers: dual NXP TFA98xx @0x34/0x35 on **I²C bus 0** (qupv3_se0; live-verified i2c-0-0034/0035),
  reset GPIO 2 — byron's i2c13/reset-10 wiring must be swapped
- Also present in DT: WSA884x ×4 on SoundWire (wsa/wsa2 macros) — alternate panel-variant amps
- ADSP: dual-image PAS — adsp_dtb PAS 0x24 @ 0x0a138000 (512 KB), adsp PAS 1 @ **0x9F300000,
  80 MB** (0x05000000) — differs from byron (0xa1400000/85.5 MB)
- Amp calibration: `tfa98xx.cnt` (odm/firmware, archived)
- Mic: WCD939x codec-reset GPIO 161 (same as byron, 🔒 live)

## Modem / cellular
- SM8850 PAS @ 0x04080000; fw: amss.bin/amss20.bin + modem.mdt/b00-b27 (77 MB extracted)
- rf_config/rffe 80+, mcfg_hw/sw; IPA v5.5 (fw_ipa_gsi_5.5_p.elf in modem imagefs)
- **NEVER touch LUN 5** (sdf): modemst1/2, fsg, fsc = IMEI + RF calibration

## Sensors / misc
- ADSP SSC hub: 102 JSON configs extracted; byron proves 9/9 streams on same SoC
- Compass: ak0991x via SSC; mag cover detect MKH100A (OPLUS) GPIO 98? (DTBO: mag_irq 0x62=98)
- Hall/magic-button: gpio-keys GPIO 97, code 0x2df, wakeup, debounce 32 ms
- NFC: qcom,sn-nci nq@28 on **I²C-21** (qupv3_se21), IRQ 75 / VEN 34 / CLKREQ 35 / VBAT 174 —
  identical pins to NX789J → `redwood_nfc.c` portable
- Charging: SMB1501 ×2 (I²C-25 @0x68/0x69) + CPS4061 @0x30; wireless NU1669 @0x36;
  no discrete fuel gauge — battery SOC from ADSP battmgr (MCA path excluded for this device)
- Haptics: pmih010x **SoundWire** swr_haptics (rx_swr_haptics @f0170220) — not SPMI
- Fingerprint: OPLUS UFF, SPI, IRQ GPIO 99 / reset GPIO 82; QSEE TA uff_face/uff_gx (archived)
- Satellite messaging: oplus_satellite present (pmh0110 GPIOs 7/8/9/10) — later
- IR: oplus,kookong_ir_core → /dev/oplus_consumer_ir — later

## Boot chain
- UEFI: Project-Aloha oneplus-plk110 (KaanapaliPkg), FD 0xFF300000-ish (board.dts fd-base
  🔒 live), DisplayDxe+DisplayCaller ON, ClockDxe/UFSDxe/OplusStorageDxe dispatch-skipped
- BootShim → xnuloader payload @0xF0000000 (64 MB)
- Framebuffer-select board matching (splash base), bootargs ≤337 bytes (v73 lesson)
- A/B slots; loader to idle slot; IBootControl AIDL for in-Android switching
