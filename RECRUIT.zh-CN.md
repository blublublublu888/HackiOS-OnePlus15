# 招人：把原生 iOS 装进一加15（HackiOS / XNU，SM8850）

> 目标：一加15（PLK110 / SM8850 "canoe" / Adreno 840v2）上**日用级**原生 iOS，可双系统、可全身而退回锁原厂。
> 进度：已走到“RAM-only 首探镜像打包完成”，对标 Redmi K90（v0.3.8）的日用度，还差 Wi-Fi / 基带 / 相机 / 持久双系统。

## 现在到哪了（诚实版）
- **上游 kieled 已在一加15 真机验证**：Darwin 27.2（24B119）用户态、120Hz 显示、触摸、背光、SCMI/DDR/热控、UFS 只读、蓝牙、ADSP + 7 个 SSC 传感器、双扬声器、麦克风、Adreno 840v2 GPU/Metal。未做 Wi-Fi、相机。
- **我们这轮补齐的**：板级包（`kieled/hakios-device-infiniti`，`boards.py check` 通过）；kieled 内核重编（17.6MB，含 SM8850 驱动；修了 `vbat_core.h` 的 `__uint128_t` 除法链接问题）；loader（100KB，含 infiniti）；给 Mu-Silicium UEFI 补上 HakiOS 的 payload 拷贝 + XnuLoader；`mkboot.py` 支持 v4 boot header；从 IPSW zip 直接提了 iPhone12,1 identity；**v4 `boot.img`（phone_first 首探版，10.96MB）已打包校验**。
- **还没上机**（手机尚未解锁）；**Wi-Fi 上层、基带、相机、持久双系统/APFS 数据卷都还没做**。
- 我们**不做**：App Store/FairPlay（用 TrollStore 路线）、承诺 VoLTE（byron/K90 也没完全搞定）。

## 需要的人（按坑，任选其一）
1. **内核/驱动（Qualcomm SM8850）** —— 把 byron（小米17 Max，同 SM8850）已验证的 **Wi-Fi7（Patch 0005/0017）**、**基带（0008/0016，IPA v5.5）**、**相机（0012-0015，Titan 1080）** 移植到 `kieled/hakios-xnu-kernel-infiniti` 的 `port/infiniti-sm8850`，配一加15 的固件/GPIO。
2. **iOS 用户态** —— dyld / inj26 / root26 / TrollStore / SpringBoard hook（目标 27.2 24B119，iPhone12,1）。
3. **UEFI / bootloader** —— Mu-Silicium / HakiOS loader、xnuloader、闲置 boot 槽 loader、开机菜单与切槽（参考 K90）。
4. **双系统 / 镜像** —— GPT + userdata 尾部划 `darwin` / `darwin_var` / `darwin_nvram`，f2fs 在线缩容，APFS/NVRAM，恢复原厂 GPT 与回锁演练。
5. **测试（最缺）** —— 有一加15、愿意解锁（先 RAM-only、零写入）；会抓 log、写记录。
6. **文档 / 翻译** —— 中英文 README、风险清单、教程。
7. **资源** —— **24B119 IPSW（iPhone12,1）**；解锁后 root 抓一加15 的 `/mnt/vendor/persist` 传感器注册表；真机日志。

## 怎么加入
- 仓库：`https://github.com/blublublublu888/HackiOS-OnePlus15`（open issue 认领任务，或提 PR）。
- 上游：`kieled/hakios-xnu-kernel-infiniti`、`kieled/hakios-device-infiniti`、`DannerTomas/HackiOS-byron`、`oosexgang/hackios-xnu-kernel`。
- 参考：`hackios-redmi-k90-annibale`（双系统/APFS/日用方案）。
- 留下：你的机型（PLK110/CPH2747？）、已解锁与否、技能（内核/userland/测试/文档）、每周可投入时间。
- 先读我们仓库的 `HANDOFF.md`、`AI-COMMS/TALK.md`、`docs/op15-k90-gap-and-daily-plan.txt`、`docs/op15-retreat-relock-checklist.txt`。

## 铁律（所有人都要遵守）
- **第一阶段只走 RAM**：`fastboot boot`，不 flash、不写分区。
- **永不碰** xbl/abl/tz/hyp/keymaster/uefi/devcfg/oplus_sec/modem/modemst1-2/fsg/fsc。
- 回锁前必须恢复全部原厂分区 + 原厂 GPT，确认 Android 正常再 `fastboot flashing lock`。
- 说“已验证”必须附真机日志/命令输出；没上机就标 unverified。
- 不发布 Apple 的 IPSW/identity/系统镜像；不发布厂商专有固件。

---

## English (short)
**Join us: native iOS (HackiOS / XNU) on OnePlus 15 (PLK110, SM8850 "canoe").**
Status: RAM-only first-probe `boot.img` (Android boot header v4, Darwin 27.2 / 24B119 userland stack from kieled) is built and verified at package level; not yet booted on a phone. The upstream kieled port already verifies display/touch/backlight/GPU/audio/BT/ADSP + 7 SSC sensors. Missing for daily use: Wi-Fi (upper layer), baseband, camera, persistent dual-boot + APFS data volume.
We need: kernel/driver devs (port byron's SM8850 Wi-Fi7 / baseband / camera patches to kieled's tree), iOS userland, UEFI/bootloader, dual-boot/GPT/APFS, testers with an unlocked OnePlus 15, docs, and a 24B119 IPSW. Repo/issues: `https://github.com/blublublublu888/HackiOS-OnePlus15`.
Rules: RAM-only first; never touch bootloader/modem partitions; restore stock before relock; "verified" means real device logs.
