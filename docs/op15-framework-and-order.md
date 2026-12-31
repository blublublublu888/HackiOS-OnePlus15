# 一加15 移植：官方渠道、上游现状、总体框架与修复顺序（2026-12-31）

## 1. 官方渠道（已查证）
- 官方 GitHub 组织 **oosexgang**：`hakios-xnu-kernel`（内核+loader+驱动+Metal，12/26 有更新）、`xnu-hackios-userland`（用户态，12/29）、`xnu-uefi`（12/20）；旧的 `hakios-metal` 已并入内核。
- 官方 Telegram 频道：https://t.me/oosexgangdevs
- Discord：https://discord.com/invite/qmrprqpyW （来自社区站链接，非官方页面确认）
- 社区设备库/论坛：https://hakios-developers.com （Ports / Forks / Docs / Forum / Submit a port；社区维护，非官方）
- 独立新闻/状态站：https://hackios.net （非官方；其状态页说官方域名 `hackios.me` 还在开发中）
- 官方只发源码，**没有**官方“下载包/APK/GSI”；别信收费包。

## 2. 上游现状（2026-12-31 查）
- `oosexgang/hakios-xnu-kernel` 最新提交 12/26；最近重点是 **Arcturus 图形运行时 / Metal / BoardGPU**（12/10–12/14）。它的设备目录只有 `_template`、`qemu-virt`、`redmi-note-10-je`——**没有 OnePlus 15（infiniti）**。README：Darwin 27.2 桌面目前是 SD780G（redwood）软件绘制 `gpu=0`，Metal on Adreno 正在推进。
- **K90 不是上游**：`iola1999/hackios-xnu-kernel-redmi-k90-annibale` 与 `hackios-xnu-userland-redmi-k90-annibale`（分支 `k90-port`）才有完整全功能（v0.3.8：120Hz 硬件渲染、5G/VoNR、WiFi 重连、蓝牙音频、GNSS、NFC、红外、指纹、相机、双系统、TrollStore）。SoC 是 SM8750。从 v0.1.1（11-09 能启动）到 v0.3.8（12-28）约 7 周。
- **byron 的 SM8850（同 SoC）驱动**在 `upstream/HackiOS-byron/patches/hakios/`：0005 WiFi7、0008/0016 基带、0012–0015 相机、0018/0019 传感器、0009 GPU/120Hz/热/电、0010 音频、0011 显示/Metal 等。
- **我们用的底**是 kieled 的分支 `port/infiniti-sm8850`（`upstream/HackiOS-kieled`）：OP15 板级包、WiFi7 完整栈（pcie/peach/apple80211）、display-scan、GPU gen8、haptic、按键等。
- 本地 `upstream/hackios-xnu-kernel` 是 12/19 的旧快照（浅克隆），设备目录里那个 `infiniti` 是**本地加的草稿**，上游没有。

