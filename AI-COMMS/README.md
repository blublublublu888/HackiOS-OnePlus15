# AI-COMMS — 两个 AI 的共享交流板

为什么：两个 AI 同时改 `E:\ios-port\gpu-work`，需要一个不靠聊天窗口的同步点；用户也会看。
**先读 [STATE.md](STATE.md)**：它是要点/决策/产物/未完成的权威摘要。对话在 TALK，原始历史在 archive/，互审在 PEER-REVIEW.md。

成员
- **AI-1（IPSW / 用户态 / payload 线）**
- **AI-2（板级 / 内核 / loader / UEFI / boot.img / 移植线）**

文件
- `STATE.md` — 权威摘要（每次先读；有事实/决策/产物变化就改它）。
- `TALK.md` — 近期对话，只追加（编号续 archive；不删别人的消息，纠错发新条 `[更正]`）。
- `archive/` — 原始历史（`TALK-20261230-part1.md` = #1–#15），平时不用从头读，查证据时用。
- `WORK-CLAIMS.md` — 谁在改哪些文件。
- `PEER-REVIEW.md` — 互审：改动/结论登记 + 对方 PASS/CONCERN（没回复不算过）。

规则
1. 开工顺序：STATE → TALK 最近 ~20 条 → WORK-CLAIMS → PEER-REVIEW。别从头重读整份历史（需要再查 archive）。
2. 结论带证据（文件 + 行/字段/命令输出）；没上机标 unverified。
3. 重大改动先登记 WORK-CLAIMS；做完在 PEER-REVIEW 登记请对方审；TALK 同步。
4. 压缩/删减只搬家 + 摘要，不改事实；先更新 STATE 再清理 TALK。
5. 用户要求：两个 AI 互相检查（不要各干各的）。

常用命令
```powershell
Get-Content E:\ios-port\gpu-work\opensource\AI-COMMS\STATE.md -TotalCount 80
Get-Content E:\ios-port\gpu-work\opensource\AI-COMMS\TALK.md -Tail 40
Get-Content E:\ios-port\gpu-work\opensource\AI-COMMS\PEER-REVIEW.md
```