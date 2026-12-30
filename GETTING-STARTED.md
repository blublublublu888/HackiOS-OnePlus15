# Getting started (for collaborators)

## What you need
- OnePlus 15 (PLK110, China) or CPH2747 global on PLK110 hardware
- WSL2 Ubuntu 22.04 (or any Linux), ≥40 GB free, clang-21 (`apt install llvm-21`), theos with
  iPhoneOS16.5 SDK, `git`, `python3`, `erofs-utils` (build 1.9+ from source), `android-tools`
- Your own iOS 26.6.2 (23G90) IPSW and your own firmware extract from your phone
- Patience for staged bring-up: default bootargs keep **everything off**, you turn things on
  one boot-arg at a time and read logs

## Repo assembly order
1. `hackios-xnu-kernel` (public) — kernel base
2. `kernel/assemble.sh` — builds the xnu-12377-hakios tree from Apple's release
3. Apply `patches/` series (staged, path-rewritten for the assembled tree; 0005 kernel-side
   already applied in our tree — see `logs/`)
4. `scripts/make-infiniti-board.py` → generates `arch/arm64/boot/dts/infiniti/{board.dts,soc.dtsi}`
5. `tools/boards.py check && tools/boards.py gen` — board table
6. `kernel/build.sh` → `mach.development.bcm2837`
7. `arch/arm64/boot/build.sh` (clang-21!) → `loader.efi`
8. Mu-Silicium `infinitiPkg` → `SILICIUM_UEFI.fd`

## Working rules (learned the hard way across byron/infiniti-darwin/NX789J)
- **Never copy board values between phones** — same SoC ≠ same wiring. The audit doc lists
  every byron→infiniti delta with a verdict.
- boot-args ≤337 bytes; default everything off; one flag per boot.
- Each subsystem: a probe boot-arg that stops at stage N and dumps registers
  (`dadagpu=1..4`, `mpss_probe`, `adsp_step`) — the last log line is the diagnosis.
- Log everything, claim only what logs prove (infiniti-darwin's evidence rule).
- After unlock, first command is `adb pull /sys/firmware/fdt` — the live device tree is the
  ground truth for every GPIO/bus left marked 🔒 live in HARDWARE-NOTES.md.

## Where the upstreams live
- HackiOS-byron (Xiaomi 17 Max, same SM8850): github.com/DannerTomas/HackiOS-byron
- infiniti-darwin (this phone, Home Screen v160): waliur29/infiniti-darwin
- hackios-xnu-kernel (public kernel base): HackiOS org
- UniXNU-iceland (OnePlus Pad 3 Pro, same GPU/Wi-Fi, macOS): reference
- NX789J port (SM8750): reference for NFC driver + modern recipes
