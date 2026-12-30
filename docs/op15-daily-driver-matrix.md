# 一加15 日用级 iOS —— 功能矩阵、修法与优先级
2026-12-30 20:10 · 目标：**过年前（2027-02-06 前后，约 5 周）日用**

> 路线决策：**主攻 Darwin 27.2 / 24B119 / iPhone12,1 用户态**。原因：kieled 的上游 fork 就是在这套上对一加15 真机验证的（显示/GPU/音频/传感器等），inj26.sh 也内置 24B119 的 hook 地址；byron/K90 的 26.6.2（23G90）配方是另一条线，不混用、不双线烧人力。27.3.1（24C101）只做对照，不进主线。
>
> 证据规则：写“已验证”必须有一加15 真机日志；上游（kieled=一加15，byron=小米17 Max 同 SM8850，K90=红米 K90）的结论算“上游已验证”，移植到我们这里仍要复验。

## 0. 事实核对（先说实话）
- **本地 K90 仓库（iola1999/hackios-redmi-k90-annibale，README v0.3.8）明确写：FairPlay / App Store ❌ 不列入项目目标**，应用走 TrollStore（本地 IPA/tipa）。你提到“K90 能在 App Store 下载、登录账号”——这与本地 v0.3.8 的 README 不符，可能是更新的版本或别的仓库/分支；把来源发我，我按那个对齐。**在拿到真机证据前，我们不把 App Store 写进过年前承诺**（要 FairPlay/DRM，不是小工程）。
- **人脸解锁**：一加15 没有 Face ID 的结构光/TrueDepth 硬件，**原生 Face ID 不可能**；但 **2D 面容快速解锁**（前置摄像头出流 + iOS Vision 的人脸检测/比对 + 类似 K90 Touch ID 的“软件信任”解锁 hook）是可行目标，**和指纹并行做**。它不冒充原生 Face ID，安全等级与 K90 的 Touch ID 同类（软件信任、无结构光活体）；前置摄像头出流依赖相机栈（byron 0012-0015 移植）先跑通。
- **超声指纹**：K90 用“软件信任”路线做到了 Touch ID；byron 没做；一加15 是 OPLUS UFF（SPI，IRQ 99/reset 82，TA uff_face/uff_gx 已备）。这是独立大工程，排 P3。
- **游戏 120 帧**：K90 有《王者荣耀》渲染 RCA（docs/analysis/2026-12-08-rca-g37-honor-of-kings-rendering.md），说明它验证过；kieled 目前只验到“Metal/Turnip + SpringBoard 流畅”，**没有**一加15 上《王者荣耀》120 帧的证据。要按 K90 的 Mesa/Turnip/收帧路径逐项对齐。
- **灵动岛**：kieled 已有 `components/island/inject_island.c`（MobileGestalt 回答 DeviceSupportsDynamicIsland=yes，`island_px=TOP,WIDTH,HEIGHT`，默认 8,230,88，`island=0` 关闭）。这是“常驻胶囊+活动时展开”的标准 iOS 行为；“不用时完全隐藏、用时再出现”需要在它基础上加一个“仅在有活动时显示”的 hook——小改动，P1。

