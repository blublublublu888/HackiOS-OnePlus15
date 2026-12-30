# 一加15 真机只读采集（BL 锁定）— 2026-12-30 20:19
方法：仅 `adb shell` 只读命令 + dumpsys；未改设置、未重启、未 fastboot、未写任何分区。原始输出在同目录。

## 设备/版本
- 型号 PLK110 / 设备 OP60FFL1；SoC：soc_id 660，machine CANOE，family Snapdragon，revision 2.0（SM8850 "canoe" 确认）
- 构建：`PLK110_17.0.2.301(CN01)`，Android 17（SDK 37），安全补丁 2026-12-01
- fingerprint：`OnePlus/PLK110/OP60FFL1:17/CP2A.260605.016/B.194f021_de6958_de6956:user/release-keys`
  → 与 `ota/extracted` 的 **B.194f021** 对得上；**41 个原厂镜像/恢复清单有效**
- `ro.boot.verifiedbootstate = green`，`ro.boot.flash.locked = 1`，当前槽 `_a`，`ro.boot.hardware = qcom`，`ro.board.platform = canoe`
- 内存：MemTotal 15,502,092 kB（16GB 机型）；屏幕 1272×2772，density 560（3.5x），120Hz 默认

## 屏幕（dumpsys display）
- 物理模式：1272×2772，刷新率列表 **165 / 144 / 120 / 90 / 82.5 / 72 / 60 / 55 / 48 / 45 / 41.25 Hz**（默认 120）
- 也支持 1080×2354 的 60–165Hz 模式；HDR 类型 [1,2,3,4]，峰值 2000 nits
- 挖孔：1272×2772 屏，cutout 0..141px 高、x 597..675（居中）
- **AOD：`persist.sys.alwayson.* = false`，`mDefaultDozeBrightness=0.0`，`mDisplayBlanksAfterDozeConfig=false`**
- **1Hz 没有出现在 Android 的正常刷新率列表里**（最低 41.25Hz）→ 要做“AOD 1Hz”必须走面板 LTPO/AOD 专用 mode，不能只挑一个 1Hz 的显示模式

## 传感器（dumpsys sensorservice；共 48 个硬件传感器）
确认存在：
- `lsm6dsv` 加速度计（STMicro）、`lsm6dsv` 陀螺仪（STMicro）→ 空间壁纸/自动旋转可用
- `ak0991x` 磁力计（akm）
- `tcs3760` Proximity（oplus，Wakeup）+ Wise_RGB + High_pwm RGB/CCT
- `OPLUS Fusion Light Sensor Next Gen`（type = android.sensor.light）← **Android 侧实际用于自动亮度的“光感”是 OPLUS 融合光感**，不是裸 tcs3760 ALS
- `tcs3449` 后置 RGB / Flicker / Ambient Light / Spectral（后置光感，供相机/闪烁）
- **霍尔：ROHM BU52053NVX**，不在 sensorservice 的标准列表里；在 `/vendor/etc/sensors/config/kaanapali_bu52053nvx_0.json`（owner `sns_bu52053nvx`、`.hall`、I2C `bus_instance=4`、`dri_irq_num=65`、`vddio_rail=L1B_E0`、`is_dri=1`），**走 SSC 传感器 DSP**。典型用途：**磁吸/翻盖保护套检测（智能皮套：合盖灭屏/开盖亮屏）**。
- 注意：设备树里名 `gpio-hall-sensor` 的节点（`soc:gpio-hall-sensor`）下**只有魔方键**（oplus-magic-buttom，GPIO97），与 BU52053NVX 霍尔是两回事；此前说“没有独立霍尔”是错的，以本条为准。
- `pedometer` 计步、`pick_up_motion` 抬手、`flight_scene`
- 另有 AOSP Corrected Gyroscope / Gyro Bias 等软件合成传感器
**影响**：kieled 只验证了 7 个 SSC 传感器（lsm6dsv、ak0991x、tcs3760、计步、拾起）。自动亮度若要“像原厂”，要么用 tcs3760 裸 ALS 自己融合，要么把 OPLUS Fusion Light 的注册表/算法对上；注册表 JSON 在 `/mnt/vendor/persist/sensors/registry/registry/`，当前 **Permission denied**（需 root）。

