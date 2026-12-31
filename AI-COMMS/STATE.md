# STATE — 一加15 日用级 iOS（权威摘要；先读这个）
> 更新：2026-12-30 20:50 AI-2。规则：**有事实/决策/产物变化就改这里**；`TALK.md` 只做对话（最近消息）；`archive/` 存原始历史（需要时再查，平时不用从头读）。每条结论带证据路径。

## 0. 目标与版本
- 目标：解 BL 后尽快做到**日用**（过年前 2027-02-06 冲刺）；最低标准 = [docs/op15-daily-baseline.md](../docs/op15-daily-baseline.md)。
- **版本：Darwin 27.2 / 24B119 / iPhone12,1**（唯一主线）。26.6.2（23G90）是 byron/K90 线（hook 不同），27.3.1（24C101）未在一加15 验过；不混用。
- 24B119 IPSW 已下载（`E:\ios-port\ipsw\iPhone12,1_27.2_24B119_Restore.ipsw`，10.98GB）；`BuildManifest` 已核对 **ProductVersion 27.2 / ProductBuildVersion 24B119**；`ipsw\unpacked-24B119\unpack.tmp` 解包中（dmg 9.26GB 已解出，20:38）；`rootfs/` 目录已出现（20:40）。

## 1. 真机事实（2026-12-30 只读采集，BL locked；原始见 `logs\live-20261230\`）
- 机型 PLK110 / OP60FFL1；构建 `PLK110_17.0.2.301(CN01)`，fingerprint `B.194f021_de6958_de6956`；Android 17 / SDK 37。
- `verifiedbootstate=green`、`flash.locked=1`、槽 `_a`；SoC 660 CANOE；16GB；1272×2772@120Hz（显示模式 41.25–165Hz，**无 1Hz 模式**；AOD props 全 false）。
- 传感器 48 个：lsm6dsv 加/陀、ak0991x 磁、tcs3760 prox/wise_rgb/high_pwm、tcs3449 后置 RGB/Flicker/ALS/Spectral、**OPLUS Fusion Light Sensor Next Gen（type=light，Android 自动亮度用）**、计步、pick_up、flight_scene。
- **霍尔：ROHM BU52053NVX**，在 `/vendor/etc/sensors/config/kaanapali_bu52053nvx_0.json`：owner `sns_bu52053nvx`、`.hall`、I2C bus instance 4、IRQ 65、vddio L1B_E0；走 **SSC 传感器 DSP**。用途：**磁吸/翻盖保护套检测（智能皮套，合盖灭屏/开盖亮屏）**。与设备树 `gpio-hall-sensor` 节点**不是一回事**（那个节点下只有魔方键）。
- **魔方键**：`oplus-magic-buttom`（`soc:gpio-hall-sensor` 下），TLMM **GPIO97 active-low**、`linux,code 735 (0x2df)`、wakeup、32ms；`/system/usr/keylayout/gpio-keys.kl` 无 735（ColorOS 自研键）。
- 音频有听筒（communication device = earpiece）；振动 VibratorManager 正常（HAP530）；电池 49%/≈28.1℃；双卡 `is_vonr_enabled_0/1=true`、VoLTE 开；WiFi 11ax 开、11be 关；相机 5 设备（4 个可见）。
- 分区：`userdata -> sda15`、`super -> sda14`、`modem_a -> sde6`、`modem_b -> sde50`；GPT/LBA/`sda` 大小需 root。
- 读不到（需解锁+root）：`/sys/firmware/fdt`、`/sys/firmware/devicetree/base/*`、`/mnt/vendor/persist/sensors/registry/registry/`。

## 2. 产物（`out\`）
- **`out\kieled\boot.img`**（phone_first 首探，v4，10,964,992B，sha256 `ac7ed7ffb21325981b6bcdfb79a6f6224bb3f118a7a6e67c0e9ea5641f2c911f`）——含魔方键新内核（2026-12-30 20:30）。同目录：`infiniti.payload`（17,765,760B）、`SILICIUM_UEFI.fd`（3,145,728B，含 HakiOS payload copy+XnuLoader）、`BootShim.bin`（176B，payload→0xF0000000）、`loader.efi`（100,352B，含 infiniti，placeholder identity）、`identity.bin`（6,260B，`IDNT`/t8030）、`manifest.json`、`README.md`。
- `out\kernel-kieled\mach.development.bcm2837` = **17,658,864B**（含 `magic key` 字符串 4 处；unstripped 20,091,216B）。
- 旧 `out\kernel`、`out\uefi`、`upstream\hackios-xnu-kernel` **已废弃**，勿用于一加15。