## 1. 功能矩阵（按用户给的优先级；P0 必须最先）
| 功能 | 现状/证据 | 怎么修（来源→落点） | 优先级 | 依赖/风险 |
|---|---|---|---|---|
| 桌面/系统服务 | kieled 上游真机验证 SpringBoard、主屏小组件（27.2 24B119） | 走 24B119：`unpack.sh`→`inj26.sh`→`root26-darwin.sh`→`mkimage26.py`→payload；我们已备 v4 boot.img 打包链 | **P0** | 必须 24B119 IPSW（已找到直链）；用户态是 AI-1 的线 |
| 显示 120Hz | kieled 已验证 120Hz DPU13 双 pipe 硬件扫描、背光 DCS | 已在内核/板级；`display_probe/fb_scan` 验证；无需新代码 | **P0** | 首探用 `phone_first`（背光关），进桌面用 `phone_metal` |
| GPU / Metal | kieled 已验证 Adreno 840v2 Gen8（0x44050a01）、HFI、Turnip A840+metal2vulkan、HakiosMetal | 已在内核/板级 `gpu=1 metal=1`；按 kieled 的 GPU 固件 staging（gen80200_*） | **P0** | 游戏 120fps 需按 K90 的渲染路径补测 |
| 灵动岛 | kieled `inject_island.c`（island_px=8,230,88；island=0 关）；默认常驻胶囊、有活动展开 | 启用 libhakios-island.dylib；要“不用时隐藏”：hook SBSIsSystemApertureAvailable/activity 状态，仅活动时显示（P1，小工程） | P1 | 需要 SpringBoard 版本（24B119） |
| 功耗/睡眠 | kieled：6×Oryon + PSCI deep idle、sleep_stats、PosterKit idle-pause、screen-off DDR/SSC、GPIO 唤醒；K90 实测待机 0.29W | 用 kieled 的 `sleep_stats` / 24B119 的 idle-pause；测锁屏整夜掉电；对比原厂 | P1 | 需要上机实测；WiFi/BT 功耗项随外设走 |
| 电量/充电 | kieled：battery-uefi 2S 遥测已验；byron 有电量计+充电；OP15 无独立电量计（ADSP battmgr），SuperVOOC 私有协议未做 | 先用 kieled 的 battery-uefi（`battery=1`）；SuperVOOC/无线充另做（见下） | P1 | 无线充电见 P3 |
| 亮度/自动亮度 | kieled：DCS 背光 + `inject_brightness`（滑条+Auto-Brightness 开关）+ tcs3760 ALS（SSC）；byron 有平滑自动亮度 | 启用 `inject_brightness.c`；验证 ALS→自动亮度 →Night Shift；无新内核 | P1 | 需 `/fw/sensors` |
| 音质/音量 | kieled 已验证双 TFA9866 扬声器 + WCD9395 AMIC1 + AudioReach GPR；byron 有 24MHz timebase/音量调校 | 用 kieled 的 `speaker-tfa9865`+`mic-wcd9395`；音量键由 buttons 已验证；音质对齐 byron/K90 的增益表 | P1 | 需 TFA98xx 容器进 /fw |
| 加速度/陀螺/光感/接近 | kieled 真机验证 7 个 SSC 传感器（lsm6dsv、ak0991x、tcs3760 ALS+prox、计步、拾起）；byron 有 9/9、自动旋转、抬手亮屏 | 用 kieled adsp=1 sensors=1 + FastRPC/sensorspd；**把 /fw/sensors 注册表+manifest 打好**；开 Source（自动旋转/抬手/自动亮度）由用户态组件管 | **P0**（传感器打包） | 缺 persist registry（要 root 抓）；manifest 未生成 |
| 按键（电源/音量） | kieled 已验证 buttons-pmic（PON + PMH0101 音量键） | 已在内核；`buttons=1` | P0 | 已验 |
| 魔方键（Plus Key / magic button） | DTBO `oplus-magic-buttom`：gpio-hall-sensor 下，gpios TLMM 0x61（GPIO97，active-low）、linux,code 0x2df、wakeup、debounce 32ms；kieled 的 buttons 只做 SPMI 键 | 内核：在 buttons 驱动加 GPIO97 轮询/中断，报一个自定义 HID key；用户态：hook 成 iOS Action Button/静音切换（Shortcuts 或 ringer mute） | P1 | 需全新小驱动 + 用户态映射；先做“单击=静音切换” |
| AOD 1Hz | kieled：`ltpo_vrr` boot-arg（AD296 LTPO VRR 遥测）、PosterKit idle-pause；**未见 AOD 成品**；K90 有 AOD 相关（docs 提到 Aurora/AOD） | 内核：AOD 进入时把面板切 1Hz + 只刷必要区域；用户态：SpringBoard 常亮显示（AOD）开关；参考 K90 的 AOD/亮度实现 | P2 | 屏幕 LTPO 支持；需真机调 |
| 5G / 短信 / 信号 | kieled 无基带（mpss.c 是 SM7325）；byron 0008/0016 SM8850 真机验证（IPA v5.5、CommCenter、数据/SMS、双卡）；K90 到 5G/VoNR | 移植 byron 的 mpss/ipa/pdp/HakiosBaseband/inject_bb 到 kieled；OP15 modem 固件 1219 文件已备；`mpss_probe=1→3` → `modem=1` → CommCenter | P1 | 独立大工程；VoNR/VoLTE 后置（byron 也没有） |
| WiFi 数据 / 热点 | **kieled 已有完整栈**：`pcie.c` 模式 6/`wifi=1` = full station + en0，调用 apple80211；`peach_*` + `peach_sta.c`（WPA2-PSK/4-way/BA/HT/VHT/WMM）都在；旧设备 README 的“未做”已过时 | 无需 byron 移植（0005/0017 备选）；OP15 固件 ota\firmware\wifi（peach/kiwi）；`wifid` 用户态 job；热点依赖基带+WiFi | P1 | 固件进 ramdisk（`fw/peach/amss20.bin` 等）+ `wifi=1`/`pcie=6`；**真机验证 scan→join→DHCP→Safari** |
| 相机 | kieled 未做；byron 0012-0015 SM8850 Titan 1080（4 摄，真机拍照/录像） | 移植 byron 相机栈到 kieled；补 OP15 传感器（IMX688 等）上电/寄存器序列 | P2 | 相机 HAL 用户态；需 OP15 传感器源码/DTBO |
| 无线充电 | DTBO 有 `oplus,nu1669@36`（无线充 RX 芯片）+ wls 参数；kieled/byron **都没有驱动** | 需新写 NU1669/I2C 驱动 + 充电策略（OP15 双 SMB1501 无线/有线），对齐 Android 的 wls 参数 | P3 | 高难度、私有协议；不承诺年前 |
| SuperVOOC 快充 | OP15：SMB1501×2 + CPS4061；无现成驱动 | 先标准充电（battery-uefi 已够）；快充后置 | P3 | 私有协议 |
| 贴近耳朵→听筒 | 需要 proximity + 通话音频路由 + 听筒功放；kieled 只验了扬声器/麦克风 | 先做电话/音频路由（依赖基带 VoLTE/VoNR）；byron/K90 有通话音频可参考 | P3 | 依赖 P1 基带（VoLTE 后置） |
| 红外遥控 | DTBO：`consumer_ir_core`（oplus,kookong_ir_core）+ `consumerIr@0`（oplus,kookong_ir_spi）；K90 有 IR 驱动+遥控 App 设计 | 从 K90 移植 IR 驱动/daemon + 码库 App 到 OP15（SPI 地址/GPIO 需按 DTBO 改） | P2 | K90 是 SM8750，驱动要适配 |
| 存储（读）| kieled 已验证 UFSHCI 4.0 只读 + native + AH8 | 已在；先确保固件/注册表从 UFS 读 | P0 | 已验 |
| 存储（写）/持久化 | kieled 有 `darwin` 分区写（`ufs_write=1`+`storage{}`，只写本分区）、`var_apfs=1`/`root_apfs=`、`darwin-write.py`；**OP15 还没划分区/没配 storage{}** | 先 RAM-only 桌面；再按 K90 文档划 `darwin`(16G)/`darwin_var`/`darwin_nvram`(32M)；用 kieled 的 APFS 栈；每次写入前备份+回锁演练 | P2 | 高风险：改 GPT+root；先恢复原厂演练 |
| 双系统/切槽 | K90 有完整方案（GPT carve + APFS + 闲置 boot 槽 loader + 5 秒菜单 + IBootControl 切槽 + 伴侣 App） | 先最小版：闲置 boot 槽放我们的 boot.img + `fastboot set_active` 手动切；后做菜单/伴侣/OTA 处理 | P2 | OP15 loader 无槽识别/菜单（我们的是一批 v4 boot.img）；K90 用 v1 loader 头区分——要改 loader 或另设标记 |
| 指纹（Touch ID）| kieled/byron 都没做；OP15 UFF（SPI IRQ99/reset82，TA uff_face/uff_gx 已备）；K90 用软件信任做到了 | 移植 K90 的 TouchID 用户态方案 + 写 OP15 UFF 驱动（TA 通信/传感器）；与面容并行 | **P2** | 高难/高风险；与面容线互相独立，谁先通谁先用 |
| 人脸（2D 软面容）| 无 TrueDepth/结构光 → 原生 Face ID 不可能；但 2D 软件快速解锁可行：前置摄像头 + AVFoundation/Vision 人脸检测与比对 + K90 式软件信任解锁 hook | 依赖相机栈（byron 0012-0015 移植；先让前置摄像头出流）→ 用户态 daemon（Vision 人脸捕获/比对/活体可后置）→ 解锁 hook；不冒充原生 Face ID | **P2**（与指纹并行） | 安全等级=软件信任（同 K90 Touch ID）；依赖相机先通；可先做“亮屏 2D 解锁” |
| App Store / FairPlay | 本地 K90 v0.3.8 README 明确非目标；byron 有 coreauthd/VPN stand-in + 第三方 App | 先 TrollStore（本地 IPA）；Apple ID 登录可试（byron 0017）；App Store 需你提供 K90 可用来源再评估 | P? | FairPlay 是 DRM 级难题，不承诺年前 |

