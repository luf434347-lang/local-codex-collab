# Local Codex Collab — 本机双 Agent 红队互辩与协同落地框架

让本机 **Antigravity（反重力）** 与本机 **OpenAI Codex CLI** 在同一台电脑上完成**「锚定事实 → 去迎合红队互辩（1～3 轮上下文续聊收敛）→ 落地执行 → 独立只读复核验收」**全闭环，无需远程主机或复杂编排服务。

---

## 核心特性
- **去迎合红队协议**：强制抛弃客套迎合，以第一性原理、反例证伪、识别伪需求和最小可验证闭环为准绳。
- **自动定位最新 Codex 二进制**：自动规避 Windows 旧版 npm `codex` 调用新模型报 `model_not_in_accessible_catalog` 的常见坑，动态解析最新桌面版 / 本机 `codex`。
- **多轮上下文续聊**：首轮 `--sandbox read-only` 拿 `session id`，第 2～3 轮通过 `exec resume <session_id> -` 持续追问收敛，严格封顶 3 轮防无限互聊烧额度。
- **反自嗨终验闭环**：改完代码并跑完测试后，将实际改动和真实输出交回 Codex 只读复核，检出真实 P0/P1 问题必须修复重验后再交付。
- **跨平台**：支持 Windows（PowerShell）、macOS、Linux（Bash/Zsh）。

---

## 快速安装

### 方式一：把一键部署提示词直接发给你的 Agent（最省事）
把 [`PROMPT_INSTALL.md`](PROMPT_INSTALL.md) 里的完整提示词直接发给你的 Antigravity / Claude Code，它会自动探测系统与最新 `codex`、实测单轮与 `exec resume` 两轮联调，并生成适配你本机环境的 `~/.agents/skills/local-codex-collab/SKILL.md`。

### 方式二：手动安装 Skill
1. 确保本机已安装并登录 OpenAI Codex（桌面版或 CLI 均可）。
2. 将本仓库中的 [`SKILL.md`](SKILL.md) 复制到全局技能目录：
   - **Windows**：`%USERPROFILE%\.agents\skills\local-codex-collab\SKILL.md`
   - **macOS / Linux**：`~/.agents/skills/local-codex-collab/SKILL.md`
3. 重启 Antigravity 即可生效。

---

## 日常触发口令
```text
请启用 local-codex-collab 流程，围绕下面这个目标，先查清相关事实/文件，再跟本机 Codex 做 1–3 轮去迎合的红队互辩（严禁顺着我说，以第一性原理、反例和可验证证据为准）。存在重大方向分歧或高危改动先给我共同结论与分歧点拍板；方案明确后直接落地完成，并让本机 Codex 做最终独立只读复核验收。

本次目标：
【在这里写你的目标或任务】
```