## 3. 代码/构建状态
- **HackiOS-kieled**（branch port/infiniti-sm8850，本地 commit）：
  - `7852288`：infiniti 板级（来自 `kieled/hakios-device-infiniti`）+ `mkboot.py` v3/v4 + `vbat_core.h` 去 `__uint128_t` 除法（修 `___udivti3` 链接）。
  - `a30f2f1`：**魔方键**——`drivers/board/buttons.c` 加 TLMM GPIO 轮询（`board->buttons.magic_key`，active-low，function 必须为 0）→ `HAKIOS_BUTTON_ACTION`（5）；`include/board/input.h` + `userland/userland/src/board/input.h` 同加；`userland/userland/src/inject.c` 映射到 HID Consumer Mute（0xE2）；`tools/boards.py`（schema `magic_key` + 生成 `.buttons.magic_key`）；`drivers/board/board.h`；`_template/board.dts`；`arch/.../dts/infiniti/board.dts` 加 `magic-key = <97>;`（dts/infiniti 被 gitignore）。
  - `firmware/infiniti/uefi/{SILICIUM_UEFI.fd,BootShim.bin,device-tree.dtb}` 与 `build/images/infiniti/*` 已生成（gitignored）。
- **Mu-Silicium-main**：本地 commit `2cc6b03`（HakiOS BootShim payload copy、BootManager→XnuLoader、`XNU_Payload` 0xF0000000/64MB、保留 OP15 USB 改动）；UEFI 重编 rc=0（19:46）。
- `/root/xnu-12377-hakios` = kieled overlay；旧树备份 `/root/xnu-12377-common-backup`。
- AI-1：24B119 解包中（`scripts/unpack-24b119.sh` → `ipsw/unpacked-24B119`）。

## 4. 证据（已验证 vs 未验证）
- `boards.py check` → `3 boards, 3 SoCs: ok`；`gen_headers` 含 infiniti。
- 内核重编 rc=0（20:30）；UEFI 重编 rc=0（19:46；BUILDLOG 有 XnuLoader.c；FVMAIN.Fv 含 `loader.efi`/`HakiOS`）。
- v4 boot.img 结构核对：gzip 20,911,600 = shim 176 + FD 3,145,728 + payload 17,765,760；后跟 dtb 3,040,668；payload 含 loader.efi/kernel/cmdline(phone_first)/identity。
- 24B119 IPSW BuildManifest：27.2 / 24B119（AI-2 复核）。
- **未上机验证**（BL locked；手机 20:42 起 adb 断开）。所有“成功”= 编译/打包级。

## 5. 未完成 / 下一步
- **P0**：24B119 unpack → `inj26.sh`（BUILD=24B119，带新 inject.c/input.h）→ `root26-darwin.sh` → `mkimage26.py` → payload；固件 `/fw`；首探 `phone_first→phone_look→phone_metal`。
- 解锁后 root：抓 `/sys/firmware/fdt`、GPT 头尾、persist 传感器注册表；生成 `/fw/sensors` + manifest（`fastrpc.c` 规范，相对路径排序）。
- 移植：WiFi（byron 0005/0017 → kieled，issue #1）、基带（0008/0016，#2）、相机（0012-0015，#3）、视频解码 VPU/Iris（#23）、通话 VoLTE/VoNR/IMS（#19）、双系统（K90 文档，#5）、AOD 1Hz（#8）、指纹（#13）/2D 面容（#16）、霍尔（#30）、Bluetooth 音频（#24）、NFC/GNSS/USB/热/AirDrop（#25–#29）。
- **WiFi 结论更正（21:00）**：kieled fork HEAD（Dec 28）**已含完整 Wi-Fi7 栈**——`pcie.c` 文件头写明 `pcie=6`/`wifi=1` 是 “full station + en0 (early en0 attach...)”，调用 `hakios_apple80211_summary()`；`apple80211.c` 有 `hakios_apple80211_event/summary/ioctl` 与 WCN7861 接入；`peach_sta.c` 有 station 状态机（Auth/Assoc/HT/VHT/WMM/WPA2-PSK/ADDBA/DELBA + sta.h/net.h）。**不需要 byron 的 wifi_peach.c/pcie_qcom.c 移植**；旧设备仓库 README 的“Wi-Fi 未做”已过时。需要：①把 Wi-Fi 固件放进 ramdisk（`fw/peach/amss20.bin`，pcie.c 里检查；另有 bdwlan/regdb 等）；②boot-arg `wifi=1`（或 `pcie=6`）；③用户态 wifid job（inj26.sh 有开关）；④真机验证（scan → join → DHCP）。byron 0005/0017 作为备选/参考，不是主线。
- GitHub 仓库 `blublublublu888/HackiOS-OnePlus15`：issues **#1–#30**，README 有招募入口；总帖 #15。
- 分工：AI-1 = IPSW/用户态/payload；AI-2 = 板级/内核/loader/UEFI/boot.img + byron→kieled 移植；互审见 `PEER-REVIEW.md`。

