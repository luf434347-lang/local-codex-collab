# 一键自动部署提示词（跨平台通用）

将下面整段提示词发给目标电脑上的 Antigravity（或支持 Shell 的主 Agent），即可自动完成探测最新 Codex、连通性测试、`exec resume` 两轮续聊验收及全局 Skill 落盘：

````text
请你帮我在当前这台电脑上，从零完成「本机双 Agent 互辩与协同落地系统（`local-codex-collab`）」的全部资产准备、环境排查、Skill 落盘与端到端连通验收。

### 一、最终目标
实现以下效果：以后我在这台电脑上给你任何目标或方案，你都能自动调用**本机安装的 OpenAI Codex CLI**，与它进行 **1～3 轮去迎合的红队辩论**（保留多轮会话上下文），收敛最优方案后完成落地执行，并再交回本机 Codex 做**独立只读复核验收**。

### 二、请按以下 5 步自动执行（遇到前置缺失如未安装或未登录 Codex，如实报告阻塞点并给出最小手动命令，不要伪造成功）

#### 第 1 步：探测操作系统与本机所有 Codex 可执行文件
- 识别当前 OS（Windows / macOS / Linux）与默认 Shell。
- 扫描所有候选 `codex` 二进制并打印各自版本号，**优先选最新版本**（避免旧版 npm CLI 调用新模型时报 `model_not_in_accessible_catalog`）：
  - **Windows**：优先扫描 `$env:LOCALAPPDATA\OpenAI\Codex\bin\*\codex.exe`（按修改时间倒序取最新），再对比全局 PATH 中的 `codex`。
  - **macOS**：扫描 `/Applications/Codex.app/Contents/Resources/codex`、`~/.local/bin/codex`、`/opt/homebrew/bin/codex` 及 `which codex`，按版本号取最新。
  - **Linux**：扫描 `~/.local/bin/codex` 及 `which codex`。
- 若本机完全未安装 Codex，先停下来告诉我推荐的安装方式（如 Codex Desktop 或 `npm i -g @openai/codex`）。

#### 第 2 步：核查登录态、模型配置与真实连通性
- 只读查看 `~/.codex/config.toml`（不泄露任何密钥/Token）及当前默认模型。
- 用选定的最新版 Codex 执行一次**无副作用只读烟测**（提示词：`只读连通性测试：请只回复一行「本机 Codex 已就绪」，不要读文件或调用工具。`）：
  - 命令参数包含：`exec --sandbox read-only --skip-git-repo-check --ephemeral -c 'approval_policy="never"' -c 'model_reasoning_effort="low"' -`（通过 stdin 传入 prompt）。
- 故障自检：未登录提示手动 `codex login`；报 `model_not_found` 时检查是否错用旧版二进制或改用当前账号可用模型重测；网络超时时仅在当前命令临时检测常见本地代理端口（不改系统全局代理）。

#### 第 3 步：端到端验证「多轮续聊（exec resume）」
- 执行 1 次极简两轮实测（不加 `--ephemeral`）：第 1 轮让 Codex 记住测试代号 `SYNC-OK-01` 并提取 `session id`，第 2 轮通过 `exec resume <session_id> -` 验证 Codex 准确复述代号且退出码均为 `0`。

#### 第 4 步：落盘本机专属全局 Skill
在 `~/.agents/skills/local-codex-collab/SKILL.md` 生成适配当前 OS 的完整规范（包含动态解析最新 `codex` 的代码、4 阶段闭环、去迎合红队提示词模板与安全红线）。

#### 第 5 步：输出验收报告
简明汇报：`SKILL.md` 路径、选定的 Codex 路径/版本/模型、两轮联调真实结果、未解决阻塞项（如有）及日常快捷触发口令。
````
