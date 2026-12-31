# 一加15 最低日用标准（用户 2026-12-30 定）— 验收清单
> 解 BL 后按这个清单逐项打通；每项都要一加15 真机日志/录屏才算过。目标：过年前（2027-02-06 前后）。

## 清单（缺一不可）
- [ ] **微信**：#17 —— 安装/登录/收发消息/图片/语音
- [ ] **抖音**：#18 —— 安装/登录/视频流；依赖视频解码 #23
- [ ] **功耗/睡眠**：#8 —— 锁屏待机、日常功耗接近原厂；锁屏 1h/整夜实测
- [ ] **显示**：120Hz、亮度、原彩/夜览（kieled 已验证）、AOD 1Hz（#8）
- [ ] **相机**：#3 —— 前后摄预览/拍照/录像（先 1080p30）
- [ ] **充电**：#12 —— 有线充电状态/电量显示；无线充电（nu1669）
- [ ] **声音**：双扬/麦克风/音量（kieled 已验证）+ 通话听筒（#10/#19）
- [ ] **震动**：#20 —— 来电/键盘/锁屏/静音反馈（kieled HAP530 已验证，启用并全场景验）
- [ ] **通话**：#19 —— **能拨出 + 能接听**（依赖基带 #2 + VoLTE/VoNR/IMS）
- [ ] **亮度**：#10 —— 手动滑条 + 自动亮度（ALS）
- [ ] **加速度/陀螺仪**：#21 + #6 —— 空间壁纸/视差、自动旋转、抬手亮屏
- [ ] **网络**：WiFi #1、数据 #2、热点（依赖两者）
- [ ] **蓝牙**：#24 —— 配对/BLE/蓝牙耳机音频（A2DP/HFP）/自动重连（kieled 已验 HCI/BLE/UI，音频待验）
- [ ] **NFC**：#25 —— 标签/门禁卡（参考 K90；Apple Pay 不做）
- [ ] **定位 GNSS**：#26 —— 天气/地图定位（依赖基带 #2）
- [ ] **USB**：#27 —— 连电脑传文件/备份、Apple USB 模式、OTG
- [ ] **游戏/热**：#28 —— 王者荣耀 120fps、温控/降频
- [ ] **生态（可选）**：#29 —— 隔空投送 / AirPlay（参考 K90）
- [ ] **解锁**：超声指纹 #13、2D 面容 #16（并行，谁先通谁先用）

## 前置（不是“功能”，但必须先有）
- [ ] #4 用户态：24B119 IPSW → inj26/root26 → payload → 桌面（P0）
- [ ] #6 `/fw/sensors`（vendor config + persist registry + manifest）（P0，传感器/自动亮度/空间壁纸都依赖）
- [ ] #14 真机测试员（P0）
- [ ] 恢复/回锁演练：docs/op15-retreat-relock-checklist.txt（每次写入前）

