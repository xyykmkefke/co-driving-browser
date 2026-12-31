# 第四个 15 小时自主工作总结（2026-12-31 03:10 UTC → 2026-12-31 04:30 UTC）

> 对应计划：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md)
> 起点：根 `v3.6` / 三子仓 `v1.2.0`；WPT 累计 71598 测试 / 60071 as expected（83.9%）；`servo-core` 41（Linux）/40（Win）passed、`human-shell` 39 passed、`browse-graph` 24 passed。
> 版本：仍为根 `v3.6` / 三子仓 `v1.2.0`（本轮为增量修复与首版发布/覆盖率/稳定性落地，未打新 tag）。

## 1. 完成情况

| 计划项 | 状态 | 产出 |
| --- | --- | --- |
| §1.1 `fork/0004` + `0005` 本地 `git apply --check` | 完成 | `OK0004` / `OK0005`（3 文件 +18/−9） |
| §1.2 CI 补链（b14 + `wpt-smoke` + 三仓 `windows-tests`/`audit`） | 完成 | `b14` run 52893703794 success 11m29s；`wpt-smoke` run 52893756222 success 17m13s（`Ran 434 tests … 434 ran as expected`）；三仓 `windows-tests`/`audit` 首次 success；dependabot 6 个 PR 关闭并移除 |
| §1.3 `fork/build-servoshell-linux.sh` | 完成 | `servo-core/fork/build-servoshell-linux.sh` |
| §1.4 `fork/README.md` 上游参考 | 完成 | servo/servo#44016、#44052、#43888 |
| §2.1/2.2 Agent 接入 | 完成 | `docs/AGENT_INTEGRATION.md` + `gate3/servo-bridge/agent_quickstart.py`（`AGENT_QUICKSTART_OK`） |
| §3.1/3.2 真实数据 `browse-graph` + `navigate` 现象记录 | 完成 | 11 站 / 15 事件 / 29739 字节；ingest 623ms、verify 2ms OK、rebuild 512ms、export 19 files、真实语料 search p50 1.6ms / p95 1.7ms |
| §4.1 `human-shell/tools/shell-launch` | 完成（M1） | `shell-launch [url] [--frames N] [--seconds S] [--title TEXT]`；WSL2 Xvfb 实跑 `example.com` → `frames=15620 fences_ok=15620 gl_fences_ok=15620 non_blank=479931 complete=true title="Example Domain" exit=0`；红色 data 页 `red=477555 exit=0` |
| §5.1 `servo-bridge` `navigate` 等待策略修复 | 完成 | `navigate_wait_e2e.py` `NAVWAIT_OK`；真实站点 `REALNAV_OK`；`AGENT_QUICKSTART_OK`；`browserd-mcp` 透传 `complete`/`timed_out`；fmt/clippy/41 passed |
| §6.1 预编译二进制 / 覆盖率 / 长时稳定性 | 完成（首版） | 三仓 `release.yml` + `coverage.yml`（含门槛 70/90/70，实测行覆盖 72.6% / 96.1% / 72.8%）；`soak.py` 基线 121.0s / 74 轮 0 错误 |

## 2. 关键改动

### `servo-core`

- `gate3/servo-bridge/src/main.rs`：`navigate` 等待条件改为「本次导航观察到进度事件（`saw_progress`）+ `webview.load_status()==Complete` + 新增 ≥2 帧 + URL 变化/等于目标」；25s 超时返回 `complete=false, timed_out=true`；无障碍树更新按 `nav_gen` 打标并在 `semantic.get_tree` 中过滤，页面未 `Complete` 时返回空节点 + `complete=false`。
- `bin/browserd-mcp/src/lib.rs`：`navigate` / `semantic.get_tree` 透传 `complete` / `timed_out`。
- 新增 `gate3/servo-bridge/navigate_wait_e2e.py`（本地快页 → 延迟 3s 慢页 → 快页 → 同 URL 重载）与 `gate3/servo-bridge/soak.py`（长时循环采样 RSS/错误）。
- 新增 `.github/workflows/release.yml`（tag `v*` / dispatch：Linux/Windows/macOS release 二进制打包挂 Release）与 `.github/workflows/coverage.yml`（`cargo llvm-cov --workspace --locked --lcov --fail-under-lines 70`）。
- 文档：`docs/AGENT_INTEGRATION.md`（`complete`/`timed_out` 与等待策略说明）、`gate3/探针清单.md` §5 修复后复核、README/CHANGELOG。

### `human-shell`

- 新增 `tools/shell-launch`（`Cargo.toml` + `Cargo.lock` + `src/main.rs`）：真实 winit 窗口 + `ShellSession` 单窗格 + 进程内 Servo `RenderingContext`；窗口标题跟随页面标题；`--frames/--seconds` 自动退出并输出 `[shell-launch] frames=… non_blank=… red=… complete=… title=… load_status=… exit=…`；交互模式运行到关闭窗口。
- 新增 `.github/workflows/release.yml`（Windows 构建 `winit-smoke.exe` 挂 Release）与 `.github/workflows/coverage.yml`（`--fail-under-lines 90`）。
- 文档：`docs/DAILY_DRIVER.md`（M1 状态 + 实跑记录 + 构建命令）、README/CHANGELOG。

### `browse-graph`

- 新增 `.github/workflows/release.yml`（`bg-cli`/`browse-graphd` release 二进制）与 `.github/workflows/coverage.yml`（`--fail-under-lines 70`）；README/CHANGELOG。

### 根仓与仓库治理

