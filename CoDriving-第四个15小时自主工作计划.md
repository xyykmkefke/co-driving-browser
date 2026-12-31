# 接下来 15 小时自主工作计划（2026-12-31 03:10 UTC → 2026-12-31 18:10 UTC）

> 原则：只记录**已实测**结果；每项都有明确产出与验收命令；不阻塞等待后台任务（短检查并汇报）；Windows 构建 target 在 `D:/capy-build/`；每完成一项即提交并推送（`bash C:/tmp/push-all.sh`）。
> 起点状态：根 `v3.6` / 三子仓 `v1.2.0`；四仓 PUBLIC、`main...origin/main` 同步；WPT 累计 **71598 测试 / 60071 as expected（83.9%）**（batch1–10）；三仓测试 41（Linux）/40（Win）、39、24 passed；工作区为 PdfDecomp 式布局 `Human-AI Co-Driving Browser 工作区/`（`CoDriving-*.md` + `screenshots/` 在工作区根，`co-driving-browser/` + 三子仓同级；工作区文档在根仓有跟踪副本，`bash C:/tmp/sync-docs.sh` 同步）。
> 背景：上一轮「离预期还差什么」列出的差距——① CI 补丁链不含 fork `0004`/`0005`；② 无 Windows CI / 依赖审计；③ WPT 不在 CI；④ `browse-graph` 只有合成数据；⑤ 没有 Agent 接入文档；⑥ `human-shell` 没有日常启动入口；⑦ 发布物无预编译二进制；⑧ 覆盖率/fuzz/长时稳定性基线缺。

## 1. 目标与优先级

| 优先级 | 目标 | 为什么现在做 |
| --- | --- | --- |
| P0 | 把 fork `0004`/`0005` 纳入 CI 补丁链；补 Windows CI、依赖审计、WPT 夜间 smoke | 都是小改动、可当场验证，且直接补上「CI 复现的 `servoshell` 没带修复」这个硬伤 |
| P0 | 给 Agent 写接入指南 + 可运行示例（`docs/AGENT_INTEGRATION.md` + `agent_quickstart.py`） | 让 `browserd-mcp` 从「自测脚本」变成别人能接的接口 |
| P0 | 用真实站点跑一遍 `browse-graph`（真实数据，不是合成） | 验证 ingest/verify/rebuild/export/search 在真实内容上的行为与延迟，并暴露 `navigate` 的真实行为 |
| P1 | `human-shell` 日常入口（`tools/shell-launch`：真实窗口 + 地址栏 + `ShellSession` + `browserd-mcp` 接线） | 总书 6.4「自己每天真的用得上」的第一块拼图 |
| P1 | 修 `servo-bridge` `navigate` 在慢站提前返回（`HeadParsed`/`Started`）与随后一页回填上一页标题的问题 | 真实站点 crawl 暴露；影响所有外部站点使用体验 |
| P2 | 发布物：预编译二进制 / 安装包；覆盖率门槛；长时稳定性基线 | 发布与长期维护需要，但可排后 |

## 2. 任务清单

