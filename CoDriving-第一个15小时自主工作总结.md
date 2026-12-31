# 第一个 15 小时自主工作总结（2026-12-28 23:45 → 2026-12-29 14:45）

> 对应计划：[`CoDriving-第一个15小时自主工作计划.md`](CoDriving-第一个15小时自主工作计划.md)
> 起点：四仓已建、Gate 0/1/2 主体通过；本轮目标 = Gate 3 真实站点流程补全 + WPT 扩跑 + `human-shell` 补全 + 混沌/安全回归 + CI 工程化。
> 版本：根 `v3.4` / 三子仓 `v1.0.0`（2026-12-29）。

## 1. 完成情况

| 计划项 | 状态 | 结果摘要 |
| --- | --- | --- |
| §0 收尾（0.1–0.5） | 完成 | `servo-bridge`（`wait`/`key`/`screenshot`）与 `browserd-mcp`（`step_action wait/key/press`、`session.screenshot`）WSL 重编通过；真实站点 5 个流程（登录/负向/登出/第二站点/验证码接管）全过；Windows 4 窗格 GPU 合成 pass 两次一致；macOS CI `b14-macos-servo-bridge` run 52451488704 与 52452351086 全绿（含 `key_screenshot_e2e.py`）；文档全部更新并推送 |
| §1 Gate 3 真实站点流程 | 完成（B18） | `login_flow.py`（`Logged In Successfully`）、`login_flow_negative.py`（`Your password is invalid!`）、`logout_flow.py`、`login_flow_site2.py`（demo.guru99.com `Successfully Logged in...`，Spool 无明文密码）、`captcha_handoff.py`（`-32005 Handoff-Suspended` → 人类 `handoff.release`）全 `EXIT=0` |
| §2 WPT 与内核验证 | 完成 | 扩跑 868 测试（825 通过、1 TIMEOUT、36 unexpected subtest，失败集中在 `/storage/` Storage Buckets 未实现）；`GamepadEvent` 根因定位（`gamepad` feature 未启用）并重编复测通过；`dom/xpath-evaluation-detached-nodes.html` 为 runner 归类差异；性能基线完成 |
| §3 `human-shell` Gate 2/3 | 完成 | S8 `ibus` + `libpinyin` 通过（候选窗坐标零偏移）；Windows IME 探测如实记录（无头自动化不可行）；Windows `winit-smoke` + MCP + `servo-bridge` 重跑通过；Windows 4 窗格 GPU 合成 pass 通过；新增 2 个状态快照测试（`human-shell` 26 passed） |
| §4 `browse-graph` 与混沌/安全 | 完成 | `browse-graph` 21 passed；`chaos-suite` 5/5 PASS；`mask_secrets_matrix` 新增；三仓测试复跑通过 |
| §5 CI 与工程化 | 完成 | 三仓 Linux CI 通过 + `human-shell`/`browse-graph` macOS CI 通过；`cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets` 0 警告；CI 加 `cargo fmt --check`；磁盘 C: 25.22GB / D: 55.49GB 可用；`CoDriving-验收对照.md` 更新 |
| §6 任务池 | 完成 P1–P3 可做项 | `key`/`press` 与 `session.screenshot` 三平台验证；8 站点基线（6 站正常 + wikipedia/HN 渲染 Servo 错误页，如实记录）；`bg-cli bench` p50 10.813ms / p95 13.281ms PASS；`gate3/REPRO.md` 证据索引；`tools/winit-smoke/regression.sh` 纯键位与 MCP 两种模式均 `REGRESSION_EXIT=0` |

## 2. 关键改动

### `servo-core`