- 工作区文档、根仓跟踪副本、三子仓 README/CHANGELOG 同步；`sync-docs.sh` 推送；根文档（进度总览 / 验收对照 / 交接全案 §12 / 构建验收报告 §8.4 / 复查评估 R10 + §6.4 / README / CHANGELOG）更新。

## 3. 验证记录

### 本地（WSL2）

- `shell-launch`（Xvfb）：`https://example.com/ --frames 30 --seconds 8` → `frames=8720 fences_ok=8720 gl_fences_ok=8720 panes=2 active_surfaces=1 pixels=480000 non_blank=479931 red=0 complete=true title="Example Domain" load_status="Complete" exit=0`（`LAUNCH_EXIT=0`）；首次测试 `--frames 30 --seconds 15` → `frames=15620 non_blank=479931 complete=true exit=0`；红色 data 页 → `red=477555 non_blank=478415 complete=true exit=0`；`cargo fmt -- --check` 0 差异。
- `navigate_wait_e2e.py`：`NAVWAIT_OK`（`a.html dt=0.23s`、`slow.html dt=6.06s title='Slow Page B' complete=True`、`c.html dt=0.10s`、同 URL 重载 `dt=0.11s`，语义树正文匹配）。
- 真实站点顺序复核：`REALNAV_OK` — MDN `1.88s Complete`（2194 节点）、servo.org `27.65s HeadParsed complete=False nodes=0`（可重试超时）、practicetestautomation `1.65s Complete`（`Test Login | Practice Test Automation`，479 节点）、example.com `1.37s Complete`、iana `4.08s Complete`；另测 `example.com → servo.org → example.com` 时 servo.org `10.64s Complete`。
- `agent_quickstart.py`：`AGENT_QUICKSTART_OK`（semantic nodes 17→19、`redacted=True leaked=False`、`-32007`、`handoff.release released=true was_suspended=true`、`bg-cli ingest events=1 visits=1`、`search hunter2` 无命中）。
- `soak.py`：新桥 `SOAK_OK cycles=74 errors=0 rss_mcp_max=7544KB rss_bridge_max=328144KB`（121.0s）；旧桥 `SOAK_OK cycles=69 errors=0 rss_mcp_max=7416KB rss_bridge_max=329892KB`（120.2s）。
- `servo-core`：`cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets --locked -- -D warnings` 0 警告、`cargo test --workspace --locked` 41 passed。

### GitHub Actions（本轮新增）

- 三仓 `coverage.yml`（`cargo llvm-cov --workspace --locked --lcov --output-path lcov.info`）：首次 dispatch 均 **success**；按 lcov 统计行覆盖：`servo-core` 2667/3674 = **72.6%**、`human-shell` 2751/2864 = **96.1%**、`browse-graph` 1982/2721 = **72.8%**；随后加门槛 `--fail-under-lines 70/90/70` 并复跑 success（`servo-core` run 52900935715、`human-shell` run 52900973523、`browse-graph` run 52901009695）。
- 三仓 `release.yml`（dispatch，非 tag 只跑 build job、release job skipped）：`servo-core` run 52900597656 **success**（Linux/Windows/macOS 三平台构建 `browserd-mcp`/`pool-ctl`/`chaos-suite`/`mock-worker` 并打包）、`browse-graph` run 52900618136 **success**（三平台 `bg-cli`/`browse-graphd` 打包）、`human-shell` run 52900607489 **success**（Windows 构建 `winit-smoke.exe` 并打包）。
- 既有 CI：`servo-core` `linux-tests`（52900367627）/`windows-tests`（52900367547）success；`human-shell` `audit`（52900406341）success。

## 4. 未完成与风险

- `shell-launch` 仅完成 M1：M2（地址栏 `Ctrl+L` / 页内查找 / 命令面板）、M3（平铺 + 工作区持久化）、M4（Handoff Dock 接管 + `handoff.release`）、M5（Windows 原生 WGL 实跑 + README 用法）仍待做；当前渲染走进程内 Servo，不经过 `browserd-mcp`/`servo-bridge`（M2/M4 再接）。
- `servo-bridge` 的 `servo.org` 在 25s 内能否 `Complete` 取决于网络/资源（本轮超时分支按可重试状态返回 `complete=false/timed_out=true` 且不返回上一页语义树）；`servo-bridge` RSS 约 +20–25MB/2min 的持续增长未做泄漏归因，已作为长时稳定性观察项记录。
- `release.yml` 尚未在真实 tag 上验证 Release 附件上传（本轮只 dispatch 验证 build job，release job skipped）。
- 覆盖率门槛为首版（70/90/70），未按目录/模块细化；`coverage.yml` 不生成 PR 评论。
- `servoshell` 重编成本（约 1 小时）仍是迭代瓶颈；WPT 失败主体仍属 Servo 上游未实现规范。

## 5. 结论

本轮把计划里剩余的三项全部落地并实测：`shell-launch` M1（真实窗口 + 单窗格 + Servo 页面合成回读）、`servo-bridge` `navigate` 等待策略修复（慢站不再提前返回 / 超时返回可重试状态 / 下一站不再回填上一页标题与语义树）、以及预编译二进制（三仓 `release.yml`）、覆盖率门槛（实测 72.6% / 96.1% / 72.8%，门槛 70/90/70）与长时稳定性基线（`soak.py` 120s 74 轮 0 错误）。下一步建议：`shell-launch` M2–M5（地址栏/查找/平铺/Handoff Dock/Windows 原生）、`servo-bridge` RSS 增长归因、在 tag 上验证 Release 附件上传。
