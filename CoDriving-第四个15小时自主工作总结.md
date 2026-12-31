# 第四个 15 小时自主工作总结（2026-12-31 03:10 UTC → 2026-12-31 04:30 UTC）

> 对应计划：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md)
> 起点：根 `v3.6` / 三子仓 `v1.2.0`；WPT 累计 71598 测试 / 60071 as expected（83.9%）；`servo-core` 41（Linux）/40（Win）passed、`human-shell` 39 passed、`browse-graph` 24 passed。
> 版本：根 `v3.7` / 三子仓 `v1.3.0`（2026-12-31；三仓 `v1.3.0` Release 由 `release.yml` 上传预编译二进制）。

## 1. 完成情况

| 计划项 | 状态 | 产出 |
| --- | --- | --- |
| §1.1 `fork/0004` + `0005` 本地 `git apply --check` | 完成 | `OK0004` / `OK0005`（3 文件 +18/−9） |
| §1.2 CI 补链（b14 + `wpt-smoke` + 三仓 `windows-tests`/`audit`） | 完成 | `b14` run 52893703794 success 11m29s；`wpt-smoke` run 52893756222 success 17m13s（`Ran 434 tests … 434 ran as expected`）；三仓 `windows-tests`/`audit` 首次 success；dependabot 6 个 PR 关闭并移除 |
| §1.3 `fork/build-servoshell-linux.sh` | 完成 | `servo-core/fork/build-servoshell-linux.sh` |
| §1.4 `fork/README.md` 上游参考 | 完成 | servo/servo#44016、#44052、#43888 |
| §2.1/2.2 Agent 接入 | 完成 | `docs/AGENT_INTEGRATION.md` + `gate3/servo-bridge/agent_quickstart.py`（`AGENT_QUICKSTART_OK`） |
| §3.1/3.2 真实数据 `browse-graph` + `navigate` 现象记录 | 完成 | 11 站 / 15 事件 / 29739 字节；ingest 623ms、verify 2ms OK、rebuild 512ms、export 19 files、真实语料 search p50 1.6ms / p95 1.7ms |
| §4.1 `human-shell/tools/shell-launch` | 完成（M1–M4） | M1：`example.com` → `frames=15620 fences_ok=15620 gl_fences_ok=15620 non_blank=479931 complete=true title="Example Domain" exit=0`，红色 data 页 `red=477555 exit=0`；M2–M4：`regression.sh` `LAUNCH_REGRESSION_EXIT=0`（地址栏/查找 `matches=1`/命令面板/平铺/工作区往返 `panes=3 focused=3`/Handoff Dock `released=true restored=true`） |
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

- 新增 `tools/shell-launch`（`Cargo.toml` + `Cargo.lock` + `src/main.rs`）：M1 真实 winit 窗口 + `ShellSession` + 进程内 Servo `RenderingContext`；M2 输入模式（`Ctrl+L` 地址栏 / `Ctrl+F` JS 查找计数 / `Ctrl+Shift+P` 8 命令面板）+ 4px 模式色条顶栏；M3 平铺键位 + `--workspace` 工作区往返；M4 `--mcp/--bridge/--spool` Handoff Dock 接管闭环（独立 winit 浮窗 + `handoff.release` + `session.list restored=true`）；`--frames/--seconds` 自动退出并输出 `[shell-launch] frames=… panes=… focused=… non_blank=… complete=… title=… find=… handoff=… exit=…`；新增 `tools/shell-launch/regression.sh`。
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
- RSS 增长归因对照：E2 仅 `semantic.get_tree`（`SOAK_NAVIGATE=0`，120.7s / 79 轮）`bridge` RSS 恒 301204KB（0 增长）；E1 每轮 `navigate`（300.6s / 177 轮）302248→356568KB（≈305KB/轮，线性）；E3 每轮 `navigate` 跳过 JS 回读（`BRIDGE_NO_JS=1` 实验构建，121.0s / 68 轮）305104→325948KB（≈306KB/轮）。→ 增长与 `webview.load()` 次数成正比，与 semantic/JS/`updates` 无关，定位 Servo 重载路径（上游），未做上游修复。
- `servo-core`：`cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets --locked -- -D warnings` 0 警告、`cargo test --workspace --locked` 41 passed。
- `shell-launch` 回归（`regression.sh`，WSL2 Xvfb + xdotool）：M2+M3+M4 全 PASS `LAUNCH_REGRESSION_EXIT=0`（`address open`、`find query="find-target" matches=1`、`palette open`、`palette exec cmd:split-h`、`key Ctrl+Shift+V -> SplitVertical ok=true`、`key Alt+H -> FocusLeft ok=true`、`key Ctrl+Shift+W -> ClosePane ok=true`、`navigate url=http://127.0.0.1:8796/index.html`、`workspace roundtrip (panes=3 focused=3)`、`dock window created`、`dock release action=`、`handoff.release released=true was_suspended=true`、`restored=true`）；`cargo fmt -- --check` 0 差异。