- `gate3/servo-bridge`：新增 `wait`（请求间隙 spin 事件循环）、`key`/`press`（`WebView::notify_input_event(InputEvent::Keyboard(...))` 真实键盘按下/抬起）、`screenshot`（`WebView::take_screenshot` 回读真实渲染帧并编码 PNG base64）；随后补齐 `click_at`/`hover`/`wheel`、`back`/`forward`/`reload`、`type_keys`、`scroll_by`、`select`（`<select>` `EmbedderControl`）。
- `browserd-mcp`：`step_action` 覆盖 `click`/`type`/`scroll`/`evaluate`/`wait`/`key`/`press`/`back`/`forward`/`reload`/`hover`/`click_at`/`wheel`/`type_keys`/`scroll_by`/`select`；新增 `session.screenshot`（Human-only）；Agent-Owned 会话导航到含挑战标记的页面自动挂起为 `Handoff-Suspended`（`-32005`）。
- 三个 WPT 追踪 issue 建立：servo-core#1（未实现 API）、#2（CRASH/挂起）、#3（覆盖扩展）；`gate3/wpt-run.sh` 参数化复现脚本、`gate3/wpt-crash-triage.md`、`gate3/wpt-crash-repro.sh`。

### `human-shell`

- S8 输入法矩阵：WSL2 Xvfb + `fcitx5 5.1.7` + `pinyin` 与 `ibus 1.5.29` + `ibus-libpinyin 1.15.7` 两套输入法均实跑通过（`ime commit="你好"`，候选窗坐标与 `set_ime_cursor_area` 一致）。
- `tools/winit-smoke/regression.sh`：纯键位（xdotool 驱动分割/关闭/命令面板）与 MCP（`navigate`/`semantic.get_tree`/`handoff.release`）两种模式回归脚本。

### `browse-graph`

- 无功能性改动；`chaos-suite`、`mask_secrets_matrix`、三仓测试复跑通过并记录。

### 根仓与文档

- `co-driving-browser/README.md`、`CoDriving-进度总览.md`、`CoDriving-验收对照.md`、`CoDriving-第一个15小时自主工作计划.md`、`co-driving-browser/00-总书/`；各仓 `gate*/探针清单.md`、`gate3/REPRO.md`。

## 3. 验证记录

### 本地

- 三仓单元/集成测试：`servo-core` 33 passed（Windows）/ 34 passed（Linux）、`browse-graph` 21 passed、`human-shell` 32 passed（v3.4 时；本轮内 `human-shell` 由 26 passed 起增）。
- 端到端（WSL2 + Windows 原生 + macOS CI）：`e2e_drive.py`（单进程 + `--multiprocess`）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py`、`login_flow*.py`、`logout_flow.py`、`captcha_handoff.py` 全过。
- `chaos-suite` 5/5 PASS；`tools/winit-smoke/regression.sh` `REGRESSION_EXIT=0`；`tools/shell-servo-smoke` 4 窗格 GPU 合成 pass（Windows 原生 WGL：`composite_red=119561 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`gl_fences_ok=1161/1221`、`APP_EXIT=0`）。
- 磁盘：C: 25.22GB / D: 55.49GB 可用。

### GitHub Release

- 根仓 `v3.4`（2026-12-29）；三子仓 `v1.0.0`。

### CI

- 三仓 Linux CI（`linux-tests.yml`）+ `human-shell`/`browse-graph` macOS CI（`macos-tests.yml`）+ `servo-core` macOS `b14-macos-servo-bridge`（run 52451488704、52452351086、52463659438 全绿）。

## 4. 未完成与风险

- macOS 原生拼音：无 macOS 环境（后于 2026-12-31 决定 macOS 整体搁置）。
- 验证码自动求解：不做，按人机共驾协议转人工接管。
- 全量 WPT：本轮只跑了 `dom/` 全量 + `html/` 子集，`css/` 仅代表目录（后续轮次扩展）。
- 外网不可达站点：`wikipedia.org`、`news.ycombinator.com` 渲染 Servo 错误页（记录为网络原因，非引擎问题）。
- 风险：WSL 链接 `servo-bridge` 带 debuginfo 约 15–20 分钟；Windows 构建 target 已迁至 `D:/capy-build/`，构建前跑 `disk-guard.ps1`。

## 5. 结论

本轮把 Gate 3 的真实站点流程（B18）与 `human-shell` 的输入法矩阵（S8 Linux 两套）补完，WPT 扩到 `dom/` 全量 + `html/` 子集并建立三个追踪 issue，三仓 CI 与 fmt/clippy 门禁落地；发布根 `v3.4` / 三子仓 `v1.0.0`。所有结论均为本机或 CI 实测，未验证项如实标注。
