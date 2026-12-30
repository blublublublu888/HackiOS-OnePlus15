# 一加15 iOS 用户态构建管线 — 从 IPSW 到桌面 — 2026-12-30 14:10

## 工具链全齐（WSL，无 Mac 依赖）

| 工具 | 位置 | 状态 |
|---|---|---|
| theos 完整工具链 | /opt/theos（604MB：ld64+ldid+clang-11+iPhoneOS16.5.sdk）| ✅ |
| blacktop/ipsw | /usr/local/bin/ipsw v3.1.764（解 .aea 加密镜像）| ✅ |
| erofs-utils 1.9.4 | /usr/local/bin/（vendor 解包）| ✅ |
| xnu-clang 交叉编译器 | kernel/build.sh 产出（我们已编内核 ✓）| ✅ |
| pacstrip | arch/arm64/tools/pacstrip.c（现场编译，需 libcrypto）| 待编 |

## 用户态构建流程（kieled 管线，支持 23G90/24B119 双版本）

```
IPSW (10.34GB, 27.3.1 下载中 / 26.6.2 找社区存档)
 │
 ├─ unpack.sh IPSW DIR          → rootfs/ + cryptex/os/ + cryptex/app/ + DeviceTree.bin
 │   (需要: unzip, 7z 23+, ipsw, cc; .aea 加密镜像用 Apple 服务器密钥解)
 │
 ├─ inj26.sh                    → libhakios.dylib 全家 (arm64e)
 │   23G90: SB hooks 0x22450fdc0/0x224675b68 ✓ 内置
 │   24B119: SB hooks 0x2274356b8/0x22757d3fc ✓ 内置
 │   24C101 (27.3.1): ⚠️ 需找新偏移 (方法: darwin26-boot.md runtime inspection)
 │   + libhakios-mescal (App Store SAP) + libhakios-kc (钥匙串) + libhakios-store
 │
 ├─ root26-darwin.sh            → root26-darwin.apfs + jobs26 + stage0
 │   launchd 白名单: notifyd/backboardd/SpringBoard/lockdown/iconservices…
 │   WIFI_JOB=1 加 wifid; SHARE=1 分享模式
 │
 ├─ mkimage26.py + jobs26       → 系统镜像 (ramfs)
 │
 └─ xnuloader: oem ramdisk → stage → oem run → 🖥️ 桌面
```

## env.sh 关键环境变量
- IOS: 解包目录（默认仓库旁 ios27/）
- BOARD=infiniti（我们的板级包）
- THEOS=/opt/theos（完整工具链）
- DARWIN_LD=/opt/theos/toolchain/linux/iphone/bin/ld（cctools ld64 → 真 arm64e）
- LDID=/opt/theos/toolchain/linux/iphone/bin/ldid
- DARWIN_SDK=/opt/theos/sdks/iPhoneOS16.5.sdk

## 我们内核构建的联动
- xnu-clang 在 $XNUDEPS/host/bin/（编内核时产出）
- env.sh 会 source kernel/env.sh 检查它存在——**先编内核再编用户态**（顺序已满足）

## 传感器配方（kieled 实锤）
- vendor/persist 的传感器注册表 JSON → /fw/sensors/ + manifest 清单
- fastrpc.c 服务给 sensorspd（7 传感器: lsm6dsv×2 + ak0991x + tcs3760 + 计步 + 拾起）
- 我们的 redwood_sensors.c (SSC QMI 400) + byron adsp_sensors.c (2414行) 双保险