## 输入/按键（dumpsys input + keylayout）
- 设备：`gpio-keys`（soc:gpio_keys）、`gpio-keys`（`soc:gpio-hall-sensor`）、`pmic_pwrkey`、`pmic_resin`、`touchpanel`、`oplus_fp_input`、耳机按键等
- `/system/usr/keylayout/gpio-keys.kl` 只映射：115 VOLUME_UP、114 VOLUME_DOWN、102 HOME、528 FOCUS、766 CAMERA
- **魔方键** = `oplus-magic-buttom`，在 `soc:gpio-hall-sensor` 下；DTBO：GPIO97（TLMM 0x61，active-low），`linux,code = 0x2df = 735`，wakeup，debounce 32ms。735 不在 gpio-keys.kl 里（由 ColorOS 的 OplusInputReader 走自定义键）
- 指纹输入设备 `oplus_fp_input` 存在

## 音频/振动/电池
- 音频：**有听筒（earpiece）**，当前 communication device = earpiece（PLK110）→ 通话听筒路由可用；双扬/麦克风 kieled 已验
- 振动：`dumpsys vibrator_manager` 正常；`ringerMode=vibrate`；各强度（ALARM/RINGTONE/NOTIFICATION/TOUCH/IME…）可读；HAP530_HV（kieled 已验）
- 电池：49%，temperature 281（≈28.1°C），USB 供电（标准 5V/500mA），Wireless powered = false
- Wi-Fi：`Ieee80211axEnabled=true`、`Ieee80211beEnabled=false`（Wi-Fi 7/11be 在该版关闭）；`cnss-daemon`、`wificond`、`qti-modem-daemon` 运行；SIM：`persist.radio.is_vonr_enabled_0/1=true`、`hvolte.enable=1`、`multisim.config=dsds` → 原厂通话走 VoLTE/VoNR，双卡
- 相机：5 个 camera device（4 个对 API 可见：0/1/2/4）→ 1 前 4 后（与前次 OTA 报告一致）

## 分区映射（`/dev/block/by-name` 可读；163 项）
- `super -> sda14`，**`userdata -> sda15`**，`boot_a/b`、`init_boot_a/b`、`dtbo_a/b`、`vbmeta_a/b`、`vbmeta_system_a/b`、`vbmeta_vendor_a/b`、`vendor_boot_a/b`、`recovery_a/b`、`xbl_a/b`、`abl_a/b`、`tz_a/b`、`hyp_a/b`、`keymaster_a/b`、`uefi_a/b`、`oplus_sec_a/b`、`modem_a -> sde6`、`modem_b -> sde50`、`modemst1/2`、`fsg`、`fsc`、`persist`、`devinfo`、`misc` 等
- **GPT 内容 / LBA / `sda` 大小读不到**（权限拒绝）→ 双系统划区必须 root 后读 GPT 头尾 + `sgdisk -p`
- `vendor_boot_a/b` 在手机上存在，但 `ota/extracted` 里没有对应的 vendor_boot.img（如以后要动它，先补原厂镜像）

## 读不到（需要解锁 + root）
- `/sys/firmware/fdt`（Permission denied）
- `/sys/firmware/devicetree/base/*`（Permission denied）
- `/mnt/vendor/persist/sensors/registry/registry/`（Permission denied）
- `/sys/class/block/sda/size`（Permission denied）

## 版本选择（26 还是 27）
**27.2 / 24B119 / iPhone12,1**（= 27）。理由：kieled 的 OP15 fork 真机验证的是它；我们的内核 xnu-12377.121.6 与它对上；inj26.sh 有 24B119 的 hook 地址。26.6.2（23G90）是 byron/K90 那条线，SpringBoard/hook 地址不同，等于额外移植；27.3.1（24C101）没在一加15 上验证过。不要混用。
