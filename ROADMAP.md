# Roadmap — OnePlus 15 HackiOS port

Legend: 🔒 needs unlocked bootloader · 🧪 needs device logs · ✅ buildable offline today

## Phase 0 — offline (done / in progress, no phone needed)
- [x] SoC facts table (hakios_soc.c infiniti_facts, 20 fields, cross-checked 3 sources)
- [x] Kernel toolchain end-to-end (xnu-12377.121.6 assembled, built 18.4 MB)
- [x] Loader build (clang-21; clang-14 fixup bug documented)
- [x] UEFI infinitiPkg build (Mu-Silicium; sub-dep fetch scripts)
- [x] 100-file driver set, hygiene-audited (27 wrong-chip drivers quarantined)
- [x] GPU A830→A840 conversion (14 register/table changes + gen80200 firmware naming fix)
- [x] byron patch series staged + path-rewritten; 0005 Wi-Fi kernel side applied
- [x] Firmware staging: gen80200 GPU ×4, Wi-Fi peach/kiwi dual set, TFA98xx cal, UFF TA
- [x] OTA extraction tooling (payload 8.9 GB streaming, EROFS 1.9.4, ext4 debugfs, DTBO→DTS)
- [ ] libhakios userland gates build (make-v160.py flow, needs iOS 26.6.2 IPSW inputs)
- [ ] boot-ios.img composition (kernel + root.apfs + loader.efi packing)

## Phase 1 — first light 🔒🧪 (day 1 after unlock)
- [ ] Capture live FDT + dmesg + getprops (one-time archive)
- [ ] UEFI on device: screen + xnuloader USB enumeration
- [ ] Kernel boots to launchd; touch works (infiniti-darwin v90 recipe)
- [ ] **Desktop: Home screen, colored icons, Settings** ← milestone 1

## Phase 2 — GPU 🔒🧪
- [ ] `dadagpu=1..4` staged probes (registers dump on failure)
- [ ] `gpu=1 metal=1` → Spotlight Metal (v160 recipe)
- [ ] SpringBoard Metal (metallib memory-neutral staging — the open problem upstream too)
- [ ] 120 Hz presentation investigation (publish works, present capped ~60 fps)

## Phase 3 — network stack 🔒🧪 (unlocks everything else)
- [ ] PCIe0 link + `pcie_wifi=4` survey (byron 0005)
- [ ] Wi-Fi connect, DHCP, Safari (byron numbers: 43 BSS, 0 drops)
- [ ] **Apple ID login → App Store** (coreauthd stand-in + FairPlay route) ← milestone 2
- [ ] Wi-Fi 7 DMA slab (byron 0017) for sustained throughput

## Phase 4 — comms 🔒🧪
- [ ] BT: `bt=2 bt_delay=4`, UART SE from live FDT, firmware naming from device logs
- [ ] Modem: `modem=1` MPSS/RMTFS/TFTP + IPA v5.5 (byron 0008/0016)
- [ ] SMS + cellular data + status bars
- [ ] VoLTE/IMS (byron deferred this too — known hard)

## Phase 5 — multimedia 🔒🧪
- [ ] ADSP boot (11 steps, GLINK/QRTR/GPR), ACDB load
- [ ] Speaker: TFA98xx on I²C0 (swap byron's i2c13/reset-10 wiring) + WCD939x mic
- [ ] Camera: Titan 1080 framework (byron 0012-14) + OnePlus 15 sensor drivers
  - IMX688 main / OV32C4C front / S5KJN5 ultrawide / OV32C4C depth — sensor-specific work
- [ ] Haptics via SoundWire swr_haptics (not byron's SPMI variant)

## Phase 6 — daily-driver polish 🔒🧪
- [ ] Battery/charging via battmgr (MCA excluded); SuperVOOC protocol later
- [ ] NFC (qcom,sn-nci @0x28 — pin-compatible with NX789J driver)
- [ ] Sensors 9/9 + auto-rotate + raise-to-wake (byron 0018/19)
- [ ] WeChat/QQ via App Store original + TrollStore routes
- [ ] Widgets (white-wall gate — upstream unsolved)

## Phase 7 — permanence 🔒🧪 (only after ≥1 week stable desktop)
- [ ] Android root + f2fs online shrink + GPT carve (darwin/darwin_var/darwin_nvram)
- [ ] APFS data volume (annfs-to-apfs)
- [ ] xnuloader to idle boot slot + IBootControl slot switching
- [ ] OTA survival plan (full-OTA overwrites idle slot → reflash loader after updates)
- [ ] Relock procedure documented (restore GPT/partitions/vbmeta first)

## help-wanted (explicit)
1. **Camera sensor drivers** for IMX688/OV32C4C/S5KJN5 on Titan 1080 — biggest remaining
   engineering block; byron's framework makes this tractable but each sensor needs its
   register sequences from Android kernel sources of the OnePlus 15.
2. **BT UART mapping** — needs one live-FDT pull to pin the SE + GPIOs.
3. **SpringBoard Metal staging** — memory-neutral metallib path (unsolved upstream; the
   12 GB window trick from byron 0017 may be applicable since OnePlus 15 has ≥12 GB free).
4. **VoLTE/IMS** — byron proved data; voice needs IMS stack work.
