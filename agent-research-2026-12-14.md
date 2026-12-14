# AI Agent 调研报告（2026-12-14）

> 方法：lyco-skill 预研流程（gh search repos / gh api / 产品站点核对），数据截至 2026-12-14。
> 需求：调研当前最好的 agent，判断谁做得最好、最有前景、最具商业化前景。

## 候选对比

| 项目 | Stars | License | 最近实质更新 | 定位 |
| --- | ---: | --- | --- | --- |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | 396k | MIT | v2026.12.11 (12-14) | 个人 AI 助理：本地 Gateway、20+ 消息渠道、ClawHub 技能生态 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 294.8k | MIT | 12-14 (v0.3.0-rc.2) | 全插件化 agent harness（Cordis），DeepSeek 官方 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 272k | MIT（发布元数据 other） | v1.0.3 (12-12) | 自学习 agent（learning loop / 记忆 / 技能） |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | 233k | MIT | v2.5.1 (12-09) | 开源编码 agent（TUI/桌面/移动/SDK） |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 159k | 闭源 | v2.1.346 (12-11) | 厂商编码 agent |
| [openai/codex](https://github.com/openai/codex) | 138k | Apache-2.0 | rust-v0.177.4 (12-12) | 厂商编码 agent |
| [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) | 110k | Apache-2.0 | v0.73.0 (12-08) | 厂商编码 agent |

## 冷门知识

- Hermes 是唯一跑通消费级订阅阶梯的：免费 / Plus $20/月 / Super $100/月 / Ultra $200/月 + 按量计费（[hermesagent.com](https://hermesagent.com)）。
- OpenCode 已有 `OpenCode Go`，起价 $10/月，另有 Enterprise/Console，声称 22M+ 月活开发者（[opencode.ai](https://opencode.ai)）。
- OpenClaw 没有付费层或托管服务，靠 OpenClaw Foundation 501(c)(3) 与赞助维持；生态最大但未直接变现。
- DeepSeek Harness 采用 "Everything is a Plugin"，第三方生态增长快（cc-switch 161k★、dsh-Go 53k★、dsh-desktop 37k★），但仍为开发者预览版，官方提示含破坏性变更；未见商业化信息。
- Claude Code 仓库不含源码，仅承载 issue/release。

## 决策

- **综合最强（社区/生态）**：OpenClaw — 星数遥遥领先、日更活跃、基金会背书、技能生态最大。
- **最有前景（增长/扩展性）**：DeepSeek Harness — 官方投入、全插件架构、生态高速增长；接受预览版不稳定性即可。
- **最具商业化前景**：Hermes Agent — 唯一同时具备差异化技术（自学习）与完整订阅路径；其次 OpenCode（$10/月档位 + 开发者规模）。
- 厂商阵营（Claude Code / Codex / Gemini CLI）握有渠道与模型优势，但不开源、不依赖社区增长。

## 数据来源说明

- 通过 `gh search repos` / `gh repo view` / `gh api` 实查仓库元数据、release、默认分支提交。
- 产品定价与功能来自官网 WebFetch（hermesagent.com、opencode.ai）。
- 当前环境 WebSearch 工具被限流，论坛类冷门知识（Reddit / 52pojie / HN）未纳入；可按需补定向抓取。