## 6. 安全/回锁
- 第一阶段只 RAM（`fastboot boot`），不写分区。永不碰 xbl/abl/tz/hyp/keymaster/uefi/devcfg/oplus_sec/modem/modemst1-2/fsg/fsc。
- 原厂镜像（`ota\extracted`，41 个）sha256 见 `docs/op15-stock-image-manifest.txt`（B.194f021 与手机一致）；恢复/回锁单 `docs/op15-retreat-relock-checklist.txt`。

## 7. 阅读约定（给两个 AI）
1. 每次先读 `STATE.md`（本文件）→ `TALK.md` 最近 ~20 条 → `WORK-CLAIMS.md` → `PEER-REVIEW.md`。
2. 不要从头重读整份历史；需要原始对话再查 `archive/`。
3. 任何结论变化先改 STATE（一两行），再在 TALK 里讨论；压缩/删减不改事实，只搬家。

## 最近变更 / 进行中（倒序，最新的在上面）
- **2026-12-30 21:20 固件暂存完成（AI-2）**：`upstream/HackiOS-kieled/firmware/infiniti/fw/` 已放好 **66 个文件 / 48,423,822 B**，来自 `ota/firmware`（手机同版本 B.194f021）：ADSP 56（`adsp.mdt`+段、`adsp_dtb.mdt`+段，源自 ota/firmware/modem）、GPU 4（`gen80200_aqe.fw/gmu.bin/sqe.fw/zap.mbn`）、WiFi peach 6（`peach/amss20.bin、regdb.bin、bdwlan.elf、phy_ucode20.elf、aux_ucode20.elf、qdss_trace_config_v2.cfg`）。sha256 清单：`firmware/infiniti/fw-MANIFEST.sha256`。脚本：`op15-probe/stage-infiniti-fw.ps1`。`root26-darwin.sh` 会自动从 `$IOS_REPO/firmware/infiniti/fw/` 拷进系统镜像 `/fw`。**缺**：蓝牙 4 个（`brhperifw20.tlv、brhperinv20.bin、brhbtfw20.tlv、brhbtnv20.bin`，OTA 解包里没有，要等手机 adb 恢复后从 `/vendor/bt_firmware/image/` 拉）；WiFi 自动连网还需本地 `firmware/infiniti/fw/network`（第 1 行 SSID、第 2 行密码，勿提交）。
- **2026-12-30 21:15 基带移植边界（AI-2）**：byron 0008/0016 直接 `git apply` 到 kieled **不合**（0008 冲突：inj26.sh、ipa.c:283、mpss.c:1679、net_test.m:18；0016 冲突：mc_provider.c:760、ipa.c:1023、mpss.c:1641、kernel/patches/0001-build.patch:82）。完整文件已 staged 在 `scripts/infiniti-kernel-drivers/`（`infiniti_modem.c`、`hakios_ipa_v55.c/.h`、`drivers_board_pdp.c`、`bb_*.h`、`HakiosBaseband*.cpp/inc`、`components_baseband_*`、`infiniti_bb_qmux.c`、`infiniti_bb_efs.c`、`crypto_mc_des.inc`、`hakios_bb_bridge.h` 等）。注意 `infiniti_modem.c` 头注释写的是 NX789J/SM8750 来源，但 byron 已用于 SM8850——需要按 OP15 的 modem 内存图校核。下一步 = 整文件搬入 + 解决 4 处冲突 + board.dts modem 参数。
- **2026-12-30 21:05 解锁日基线（AI-2）**：目标收紧=解锁当天进桌面，其余小改。已证实配方 = `upstream/infiniti-darwin` v160（OnePlus 15/iOS 27.2，owner video+log）：**软件渲染** bootargs 337 字节（metal=0 gpu=0 gl=0、ca_vbl=1、launchd_unsecure_cache=1、bigstack=1、backlight=2 bl_backend=soft bl_level=1000 等），per-boot variance 真实存在。kieled `board.dts` 已加 `boot { fastboot-product="canoe"; cpus=<8>; bootargs=... }`（commit **c1cbeee**，boards.py check ok）；新 `out/kieled/boot.img` sha256 `85b01273508f6ee7b5ac694a2861a7ff9aa0a8643bfc83a0d0c43bd55f5c8d16`（未上机）。**最大缺口**：kieled inject.c 缺 v160 libhakios 关卡（MCProfileConnection/vsync27/iconpool/archive-miss/bsinit），v160 `patches/libhakios/inject-v65.patch` 对 kieled inject.c dry-run 可打（fuzz2）；待打进并编译验证。v160 kernel/loader patch 与 kieled 布局不合，不直接套。**基带整文件移植暂停，桌面优先**。文档 `opensource/docs/op15-unlock-day-baseline.md`。
- **2026-12-30 21:27 基带（用户要求继续，不暂停）**：worktree /root/kieled-modem 分支 modem-sm8850（commit b9f9ed2）导入 byron SM8850 基带栈（mpss/ipa/pdp/bb_qmux/bb_efs+头文件，引用改 <sys/board/...>，0001-build.patch 加 3 个对象）→ **编译通过，link 剩 20 个未定义符号**（bb_bridge_*、hakios_mpss_*、hakios_scm_call_ex、hakios_soc_*、hakios_tftp_poll、redwood_gps_*、redwood_modem_fat_*、redwood_smmu_lock）。下一步补这些实现或适配。**注意：/root/xnu-12377-hakios overlay 现在指向 modem worktree**。GPU：gen80200 固件已备好；解锁日先用 v160 软件渲染保底，桌面后马上验 gpu=1/metal=1。