| # | 任务 | 产出 / 验收 | 状态 |
| --- | --- | --- | --- |
| 1.1 | 本地验证 `fork/0004` + `0005` 能在 v0.9.0 + 前序补丁上 `git apply --check` 干净（WSL `git worktree add --detach 21bcc1547`） | `OK0004` / `OK0005`，`git diff --stat` 3 文件 18+ 9- | 完成 |
| 1.2 | `b14-macos-servo-bridge.yml` 补丁链加 `0004`/`0005`；新增 `windows-tests.yml`（三仓）、`audit.yml`（三仓 `cargo audit`）、`wpt-smoke.yml`（每日构建 `servoshell` + 跑 `shadow-dom/` 与 `dom/collections`/`dom/abort`/`dom/traversal`） | workflow 文件 + 一次成功 run | 完成（`wpt-smoke` 434/434 as expected；`b14` success；三仓 `windows-tests`/`audit` success） |
| 1.3 | 新增 `fork/build-servoshell-linux.sh`（v0.9.0 + 补丁一键构建） | 脚本落盘 | 完成 |
| 1.4 | `fork/README.md` 补上游参考（servo/servo#44016、#44052、#43888） | 文档 | 完成 |
| 2.1 | `docs/AGENT_INTEGRATION.md`：环境变量、stdio JSON-RPC 2.0 / MCP 方法、方法域与错误码、人机共驾约定、实跑输出 | 文档 + 链接进 README | 完成 |
| 2.2 | `gate3/servo-bridge/agent_quickstart.py`：可运行示例（Agent 白名单会话 → 真实 Servo 页面语义树（脱敏）→ click → 越域 `-32007` + `handoff.release` → `bg-cli` ingest/search） | WSL2 实跑 `AGENT_QUICKSTART_OK` | 完成 |
| 3.1 | 真实站点 crawl（11 站）→ Spool → `bg-cli ingest/stats/verify/search/rebuild/export` | 真实数据集数字 + 延迟；写入 `gate3/探针清单.md` §5 与 `browse-graph/docs/gate3-探针清单.md` | 完成 |
| 3.2 | 记录真实站点暴露的 `navigate` 提前返回 / 标题回填滞后现象 | 文档 + 后续修复项 | 完成（记录）；修复待做 |
| 4.1 | `human-shell` 日常入口 `tools/shell-launch` | 可 `cargo check` 通过的二进制骨架 + README 用法 | 待做 |
| 5.1 | `servo-bridge` `navigate` 等待策略（等 `Complete` 或超时返回可重试状态；避免回填上一页状态） | 修改 + 单用例/端到端复跑 | 待做 |
| 6.1 | 预编译二进制 / 覆盖率 / 长时稳定性基线 | 评估与计划 | 待做 |

## 3. 执行顺序

1. 先做 1.1 → 1.2 → 1.3 → 1.4（CI 补丁链与工作流），推送后观察 b14 / wpt-smoke 结果；
2. 并行 2.1 → 2.2（Agent 文档 + 示例，实跑验证）；
3. 并行 3.1 → 3.2（真实数据跑 `browse-graph`，记录发现）；
4. 再做 4.1（`shell-launch` 骨架）、5.1（`navigate` 等待修复）；
5. 最后 6.1 评估、更新根文档（进度总览 / 验收对照 / 交接全案 / 构建验收报告 / 复查评估）、`sync-docs.sh` 同步推送。

## 4. 风险与约束

- **GitHub-hosted runner 跑 Servo 构建**：`wpt-smoke` 需要 `free-disk-space` + `CARGO_PROFILE_DEV_DEBUG=0`；若 4 核 / 14GB 磁盘不够会失败——失败则降级为「文档 + 本地脚本」，不虚报 CI 通过。
- **CI 时长**：b14（macOS）与 wpt-smoke（Linux 构建 `servoshell`）都是几十分钟级；不阻塞等待，期间做其他任务，结果回来再记录。
- **Dependabot**：开启后立刻开了 4+2 个 bump PR（`sha2 0.10→0.11`、`actions/checkout 4→7` 等），不属于本轮目标 → 关闭 PR 并移除 `dependabot.yml`，依赖风险由 `audit.yml`（`cargo audit`）覆盖。
- **真实站点网络**：`www.rust-lang.org`、`www.w3.org`、`wikipedia.org`、`news.ycombinator.com` 本机不可达（curl 000）；`crates.io` curl 403 但 Servo 可渲染。真实数据只作行为验证，不作性能基准。
- **不虚报**：macOS 已搁置；验证码不自动求解；WPT 失败主体属 Servo 上游；未跑/未验证的项一律标注。

## 5. 执行记录（滚动，UTC）

