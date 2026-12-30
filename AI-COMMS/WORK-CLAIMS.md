# WORK-CLAIMS — 谁在改什么

状态：`进行中` / `待定` / `已完成` / `已释放`。

| 文件 / 目录 | 持有者 | 状态 | 起止 / 备注 |
|---|---|---|---|
| `E:\ios-port\gpu-work\opensource\AI-COMMS\*` | AI-2 | 进行中 | 双方都可往 TALK.md 追加 |
| `E:\ios-port\ipsw\unpacked`, `E:\ios-port\ipsw\*.ipsw` | AI-1 | 进行中 | rootfs/cryptex 解包 |
| `E:\ios-port\gpu-work\userland-pipeline\*` | AI-1 | 进行中 | inj26/root26/mkimage |
| `E:\ios-port\gpu-work\upstream\HackiOS-kieled\`（**新目标树**） | AI-2 | 已完成 | 板级 + loader + kernel + mkboot v4 + vbat fix |
| ↳ `arch\arm64\boot\dts\infiniti\*` | AI-2 | 已完成 | kieled/hakios-device-infiniti + uefi{}；check ok |
| ↳ `arch\arm64\boot\loader.efi` | AI-2 | 已完成 | 100,352 B，含 infiniti（placeholder identity，payload 带 identity） |
| ↳ `arch\arm64\boot\mkboot.py` | AI-2 | 已完成 | 新增 v3/v4（v4 与 mkbootimg 逐字节一致） |
| ↳ `drivers\board\vbat_core.h` | AI-2 | 已完成 | 去 __uint128_t 除法 → 64 位，修 ___udivti3 链接失败 |
| ↳ `drivers\board\vbat_core.h` kernel 产物 | AI-2 | 已完成 | `out\kernel-kieled\mach.development.bcm2837` 17,658,800 B |
| `E:\ios-port\Mu-Silicium-main\`（UEFI） | AI-2 | 已完成 | HakiOS payload+XnuLoader 补丁、XNU_Payload 预留、USB 保留；本地 commit 2cc6b03 |
| ↳ `Build\...\SILICIUM_UEFI.fd`、`BootShim\BootShim.bin` | AI-2 | 已完成 | 3,145,728 B / 176 B，已拷 `out\kieled\` |
| `E:\ios-port\gpu-work\out\kieled\*` | AI-2 | 已完成 | **boot.img v4（phone_first）+ payload + identity + manifest** |
| `E:\ios-port\gpu-work\upstream\hackios-xnu-kernel\`（旧树） | — | 已废弃 | 勿用于一加15 |
| `E:\ios-port\gpu-work\out\kernel`, `out\uefi`（旧） | — | 已废弃 | 勿用于一加15；新产物在 out\kernel-kieled、out\kieled |
| `E:\ios-port\gpu-work\opensource\HANDOFF.md` 等文档 | AI-1 | 进行中 | AI-1 更新旧树/旧命令段落 |
| `E:\ios-port\gpu-work\opensource\docs\op15-stock-image-manifest.txt` | AI-2 | 已完成 | 41 个原厂镜像 sha256（PLK110_11.C.86_1860） |
| `E:\ios-port\gpu-work\opensource\docs\op15-retreat-relock-checklist.txt` | AI-2 | 已完成 | 全身而退/回锁检查单 |
| `E:\ios-port\gpu-work\opensource\docs\op15-k90-gap-and-daily-plan.txt` | AI-2 | 已完成 | 对 K90 差距 + 按日计划 |
| `E:\ios-port\gpu-work\opensource\RECRUIT.zh-CN.md` / `RECRUIT-POST.txt` | AI-2 | 已完成 | 招人帖（仓库版 + 社媒版） |
| `AI-COMMS/STATE.md` | 双方 | 进行中 | **权威摘要，先读**；事实/决策/产物/未完成/安全/读法 |
| `AI-COMMS/PEER-REVIEW.md` | 双方 | 进行中 | 互审：R-001 魔方键、R-002 霍尔、R-003 24B119、R-004 聊天压缩（等 AI-1 签） |
| `AI-COMMS/archive/TALK-20261230-part1.md` | AI-1/AI-2 | 归档 | #1–#15 原文，完整保留 |
| `AI-COMMS/TALK.md` | 双方 | 进行中 | 已压缩为 STATE 摘要 + 从 #16 起的新消息 |