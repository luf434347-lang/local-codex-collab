---
name: local-codex-collab
description: 本机主 Agent（如 Antigravity）与本机 OpenAI Codex CLI 双向互相讨论方案、红队辩论、交叉审计并协同落地完成任务的专属 SOP。当用户要求“跟本机 Codex 讨论方案”“你俩互相讨论我的目标并完成这件事”“找 Codex 红队挑刺/审代码/一起拍板再动手”时启用。
---

# 本机双 Agent 互辩与落地规范（主 Agent ↔ 本机 Codex）

本 Skill 让当前本机主 Agent 与本机 OpenAI Codex 在同一台电脑上完成**「去迎合红队互辩 → 收敛唯一最优方案 → 落地执行 → 独立复核验收」**全闭环，支持 Windows / macOS / Linux。

---

## 一、本机调用基线与避坑铁律

1. **优先解析本机最新可用 `codex` 二进制**（避免旧版全局 npm CLI 调用新模型时报 `model_not_in_accessible_catalog`）
   - **Windows（PowerShell）**：优先取桌面版内置最新 `codex.exe`，找不到再回退 PATH 中的 `codex`：
     ```powershell
     $codexBin = (Get-ChildItem "$env:LOCALAPPDATA\OpenAI\Codex\bin\*\codex.exe" -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
     if (-not $codexBin) { $codexBin = (Get-Command codex -ErrorAction Stop).Source }
     ```
   - **macOS / Linux（Bash/Zsh）**：按候选路径对比版本取最新：
     ```bash
     for p in "/Applications/Codex.app/Contents/Resources/codex" "$HOME/.local/bin/codex" "/opt/homebrew/bin/codex" "$(command -v codex 2>/dev/null)"; do
       [ -x "$p" ] && CODEX_BIN="$p" && break
     done
     ```
2. **非交互调用必填参数**
   - 方案讨论 / 架构辩论 / 代码审查默认强制只读：`--sandbox read-only --skip-git-repo-check -c 'approval_policy="never"'`；
   - 推理深度按复杂度选择：普通评审 `-c 'model_reasoning_effort="high"'`，重大目标/架构辩论 `-c 'model_reasoning_effort="xhigh"'`；
   - 需要多轮互辩时**不要加 `--ephemeral`**，从首轮输出提取 `session id`，第 2～3 轮用 `exec resume <session_id> -` 保留完整上下文；
   - 如需 Codex 看图评审，附加 `-i "<绝对图片路径>"`。

---

## 二、标准 4 阶段闭环（讨论 → 拍板 → 执行 → 互审）

### 阶段 0：锚定底层事实（先查后辩）
- 先读取当前工作区的真实文件、日志或（若本机已接入个人记忆 MCP）用户的长期目标与历史决策，提炼出**不可妥协的硬约束**与**我方初步方案（V1）**，绝不空手开辩。

### 阶段 1：本机双 Agent「去迎合·以真理为准」互辩（1～3 轮封顶）
- **第 1 轮（首轮红队挑刺）**：以只读模式把目标、硬约束与 V1 方案发给本机 Codex：

```text
你现在是本机与我协同的独立红队评审官。
请彻底抛掉任何迎合用户或迎合我的姿态，严格以第一性原理、客观规律、技术物理上限与可验证证据为准（有反例就直说，能证伪就证伪，禁止“可以考虑/建议评估”等空话）。

### 目标与上下文
<在此填入用户核心目标、关联背景与真实文件路径>

### 不可妥协的硬约束
<时间/成本/硬件/合规/既有架构约束>

### 我方当前初步方案（V1）
<简明列出方案或备选选项>

### 请用简体中文分点给出冷酷、犀利的独立判断：
1. **质疑需求与隐含假设**：有哪些前提本身是伪需求、过度设计或会带来致命副作用？
2. **逐项挑刺与反例**：V1 方案会在什么真实边界下翻车？给出具体反例或证据。
3. **更简单/更强的替代路线**：是否存在更少复杂度、更高胜率（或融合后更优）的方案？请给出你的唯一推荐与取舍依据。
4. **最小可验证闭环**：执行后用什么客观指标/测试作为唯一验收标准（拒绝虚荣指标）？
```

- **第 2～3 轮（反驳、补证与收敛）**：仅在存在实质分歧或新证据时用 `exec resume <session_id> -` 续聊，**最多 3 轮内必须收敛**。

### 阶段 2：收敛交付与动手落地
- **存在重大方向分歧，或涉及删除/覆盖重要数据、强推 Git、系统配置修改、对外发布、付费调用等高危操作**：先向用户汇报「共同结论 + 保留分歧 + 推荐执行计划」，待确认后再实施；
- **方向明确且局部可逆的常规任务**：
  - 默认由主 Agent 直接落地修改并跑本地验证；
  - 若需 Codex 并行改写独立目录文件，限定范围使用 `--sandbox workspace-write`，严禁双方同时写同一文件。

### 阶段 3：独立只读复核验收（反自嗨闭环）
- 落地完成后，将实际改动文件清单、关键 diff 摘要与真实测试输出交回同一 `<session_id>` 做**最终独立只读复核**；
- 若检出真实 P0/P1 问题，修复并重新跑通验证后再向用户交付最终结果。

---

## 三、协作红线
1. **禁止互吹与无限轮次**：每轮必须推进新事实、新反例或明确裁决；总讨论轮次严格 ≤ 3 轮。
2. **不把未核验推断写成事实**：所有技术与业务判断均以真实文件、运行输出或用户确认事实为准。
3. **不泄露敏感凭证**：严禁向 Codex 传递明文密码、API Key、私钥或无关个人隐私。
4. **高危动作先确认**：不可逆、破坏性或对外生效操作必须先获用户明确批准。