## 依赖关系（一句话）
- 微信/抖音 = 桌面(#4) + 网络(#1/#2) + 相机/麦克风(#3/#音频) + 视频解码(#23，抖音) + 第三方 App 兼容（byron 0017 经验）。
- 通话(#19) = 基带(#2) + IMS/VoLTE/VoNR（K90 有 VoNR 方案可参考；byron 只到数据/SMS）。
- 空间壁纸(#21) = 加速度/陀螺仪（#6 打包）+ iOS CoreMotion/壁纸用户态。
- 自动亮度(#10) = ALS（#6）+ kieled inject_brightness。

## 里程碑
1. 解 BL 当天：备份 → 解锁 → `fastboot boot` phone_first（#4/#14）→ 抓 FDT、GPT、persist 注册表。
2. 第 1 周：桌面 + 显示/GPU + 音频 + 传感器（#4/#6/#8/#21 基础）。
3. 第 2 周：WiFi(#1)、基带数据(#2)、相机(#3)、震动(#20)、自动亮度(#10)、灵动岛(#9)。
4. 第 3 周：微信/抖音(#17/#18/#23)、通话(#19)、充电/无线(#12)、AOD(#8)、空间壁纸(#21)。
5. 第 4-5 周：日用打磨 + 指纹/面容（#13/#16，争取）+ 回锁演练 + 发布。

## 风险（不承诺年前全过）
- 通话（VoLTE/VoNR）与视频解码（VPU/Iris）是两项独立大工程；微信/抖音的第三方 App 兼容性可能要逐个修。
- 指纹/2D 面容是并行线，过年前“争取”，不保证。

## 霍尔传感器核对（2026-12-30，20:50 更正）
- **一加15 有霍尔**：ROHM **BU52053NVX**，在 `ota/firmware/sensors/config/kaanapali_bu52053nvx_0.json`（owner `sns_bu52053nvx`、`.hall`、I2C bus_instance 4、dri_irq_num 65、vddio L1B_E0、is_dri=1），**走 SSC（sensorspd）**；不是 Android SensorManager 里的标准传感器，所以 `dumpsys sensorservice` 直接搜不到。
- 设备树里的 `gpio-hall-sensor` 节点（`soc:gpio-hall-sensor` input 设备）下只有 `oplus-magic-buttom`（魔方键，GPIO97、code 735、wakeup、32ms）；两者不是一回事。
- 用途：**磁吸/翻盖保护套检测（智能皮套，合盖灭屏/开盖亮屏）**。iOS 没有 iPhone 智能皮套逻辑；可做自定义 daemon 映射“合盖锁屏/开盖亮屏”，已建 **#30**（低优先/可选）。想用磁吸壳/皮套的用户可关注。

## 现状核对（2026-12-31 23:45，AI-2 逐项对清单）
> 记号：✅ = 一加15 真机验过；🟡 = 有代码/在推进，但没在 OP15 上验；⬜ = 还没做。
> 我们这边目前没有任何一项是 ✅（手机还没解锁、没上机）。
- 前置 #4 用户态：🟡 24B119 已解包，inj26 25 个 dylib、root26、软件渲染 boot.img 已有；原生 GPU/Metal 系统镜像在重编（mkimage26 --prune --metal）；未上机。
- 前置 #6 /fw/sensors：🟡 vendor config 在；persist registry 要等解锁 root 后抓；manifest 未打。
- #1 WiFi：🟡 kieled 完整 WCN7861 栈 + 固件 6 个已备；未验。
- #2 数据：🟡 byron SM8850 基带栈搬进 modem-sm8850 分支，编译过，link 剩 20 个符号。
- #3 相机：⬜ OP15 没做（byron 在小米17 Max 上 4 摄全通；OP15 是 5 摄/传感器不同，要适配）。
- #8 功耗/睡眠、AOD 1Hz：#8 部分有（kieled Wave3 idle-pause/DDR 深睡/GPU 调频/ASPM/LTPO VRR；byron 0009 热/电可抄），未测；AOD 1Hz ⬜（面板无 1Hz 模式）。
- 显示 120Hz：🟡 面板 120Hz 在；kieled 有 LTPO/显示；fb_direct 没对齐 byron。原彩/夜览：kieled 声称已验（非我们）。
- #10 亮度：🟡 现在软件亮度；原厂 DCS 亮度 + OPLUS Fusion Light 自动亮度 没做。
- #12 充电：🟡 基本充电/电量显示有（kieled ADSP battmgr）；无线充电 nu1669 ⬜ 没驱动（OP15 是 SMB1501 x2 + CPS4061，跟 byron 的 BQ27Z561 不同）。
- 声音/麦克风/听筒：🟡 kieled（mic-wcd9395/speaker-tfa9865）+ byron 0010 有代码；未验。
- #19 通话：⬜ VoLTE/VoNR/IMS 没做（byron 只到双卡识别 + 主卡 4G/LTE 数据，VoLTE/副卡待续；K90 有 VoNR/短信可参考）。
- #20 震动：🟡 kieled HAP530 HV（OP15 同款）有代码；未验。
- #21 加/陀/空间壁纸：🟡 kieled SSC + byron 0018/0019；未验。
- #24 蓝牙：🟢 HCI/BLE/系统蓝牙 UI（kieled 在 OP15 上验过）；🟡 A2DP/HFP 耳机音频没（byron 在 17 Max 有 A2DP）。
- #25 NFC：⬜ 没做（K90 有门禁卡参考）。
- #26 GNSS：🟡 byron 的 gps 代码在（redwood_gps.c 已搬）；未验，依赖基带。
- #27 USB：🟡 kieled usb-sm8850 + opt-in Apple USB；文件传输/OTG 未验。
- #28 游戏/热：⬜；#29 AirDrop/AirPlay：⬜（K90 有）。
- #13 指纹：⬜（K90 有 Touch ID 方案）；#16 2D 面容：⬜。
- #17 微信、#18 抖音、#23 视频解码：⬜（byron 没做视频解码；K90 有 Iris+VideoToolbox 文档/方案）。
- #14 真机测试员：⬜；恢复/回锁演练：未做。

## 结论（2026-12-31）
- 标准没变，仍然「缺一不可」：微信、抖音、功耗、显示(含 AOD 1Hz)、相机、充电(含无线)、声音、震动、通话(拨出+接听)、亮度、加/陀/空间壁纸、WiFi/数据/热点、蓝牙耳机、NFC、GNSS、USB、游戏 120fps/热、指纹/2D 面容。
- 目前我们这边 = 0 项真机 ✅；但 **小米17 Max（byron，同 SM8850）已经实现清单里 80% 的件**（GPU/Metal/120Hz 直显/声音/震动/WiFi7/蓝牙 A2DP/4 摄/9 传感器/双卡识别+4G 数据/第三方 App），只差 VoLTE/副卡、长焦 UI、UFS 写入、蓝牙远距。
- 最快路线：把 **byron 的整套（iOS 26.6.2 / 23G90）** 搬到一加15（板级适配：屏幕 1272x2772、相机 5 摄传感器、充电芯片 SMB1501 x2+CPS4061、电池无独立电量计），而不是只拿零散补丁 + 27.2。