## 2. 阶段与截止（过年前 ~5 周）
- **第 1 周（P0）**：24B119 IPSW → 用户态 inj26/root26；固件 + `/fw/sensors` 打包；`phone_first→phone_look→phone_metal` 上机，目标**桌面 + 触摸 + 显示 + GPU + 音频**；解锁 + root（备份原厂 init_boot）。
- **第 2 周（P1）**：传感器（07）、自动亮度、按键/魔方键、灵动岛“用时显示”；**验证 kieled 现有 Wi-Fi 栈（wifi=1/pcie=6 + 固件 + wifid）**与基带（byron 0008/0016）两条线并行。
- **第 3 周（P1/P2）**：Wi-Fi 连网；基带数据/SMS；开始相机；K90 式持久化/GPT 工具适配 OP15（先恢复演练）。
- **第 4 周（P2）**：相机预览/拍照；双系统最小版（闲置 boot 槽）；AOD 1Hz；红外。
- **第 5 周**：日用打磨（功耗实测、音量/亮度、热、稳定性）、回锁演练、发版。
- **风险项（不保证年前）**：无线充电、Touch ID/2D 面容、VoNR/VoLTE、App Store/FairPlay、听筒通话路由。**指纹与 2D 面容两条线都立项、并行招人**（见 issues #13 / #16），不再把“面容”排除在外。