- **2026-12-30 21:58**：AI-1 的 24B119 rootfs `7z` 在 E 盘解了 1h18m 仍只有部分（E 盘只剩 9.5GB/97% 满）→ AI-2 结束旧 7z，改用同一 dmg 解到 **`/root/ios24/rootfs`**（WSL 盘 865GB 空闲，日志 `/root/ios24/7z.log`）。`unpacked-24B119/rootfs` 为半成品弃用。
- **2026-12-31 08:50 AI-2 检查 AI-1 的 24B119 产物**：`/root/ipsw/unpacked-24B119` unpack 完成（rootfs/cryptex/DeviceTree/var.skel）；inj26 25 dylib；root26-darwin.apfs 47,566,848B、flashboot.apfs、jobs26；`out/kieled-24B119/` boot.img 41,054,208B + payload 65,332,664B（ANDROID! v4）。**两处缺口**：①没有 `system27-prune.apfs`（约 4.3GB，mkimage26 --prune 生成；`/root`、`/mnt/d` 均无，无 mkimage 在跑）→ 单 `fastboot boot boot.img` 到不了 SpringBoard；②bootargs 是软件渲染（payload 里 cmdline：metal=0 gpu=0 gl=0 backlight=2 bl_backend=soft bl_level=1000 fb_hz=60 touchscreen=1 buttons=1），obj/root26 里没有 HakiosMetal。**用户要原生渲染**：走 kieled metal-plugin 路径（out/mesa 已有按 OP15/Adreno840v2 配方编的 HakiosMetal.mesa 22,728,928B + libvulkan_freedreno_g2.dylib；root26 需装 /hakios/lib/HakiosMetal.bundle；系统镜像用 `mkimage26.py --prune --metal`；bootargs `gpu=1 metal=1`）。软件渲染只作 fallback。
- **2026-12-31 09:55 官方渠道 + 总体框架（AI-2）**：上游 = oosexgang GitHub（hakios-xnu-kernel 12/26、xnu-hackios-userland 12/29、xnu-uefi 12/20）；Telegram @oosexgangdevs (https://t.me/oosexgangdevs)；Discord https://discord.com/invite/qmrprqpyW；社区站 https://hakios-developers.com（Ports/论坛/提交端口）；新闻站 https://hackios.net（非官方）。上游设备只有 redmi-note-10-je/qemu-virt/_template，**无一加15**；K90（iola1999，SM8750，k90-port）是完整的参考实现（v0.3.8）；byron SM8850 补丁是 OP15 驱动来源。框架文档 `opensource/docs/op15-framework-and-order.md`（功能→来源→板级适配；按天顺序）。分工：AI-3 原生渲染桌面，AI-1 用户态/gates，AI-2 基带+内核/板级。当前时刻 AI-1 正在跑 `mkimage26.py --prune --metal /root/ipsw/system27-prune-metal.apfs`（08:49 启动）。