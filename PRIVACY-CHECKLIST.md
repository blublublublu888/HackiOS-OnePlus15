# 开源前检查清单（发布前必过）

## 绝对不能进仓库的东西
- [ ] 一加15 / Apple 的专有固件文件（.mbn/.bin/.elf/.mdt/bXX/zap/gmu — 全在本地 ota/，不进 git）
- [ ] iOS IPSW / dmg / DeviceTree / im4p
- [ ] 你的序列号 / IMEI / MAC / WiFi MAC / 蓝牙地址 / 账号信息
- [ ] byron 的 device-dump 类内容（他们自己也是 gitignore 的）
- [ ] `docs/` 里的构建日志若含 device-specific 标识（检查后再发）
- [ ] theos SDK / Xcode SDK

## 检查命令（发布前跑）
```sh
# 1. 专有固件名扫描
grep -rIl --exclude-dir=.git -E 'gen80200|amss20|bdwlan|adsp\.mdt|modem\.mdt|uff_face|tfa98xx\.cnt' . 
#   → 只应命中 docs/ 里作为"文件名提及"的行（文字提及 OK，二进制不行）

# 2. 大文件扫描（>1MB 的都怀疑）
find . -type f -size +1M -not -path './.git/*'

# 3. 标识符扫描
grep -rIn --exclude-dir=.git -E '3B15B101|PLK110-[0-9A-Z]+|serial|IMEI' . | grep -v 'PLK110 硬件\|PLK110 hardware'
```

## 目录约定
- `opensource/` ← 本目录，发布根
- `E:\ios-port\gpu-work\` 其余部分（ota/、out/、upstream/）**不进**发布
- 私有固件放 `ota/firmware/`（本地），开源只写"bring your own + 提取脚本"

## Git 初始化步骤（你来执行）
```sh
cd E:\ios-port\gpu-work\opensource
git init
git add -A
git commit -m "OnePlus 15 HackiOS port: kernel/UEFI/loader build, driver set, porting plan"

# GitHub 上建 repo（建议名: HackiOS-OnePlus15 或 hackios-infiniti）
git remote add origin https://github.com/<你的用户名>/HackiOS-OnePlus15.git
git push -u origin main
```

## 开源后的协作节奏（建议写进 Discussions）
1. 每次真机探针：开一个 Issue，标题 = 阶段+boot-args（如 "Phase 2: dadagpu=4 → phase 2 fail"）
2. 日志贴 Issue，不做"我这里不行"的无日志帖
3. 修复 = 一个 patch 文件 + progress 记录（学 byron 的 0001-0019 纪律）
4. 常驻组队方向：摄像头传感器驱动 / BT 接线 / Metal staging / VoLTE
