# HackiOS-OnePlus15（infiniti）—— 一加15 原生跑 iOS

在**一加15（PLK110）**上原生运行 iOS 26 —— 骁龙 8 Elite Gen 5（SM8850 "canoe"）、
Adreno 840v2、BOE AD296 1272×2772 @120Hz、Synaptics S3910 触摸。
**纯内存运行**：每次开机都是 `fastboot boot` + `xnuloader`，不写手机存储；
只有当你主动选择做双系统分区（第 4 阶段，需 root，可完全恢复）时才会动存储。

> 当前状态：**上机前阶段**。内核（18.4MB）、UEFI（3.0MB）、xnuloader（81KB）已全部在
> Linux/WSL 上编译成功；移植计划 + 分阶段补丁就绪。已验证参照：
> [HackiOS-byron]（小米 17 Max，同款 SM8850，WiFi7/蓝牙/5G/摄像头/传感器全部真机跑通）
> 与 [infiniti-darwin]（一加 15 本机，v160 已进桌面）。

## 为什么这可能是最省力的一台 HackiOS 移植

| 与小米 17 Max（byron）共有 | 值 |
|---|---|
| SoC | SM8850 "canoe"（soc_id 660）——完全相同 |
| GPU | Adreno 840v2，chipid 0x44050a01，gen80200 固件 |
| Wi-Fi | WCN786x "peach"，PCIe0，qca_cld3_peach_v2 |
| 蓝牙 | WCN786x "Ganges" UART + LPASS SoundWire |
| 基带 | SM8850 PAS @ 0x04080000 + IPA v5.5 |
| ADSP | 双镜像 PAS（dtb 0x24 + adsp 1），GLINK/QRTR/GPR |
| 内核 | XNU 12377.121.6 + HackiOS overlay，iOS 26.6.2 用户态 |

与 byron **只有板级接线不同**：ADSP 内存（0x9F300000/80MB）、触摸 reset（GPIO 159）、
扬声器（I²C0，TFA98xx @0x34/0x35 + reset GPIO 2）、充电（SMB1501×2 SuperVOOC，无独立
电量计，电量走 ADSP battmgr）、震动（SoundWire swr_haptics，非 SPMI）。每个差异都在
`docs/byron-vs-op15-audit.txt` 里逐条列了移植判定。

## 仓库结构

```
drivers/            100 文件 XNU 驱动集（本移植的核心工作）
  infiniti_*.c      ADSP / CPU(SCMI) / GPU / 基带 / 音频 —— 地址已按一加15 修正
  wifi_peach.c      WCN786x WiFi7 桥接（from byron）
  HakiosBaseband*   原生 CommCenter 基带栈（from byron）
  adsp_sensors.c    9/9 传感器（from byron）
  synaptics_s3910.c 触摸（infiniti-darwin 真机验证）
scripts/            OTA/EROFS/DTBO 提取工具 + 板级包生成 + 补丁路径重写
docs/               全部结论、审计、runbook（见下）
patches/            byron 补丁系列 0001-0019（已按我们内核树重写路径）
```

关键文档：
- `docs/op15-unlock-playbook.txt` — **执行手册**：解锁 → 首探 → 桌面 → 逐级开外设 → 双系统 → 回锁
- `docs/byron-porting-lessons.txt` — byron 教会我们的一切
- `docs/byron-vs-op15-audit.txt` — 硬件差异审计 + 每个驱动的移植判定
- `docs/op15-flash-relock-guide.txt` — LUN 布局、绝对不碰清单、回锁流程

## 编译（WSL2/Ubuntu 22.04）

```sh
# 1. 组装 XNU 源树
git clone --bare --filter=blob:none https://github.com/apple-oss-distributions/xnu.git /tmp/xnu-mirror
cd hackios-xnu-kernel/kernel && ./assemble.sh --from /tmp/xnu-mirror /root/xnu-12377-hakios

# 2. 内核（LLVM 工具链 + theos iPhoneOS16.5 SDK）
export XNU_SRC=/root/xnu-12377-hakios XNU_CLANG_DIR=/usr/lib/llvm-21/bin
./build.sh -j$(nproc)          # → mach.development.bcm2837 (18.4MB)

# 3. loader（必须 clang 21 —— clang 14 有 fixup bug 编不过）
../../arch/arm64/boot/build.sh # → loader.efi (81KB)

# 4. UEFI
cd Mu-Silicium && python3 build_uefi.py -d infiniti -r RELEASE
```

已知构建坑（全部有修，见 scripts/）：host 工具缺 strlcat、clang-14 loader fixup、
mipisyst/brotli/libspdm/libfdt 子依赖拉取、Mu_Basecore 需 git init 才能打补丁、
DeviceStateLib 缺 MODE_8/9/10 宏。

## 解锁后第一启动

```sh
adb reboot bootloader
fastboot boot SILICIUM_UEFI.fd     # 屏幕彩条 + xnuloader USB 枚举
```
RAM-only 恢复：长按电源 10 秒。什么都不刷。

## 各子系统证据等级

| 子系统 | 证据来源 | 移植状态 |
|---|---|---|
| 显示 60Hz + 触摸 | infiniti-darwin v160（就是这台手机）| 驱动已入树 |
| GPU Metal | byron 0009/0011（同 GPU）| A840 化完成，已 staged |
| WiFi 7 | byron 0005（同芯片）| wifi_peach.c 已合并，固件已 staged |
| 蓝牙 A2DP | byron 0006 | patch staged，接线待真机 FDT |
| 5G/LTE 数据 | byron 0008+0016（同基带）| patches staged |
| 声音 | byron 0010（同功放家族）| 待换总线参数 |
| 摄像头 4/4 | byron 0012-0015（Titan 1080）| 框架移植，传感器驱动待写 |
| 传感器 9/9 | byron 0018/0019 | patch staged |

## 参与贡献

Issue 里带日志 > 猜测。日志格式：xnuloader USB + `swaplog=1`。PR 按 patch 系列走，
一个子系统一个 patch。`help-wanted`：摄像头传感器驱动、BT UART 接线、SpringBoard Metal
staging、VoLTE/IMS。

## 许可与致谢

驱动代码沿用上游许可（HackiOS/byron/infiniti-darwin 作者、UniXNU、iceland）。
Apple XNU 按 APSL。**自带**：iOS IPSW、你自己手机提取的固件、theos SDK。
本仓库不含任何 Apple 或一加专有文件。