## 3. 框架：每个功能对号入座（先拿现成的，不手搓）
| 子系统 | 从哪里拿（优先级从高到低） |
|---|---|
| 内核/loader 框架 | oosexgang `hakios-xnu-kernel`（上游主线，定期合并进 kieled fork） |
| OP15 板级（引脚/地址/feature） | kieled/hakios-device-infiniti → 我们的 `board.dts`（已加魔方键、启动参数） |
| 显示 / GPU / 120Hz / 热 / 电 | kieled（display-scan、gpu-gen8、ltpo_vrr、热/电）+ byron 0009/0011 + 上游 Arcturus/Metal |
| Metal / 图形运行时 | 上游 `hakios-xnu-kernel` 的 `graphics/arcturus`、`hakios-metal`；`out/mesa/HakiosMetal.mesa`（22.7MB，已按 OP15/Adreno 840v2 编好）、`libvulkan_freedreno_g2.dylib` |
| 用户态 / 注入库 | 上游 `xnu-hackios-userland` + K90 用户态 + AI-1 的 24B119 inj26 + v160 的 libhakios gates（`upstream/infiniti-darwin/patches/libhakios/inject-v65.patch`） |
| WiFi / 热点 | kieled 的 `pcie.c`/`peach_*.c`/`apple80211.c`（WCN7861 完整 station）；固件 6 个已放 `firmware/infiniti/fw/peach/`；byron 0005 备选 |
| 基带数据 | byron 0008/0016（SM8850 mpss/ipa v5.5/pdp/bb_qmux/efs/HakiosBaseband）+ `nx789j-hakios-ios26/patches/xnu-12377/added` 里的原生源（含 bb bridge 等）→ AI-2 的 `modem-sm8850` 分支 |
| 通话 VoLTE/VoNR/IMS/短信 | K90（VoNR/短信）+ byron 0016（CommCenter 4G 数据）；IMS 另做 |
| 相机 / 录像 | byron 0012–0015（SM8850 camera/ISP/CPHY3/AF）+ K90 相机实现 |
| 视频解码 | K90 `docs/analysis/2026-11-05-video-decode.md`（YCbCr 合成 → SW VP9 → Iris + VideoToolbox） |
| 音频/麦克风/听筒/扬声器 | kieled（mic-wcd9395、speaker-tfa9865、adsp/audio）+ byron 0010 |
| 传感器/自动亮度/旋转/空间壁纸 | kieled SSC（adsp/fastrpc/ssc）+ byron 0018/0019；自动亮度需 OPLUS Fusion Light（或裸光感融合）；空间壁纸用加速度+陀螺 |
| 魔方键 / 霍尔 / 震动 | 魔方键已在 kieled（TLMM GPIO97 → HAKIOS_BUTTON_ACTION）；霍尔 BU52053NVX via SSC（#30）；震动 HAP530 HV（kieled 已验） |
| 指纹 / 2D 面容 | K90 的 Touch ID 方案（软件信任，无 Apple SEP）；2D 面容自写 |
| NFC / 红外 / GNSS / USB / 双系统 / TrollStore | K90 全套参考（NFC 门禁卡、红外、GNSS、USB、dual-boot、TrollStore/IPA 安装）；byron 也有 GNSS |
| AOD 1Hz / 无线充电 | 没有现成实现，需要自己做（AOD 面板 LTPO/AOD 专用 mode；无线充电 nu1669 无上游驱动）；放后期 |
| 功耗 | K90 的 0.29W 方案参考 + kieled 的 idle-pause/sleep_stats |

原则：每个子系统先找上表对应的现成实现，只写**板级适配**（地址、引脚、固件、电源、feature 开关）；实在没有现成实现才自己写，并且放到 kieled 的对应同名文件里，方便以后跟上游 rebase。

## 4. 修复顺序（按天）
- **D1（解锁当天）**：原生 GPU/Metal 渲染的桌面——AI-3 做 `system27-prune.apfs --metal` + 把 HakiosMetal 装进 root26 + `gpu=1 metal=1` 的 boot.img；`fastboot boot` → `boot26.py --system ... --root ...`。失败才退回软件渲染的 `out/kieled-24B119/boot.img`。
- D2–D3：亮度、声音/听筒/扬声器、震动、魔方键、加速度/陀螺/光感/接近
- D4–D5：WiFi（固件已备）→ 自动重连；热点（依赖基带）
- D6–D7：蓝牙/蓝牙耳机（A2DP/HFP）、USB 文件传输、NFC、GNSS
- 之后：相机/录像 → 视频解码 → 通话 VoLTE/VoNR/短信 → 指纹/2D 面容 → AOD/120Hz/功耗 → 红外/无线充电/双系统/TrollStore
- 基带（AI-2）与桌面并行：清 20 个未定义符号 → mpss/ipa 通 → 数据 → CommCenter → 通话

## 5. 现在立即做的三件事
1. **AI-3**：系统镜像 `--prune --metal`、HakiosMetal bundle 进 root26、启动参数 `gpu=1 metal=1`、新 boot.img + 上机步骤（原生桌面）。
2. **AI-2**：基带 20 个符号；把上游 oosexgang 的 12/26 之前新提交合并进 kieled fork（保持跟上游）。
3. **AI-1**：24B119 的 libhakios gates（v160 patch：MCProfileConnection/vsync27/iconpool 等）并和 AI-3 对接原生渲染构建。