### GitHub Actions（本轮新增）

- 三仓 `coverage.yml`（`cargo llvm-cov --workspace --locked --lcov --output-path lcov.info`）：首次 dispatch 均 **success**；按 lcov 统计行覆盖：`servo-core` 2667/3674 = **72.6%**、`human-shell` 2751/2864 = **96.1%**、`browse-graph` 1982/2721 = **72.8%**；随后加门槛 `--fail-under-lines 70/90/70` 并复跑 success（`servo-core` run 52900935715、`human-shell` run 52900973523、`browse-graph` run 52901009695）。
- 三仓 `release.yml`（dispatch，非 tag 只跑 build job、release job skipped）：`servo-core` run 52900597656 **success**（Linux/Windows/macOS 三平台构建 `browserd-mcp`/`pool-ctl`/`chaos-suite`/`mock-worker` 并打包）、`browse-graph` run 52900618136 **success**（三平台 `bg-cli`/`browse-graphd` 打包）、`human-shell` run 52900607489 **success**（Windows 构建 `winit-smoke.exe` 并打包）。
- 既有 CI：`servo-core` `linux-tests`（52900367627）/`windows-tests`（52900367547）success；`human-shell` `audit`（52900406341）success。
- **tag 触发的 Release（`v1.3.0`）**：三仓 `release.yml` 在 tag push 上全部 **success** 并自动上传资产 —— `servo-core` run 52909377676（`servo-core-x86_64-unknown-linux-gnu.tar.gz`、`servo-core-x86_64-pc-windows-msvc.zip`、`servo-core-aarch64-apple-darwin.tar.gz`）、`human-shell` run 52909388834（`human-shell-x86_64-pc-windows-msvc.zip`，含 `winit-smoke.exe`）、`browse-graph` run 52909399431（`browse-graph-x86_64-unknown-linux-gnu.tar.gz`、`browse-graph-x86_64-pc-windows-msvc.zip`、`browse-graph-aarch64-apple-darwin.tar.gz`）；三仓 Release notes 已替换为策划文案（`C:/tmp/rel-*-130.md`）；根仓 `v3.7` tag（`880b0ae`）与 Release 已创建（`C:/tmp/rel-root-37.md`）。

## 4. 未完成与风险

- `shell-launch` M5（Windows 原生 WGL 实跑）未完成：Windows 侧原 `C:/tmp/g0-fork/servo` 已不存在，本轮尝试从 WSL 复制 servo 源码到 `D:/capy-build/g0-fork/servo`（1.7G，其中 `tests/wpt` 1.3G），WSL↔NTFS 9p 复制过慢（30 分钟约 0.9G、删除 `tests/wpt` 亦超时）已中止；需在 Windows 侧直接 clone servo v0.9.0 + gate 补丁后再用 `D:/capy-build/servo-target` 构建；平铺目前只在 `ShellSession` 层维护窗格树/焦点并持久化（窗口内渲染当前活动 WebView）；顶栏为 4px 色条（无字形渲染）、页内查找只统计命中数；Handoff 浮窗只创建 winit 窗口（未接 GL 自绘）。
- `servo-bridge` 的 `servo.org` 在 25s 内能否 `Complete` 取决于网络/资源（本轮超时分支按可重试状态返回 `complete=false/timed_out=true` 且不返回上一页语义树）；RSS 增长已归因到 Servo `WebView::load()` 重载路径（约 250–305KB/次导航，上游），未做上游修复，作为长时稳定性观察项。
- `release.yml` 尚未在真实 tag 上验证 Release 附件上传（本轮只 dispatch 验证 build job，release job skipped）。
- 覆盖率门槛为首版（70/90/70），未按目录/模块细化；`coverage.yml` 不生成 PR 评论。
- `servoshell` 重编成本（约 1 小时）仍是迭代瓶颈；WPT 失败主体仍属 Servo 上游未实现规范。

## 5. 结论

本轮把计划里所有项落地并实测：`shell-launch` M1–M4（真实窗口 + 地址栏/查找/命令面板 + 平铺/工作区往返 + Handoff Dock 接管闭环，`regression.sh` `LAUNCH_REGRESSION_EXIT=0`）、`servo-bridge` `navigate` 等待策略修复（慢站不再提前返回 / 超时返回可重试状态 / 下一站不再回填上一页标题与语义树）、预编译二进制（三仓 `release.yml`）、覆盖率门槛（实测 72.6% / 96.1% / 72.8%，门槛 70/90/70）与长时稳定性基线 + RSS 归因（仅 semantic 0 增长、每轮 navigate ≈305KB/轮 → Servo `WebView::load()` 重载路径）。剩余：`shell-launch` M5 Windows 原生验证（需 Windows 侧重新准备 servo 源码；本轮因 WSL↔NTFS 复制过慢未完成）。tag Release 附件上传已验证完成（三仓 `v1.3.0` 共 7 个资产 + 根 `v3.7` Release）。