## 3. 招人（GitHub issues 已建，见仓库 Issues）
- `[招募]` 总帖（认领方式/角色/仓库链接）
- 安全：超声指纹（UFF）、2D 面容快速解锁（前置摄像头 + Vision）
- 内核：Wi-Fi 移植、基带移植、相机移植、魔方键+GPIO 按键、AOD 1Hz、红外、无线充电
- 用户态：24B119 用户态/payload、灵动岛隐藏、自动亮度/自动旋转组件
- 平台：双系统 GPT/APFS/NVRAM/loader 槽/伴侣、恢复与回锁演练
- 测试：一加15 真机测试员（先 RAM-only）
- 文档/翻译/资源（24B119 IPSW、persist 注册表）

## 4. 最低日用标准（用户 2026-12-30 定；验收清单见 [op15-daily-baseline.md](op15-daily-baseline.md)）
解 BL 后必须打通、且全部以真机日志/录屏为准：
- 微信（#17）· 抖音（#18，依赖视频解码 #23）· 功耗/睡眠（#8）· 显示 120Hz/AOD（#8）· 相机（#3）· 充电有线+无线（#12）
- 声音（双扬/麦克风/音量/听筒）· 震动（#20，kieled 上游已验硬件）· 通话**拨出+接听**（#19，依赖基带 #2 + VoLTE/VoNR/IMS）
- 亮度手动+自动（#10）· 加速度/陀螺仪 → 空间壁纸（#21，依赖 #6 /fw/sensors）· 网络 WiFi #1/数据 #2 · 解锁 指纹 #13 / 2D 面容 #16
- 新增 issue：#17 微信、#18 抖音、#19 通话、#20 震动、#21 空间壁纸传感器、#22 最低日用基线总验收（tracking）、#23 视频解码 VPU/Iris。
- 关键提醒：抖音/录像依赖视频解码（kieled 在 OP15 上未验证；K90 用 Iris 硬件解码，先 YCbCr 合成，再 SW VP9，再做 Iris+VideoToolbox，工作量“周到月”级）；通话需要 VoLTE/VoNR/IMS（不只是数据），这是独立大工程。两项都排 P1，过年前是冲刺目标、不保证。

## 5. 补充（“还有啥”核对，2026-12-30）
- **蓝牙**（#24）：kieled 已验 HCI/BLE/27.2 蓝牙 UI；**耳机音频 A2DP/HFP、自动重连、蓝牙功耗**未验。→ 不能忘，已立项。
- **NFC**（#25）：OP15 `qcom,sn-nci`（I2C nq@28，IRQ75/VEN34/CLKREQ35）；K90 有 NFC 门禁卡可参考；Apple Pay（SEP）不做。
- **定位 GNSS**（#26）：kieled 未列；依赖基带 + `components/location`，参考 byron。
- **USB**（#27）：kieled `usb-sm8850`（Apple USB 0x05AC:0x12A8，opt-in usb_apple=1）已验；MTP/AFC 文件传输、OTG 要配用户态。
- **游戏/热**（#28）：王者荣耀 120fps 要实测并对齐 K90 的 Mesa/Turnip/温控；kieled 只验到桌面流畅。
- **AirDrop/AirPlay**（#29）：K90 有；OP15 未验，后置可选。
- **霍尔（20:50 更正）**：一加15 **有**霍尔 = ROHM **BU52053NVX**，在 `ota/firmware/sensors/config/kaanapali_bu52053nvx_0.json`（owner sns_bu52053nvx、.hall、I2C bus 4、IRQ 65、vddio L1B_E0），**走 SSC**；设备树里 `gpio-hall-sensor` 节点下只有魔方键（GPIO97），两者不同。用途：磁吸/翻盖保护套（智能皮套，合盖灭屏/开盖亮屏）→ 已建 **#30**（低优先/可选，自定义 daemon 做锁屏/亮屏）。
- **魔方键已动工**（2026-12-30 晚）：kieled `buttons.c` 增加 TLMM GPIO97 轮询（active low）→ `HAKIOS_BUTTON_ACTION`（5）；`include/board/input.h` + userland 副本加常量；`userland/userdata/src/inject.c` 先映射到 HID Consumer Mute（0xE2）；board.dts `buttons { magic-key = <97>; }`；boards.py schema/generated 已加 `magic_key`；`boards.py check` 通过；内核重编中。等真机验证是否被 SpringBoard 当静音键处理，再决定 Action Button hook。
