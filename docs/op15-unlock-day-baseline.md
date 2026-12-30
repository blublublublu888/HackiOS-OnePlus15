# 一加15 解锁日「先进桌面」基线（2026-12-30，AI-2）

## 已证实的证据（唯一来源：waliur29/infiniti-darwin v160，2026-12-26）
- 仓库 `upstream/infiniti-darwin/README.md`：OnePlus 15（PLK110 / infinifi / SM8850）**iOS 27.2（24B119）Home Screen 已证明**（owner video + log，capture 20/20）。锁屏→解锁→桌面、触摸坐标准确（Synaptics S3910）、彩色图标、Home 滑动 ~61fps、Settings 无转圈、控制中心/通知/Dock 模糊、电池百分比、Spotlight。
- **渲染方式 = 软件**：bootargs `metal=0 gpu=0 gl=0`（不是 GPU/Metal 桌面）。v160 的 SpringBoard 无 Metal 设备。
- **bootargs 整串 337 字节**（`configs/bootargs.txt`，多一个就 panic）：`cpus=8 bootcpu=7 launchd_unsecure_cache=1 ca_vbl=1 metal=0 gpu=0 gl=0 caenv=CA_DISABLE_BACKDROP_CACHE=1 caenv=CA_DISABLE_FILTER_MERGING=1 caenv=CA_LOG_TRIPLE_BUFFERING=1 swaplog=1 waitstack=1 waitstack=sb bigstack=1 fb_scan=1 display_clocks=1 caenv=CA_ALWAYS_RENDER=1 backlight=2 bl_backend=soft bl_level=1000 sb_flashlight=0 sb_delay=5`
- **警告**：v160 README 明说 per-boot variance 真实存在：内存余量只有几十 MB，同一配置可能一次进桌面、下一次卡 spinner/logo/黑屏/Settings 崩。一次成功 = 一个样本，不是稳定证明。
- v160 的用户态关卡：MCProfileConnection 本地回答（否则 SpringBoard 同步 XPC 死锁）、flashlight_check no-op、`_exit/exit` 拒绝、CA VSync VBL 位 hook、Metal 设备对 SpringBoard 隐藏、pipeline archive-miss gate、冻住 widget 扩展、bsinit no-retry（**别冻同步等待的 daemon**：accountsd、chronod、lsd）。芯片=iPhone12,1。

## 我们已改的（2026-12-30 21:05）
- kieled `arch/arm64/boot/dts/infiniti/board.dts` **之前没有 boot { } 节点** → 已加：`fastboot-product="canoe"`、`cpus=<8>`、上面 v160 bootargs（因 tools/boards.py 同名参数只留后一个，省掉重复的 `waitstack=1` 和 3 个 `caenv=`；CA 仍会读到 `caenv=CA_ALWAYS_RENDER=1`）。commit **c1cbeee**，`python3 tools/boards.py check` = ok。
- 新 `out/kieled/boot.img`（phone_first，v4，含魔方键+新 boot 参数）：sha256 `85b01273508f6ee7b5ac694a2861a7ff9aa0a8643bfc83a0d0c43bd55f5c8d16`（10,964,992 B）。**只重打包，未上机**。

## 还没对齐的（解锁能否进桌面的最大风险）
1. **libhakios 关卡**：kieled 的 `userland/userland/src/inject.c` 里没有 v160 的 OP15 专属关卡（grep：MCProfileConnection=0、CA27_DETECT=0、vsync27=0、iconpool=0、archive-miss=0、bsinit=0）。**v160 的 `patches/libhakios/inject-v65.patch` 对 kieled inject.c 的 dry-run 能打上**（4 hunks，fuzz 2，offset -110~-122 行）。→ 解锁日前把它打进构建 libhakios 用的 inject.c，并实际编译验证；另外 v160 的 `inject_iconpool-v160.c`（libhakios-iconpool.dylib 的 census/冻结表）与其 HakiosMetal gate 需要对照 kieled 的 userland 构建。
2. v160 的 kernel patch 是对 XNU 源树（bsd/dev/board/...）打的，不适用于 kieled 仓库布局；loader patch 也与 kieled 分叉冲突（cmdpanel.c 不在 kieled、bootargs 限长规则等）。→ 不要把 v160 patch 直接套 kieled；kieled 对应文件里可能已有等价改动，需逐项核对。
3. 24B119 用户态（AI-1）：IPSW 已下完（BuildManifest=27.2/24B119），unpack 仍在写 rootfs（21:03 还在写 System/Library 下文件）；inj26/root26/mkimage 尚未产出。
4. **我们的 UDP/Mu-Silicium UEFI + kieled 内核链从未在一加15 上实机启动过**；v160 用的是 Project-Aloha oneplus-plk110 UEFI + KingMarkDxe。解锁日若这条链不通，退路是照 v160 仓库文档自建 Project-Aloha UEFI（repo 只有补丁/文档，无二进制）。

## 解锁日顺序（锁定）
1. 只 `fastboot boot`（RAM-only，不写分区），先 `phone_first` 拿日志。
2. 用上面 v160 软件渲染 bootargs 走 kieled 的 Darwin 27 流程（system27-prune.apfs + root26-darwin.apfs + 24B119）。
3. 看到桌面之前：不开 GPU/Metal、不开 WiFi/蓝牙/基带、不跑大移植（基带整文件移植暂停）。桌面稳定后再一项项加（WiFi 固件已备好；魔方键已在核心里）。
4. 每步都留日志；失败按住电源键回 Android，不写任何分区。