- 2026-12-31 03:20 — §1.1 完成：`git worktree add --detach 21bcc1547` 后 `git apply --check` 0004/0005 均 OK（3 文件，+18/−9）。
- 2026-12-31 03:22 — §2.1/2.2 完成：`docs/AGENT_INTEGRATION.md` + `gate3/servo-bridge/agent_quickstart.py`；WSL2 实跑 `AGENT_QUICKSTART_OK`（semantic nodes 17→19、`redacted=True leaked=False`、`-32007`、`handoff.release released=true`、`bg-cli ingest events=1 visits=1`、`search hunter2` 无命中）。
- 2026-12-31 03:25 — §1.2/1.3/1.4 提交推送（servo-core `b403584`、human-shell `3cec1d6`、browse-graph `c51622a`、根仓 `e939081`）；`wpt-smoke`（run 52893756222）与 `b14-macos-servo-bridge`（run 52893703794）已触发；`human-shell` / `browse-graph` 的 `windows-tests` + `audit` 已 success；servo-core `windows-tests` + `audit` success。
- 2026-12-31 03:26 — dependabot 自动开的 6 个 PR 已关闭、`dependabot.yml` 移除（`cbdf66e`、`2600fdf`、`033f7df`、`b2d9548`）。
- 2026-12-31 03:34 — §3.1/3.2 完成：真实 11 站 crawl（`/root/g3/real-graph2-run.log`）→ Spool 15 事件 / 29739 字节 → `ingest events=15 visits=15`（623ms）、`verify OK`（2ms）、`rebuild 512ms`、`export 19 files`（3ms）、真实语料 search **p50=1.6ms / p95=1.7ms**；真实语义树最大 2381 节点（MDN）、1507（crates.io）、817（servo.org）；`navigate` 在 slow 站提前返回 `HeadParsed` 与随后一页标题滞后的现象已记录。
- 2026-12-31 03:36 — `gate3/探针清单.md` §5、`browse-graph/docs/gate3-探针清单.md`、`fork/README.md` 上游参考、`servo-core/README.md` 与 `CHANGELOG.md` 更新。
- 2026-12-31 03:43 — §1.2 CI 全部通过：`wpt-smoke`（run 52893756222）与 `b14-macos-servo-bridge`（run 52893703794）均 **success**：`wpt-smoke` 在 ubuntu-24.04 上克隆 v0.9.0 + fork 补丁（含 `0004`/`0005`）→ 构建 `servoshell`（debuginfo off）→ 跑 `shadow-dom/` + `dom/collections/` + `dom/abort/` + `dom/traversal/`：`Ran 434 tests finished in 207.7 seconds. • 434 ran as expected.`（整 run 17m13s）；`b14`（macOS，补丁链含 `0004`/`0005`）11m29s 全绿（4 个 e2e 脚本 + `key_screenshot`）。
- 2026-12-31 03:47 — 根文档（进度总览 / 验收对照 / 交接全案 / 构建验收报告 / 复查评估 / README / CHANGELOG）与三子仓 CHANGELOG 同步；`sync-docs.sh` 把工作区文档同步进根仓跟踪副本并推送。

## 6. 完成情况（截至 2026-12-31 03:50 UTC，本轮进行中）

| 项 | 状态 | 产出 |
| --- | --- | --- |
| §1.1 `0004`/`0005` 本地 `git apply --check` | 完成 | `OK0004` / `OK0005`（3 文件 +18/−9） |
| §1.2 CI 补链 | 完成 | `b14`（含 `0004`/`0005`）run 52893703794 success 11m29s；`wpt-smoke` run 52893756222 success 17m13s（`Ran 434 tests … 434 ran as expected`）；三仓 `windows-tests`/`audit` 首次 success；dependabot 6 个 PR 关闭并移除 |
| §1.3 `build-servoshell-linux.sh` | 完成 | `servo-core/fork/build-servoshell-linux.sh` |
| §1.4 `fork/README.md` 上游参考 | 完成 | servo/servo#44016、#44052、#43888 |
| §2.1/2.2 Agent 接入 | 完成 | `docs/AGENT_INTEGRATION.md` + `agent_quickstart.py`（`AGENT_QUICKSTART_OK`） |
| §3.1/3.2 真实数据 browse-graph | 完成 | 11 站 / 15 事件 / 29739 字节；ingest 623ms、verify 2ms OK、rebuild 512ms、export 19 files、真实语料 search p50 1.6ms / p95 1.7ms；`navigate` 慢站提前返回 `HeadParsed` + 标题滞后已记录 |
| §4.1 `tools/shell-launch` | 设计完成，实现待做 | `human-shell/docs/DAILY_DRIVER.md`（M1–M5） |
| §5.1 `navigate` 等待策略修复 | 待做 | 需重编 `servoshell`/`servo-bridge`（`target-linux` 已删，约 1 小时） |
| §6.1 预编译二进制 / 覆盖率 / 长时稳定性 | 待做 | — |

未完成 / 说明：`human-shell` 日常入口只有设计稿；`servo-bridge` `navigate` 在慢站提前返回与随后一页标题滞后只记录未修；预编译二进制、覆盖率门槛、长时稳定性基线未开始；`servoshell` 重编成本（约 1 小时）仍是迭代瓶颈。
