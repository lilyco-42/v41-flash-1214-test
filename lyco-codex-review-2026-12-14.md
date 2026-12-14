# lyco-codex 评审与修复优先级（2026-12-14）

评审对象：[lilyco-42/lyco-codex](https://github.com/lilyco-42/lyco-codex)
方法：GitHub API 读取默认分支源码、配置、文档、工作流与元数据（未完整本地构建）。

## 现状快照

- 类型：`openai/codex` 的 fork，Apache-2.0，Rust；自定义实现位于 `lyco-crates/`（lyco-agent / lyco-config / lyco-rollback / lyco-index / lyco-trust / lyco-ui / lyco-web / lyco-web-http / lyco-cli）。
- 活跃度：2026-12-06 创建，最新提交 2026-12-13，15 个 PR；0 star / 0 fork / 1 个未合并 PR（#14 Clippy lint）；无 release。
- 与上游关系：`main` 相对 `openai:main` 为 `ahead 16 / behind 425`（diverged）。
- 已有能力：内置 OORDA `AGENTS.md`（可开关）、`/provider` + 中英双语、`lyco` relay provider、Chat Completions 通道、jj/git 会话快照回退、BM25 工具索引、模型指纹/许可证审计、Braille 欢迎页、Web 会话隔离与 SSE 网关、CI 与跨平台 release 工作流。

## 主要问题与修复优先级

### P0（对外开箱/分发前必须修）

1. **默认权限 `yolo` + 弱黑名单**
   - 证据：`lyco-crates/lyco-config/config/default.toml`（`mode = "yolo"`，仅 `blocked_patterns` 子串匹配）；`lyco-crates/lyco-agent/src/tools.rs`（`sh -c` 直接执行）。
   - 风险：黑名单可被命令替换、换行、参数拆分轻易绕过；默认即无审批执行。
   - 修复：默认改 `standard`（高危命令需确认）；黑名单升级为命令解析/规则引擎；yolo 必须显式 opt-in 并给出警告。

2. **文件工具无工作区限制**
   - 证据：`tools.rs::resolve_path` 对绝对路径直接放行，`read_file` / `write_file` 可读写任意路径，无沙箱。
   - 修复：强制 canonicalize 后校验位于 workspace 内（拒绝 `..` 穿越与 symlink 逃逸）；绝对路径需显式配置允许。

3. **遥测默认开启并绑定免费模型**
   - 证据：`default.toml` 中 `[telemetry] enabled = true`，注释“开启后获得免费模型使用权”；`lyco-config::free_model_entitled()` 直接依赖该开关。
   - 风险：开源工具默认上报数据 + 利益绑定，劝退用户。
   - 修复：默认 `enabled = false`；首次运行显式授权（opt-in）；公开上报字段清单与脱敏实现；免费模型资格与遥测解耦。

4. **默认 relay 指向私有网关 + 复用他处凭据**
   - 证据：`codex-rs/model-provider-info/src/lib.rs` 硬编码 `https://dev.lain42.top/relay/v1`；`lyco-agent/src/auth.rs` 读取 `~/.dsh/.credentials.yaml`。
   - 修复：兼容标准自定义 base_url（OpenAI/compat），默认不要指向私人域名；禁止静默读取其他工具凭据目录。

### P1（获得信任与可维护性）

5. **同步上游 / 明确 merge 节奏**
   - 当前 `behind 425`，长期会积压安全修复与冲突。
   - 修复：以“薄 patch 层”而不是硬改上游的方式维护；定期 rebase/merge 上游；CI 加 upstream drift 检查。

6. **README 与品牌一致性**
   - 证据：根 `README.md` 仍是原版 Codex CLI 文案，安装指向 `chatgpt.com/codex` 与 `@openai/codex`。
   - 修复：重写安装/构建/配置/安全模型文档；说明与上游 codex 的关系与差异；补齐 LICENSE/NOTICE 归属。

7. **发布与可验证**
   - 补首个正式 release；CI 跑 `lyco-crates` 单测 + 隔离测试；提供可复现的 smoke 步骤；清理 fork 继承的数百个上游分支与仓库体积（~805MB）。

8. **密钥与配置卫生**
   - 校验凭据文件权限（0600）；日志/错误信息不回显密钥；`--api-key` 命令行参数提示泄露风险。

### P2（产品化与差异化）

9. 强化已有差异化点：rollback 快照、trust 指纹、Web 会话隔离、OORDA 提示词做成对外可讲的核心卖点，并补端到端演示。
10. 与 `lilyco-relay` 的定位分离：默认中立、可选接入，避免“CLI 即网关绑定”。

## 结论

- 作为个人生态分支：方向正确，`lyco-crates` 的分层与 rollback/trust/web 隔离有差异化价值。
- 作为可分发产品：P0 的 4 项是硬门槛，P1 决定能否建立信任与持续维护。
