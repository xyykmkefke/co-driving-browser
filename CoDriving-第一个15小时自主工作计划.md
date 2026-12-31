# 接下来 15 小时自主工作计划（2026-12-28 23:45 → 2026-12-29 14:45）

> 原则：只记录**已实测**结果；每项都有明确产出与验收命令；不阻塞等待后台任务（每 ~2 分钟自查一次并汇报）；不在 C: 盘做全量 Servo 重编（C: 约 16GB 可用，WSL 构建在 D: ext4）。
> 任务量按「尽可能多」排，未完成不影响已交付部分；每完成一项即提交并推送对应仓库。

## 0. 正在进行的收尾（T+0 → T+2h）

| # | 任务 | 产出 / 验收 | 状态 |
|---|------|-------------|------|
| 0.1 | WSL 重编 `servo-bridge`（含 `wait` 方法）+ `browserd-mcp`（`step_action wait`） | `/root/g0c/target-linux/debug/servo-bridge`、`/root/g3/servo-core/target/debug/browserd-mcp` 时间戳更新；`build-bridge.log` 无 error | 进行中（rust-lld 链接中） |
| 0.2 | 重跑 `gate3/servo-bridge/login_flow.py`（真实站点 practicetestautomation.com 公开凭据 `student`/`Password123`） | 日志出现 `Logged In Successfully` / `logged-in-successfully`，`login_ok: True`，`LOGIN_EXIT=0` | 待 0.1 |
| 0.3 | Windows 重编 `shell-servo-smoke.exe`（含 4 窗格 GPU 合成 pass，surfman WGL 真实驱动） | 新 exe 运行输出 `composite_pixels=480000 composite_red≈119377 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`gl_fences_ok>0`、`APP_EXIT=0` | 进行中（后台编译） |
| 0.4 | macOS CI `b14-macos-servo-bridge`（run 52327698451，已用重生成的 g3b 补丁触发） | 补丁步骤通过；若构建/e2e 失败则修 workflow 并重跑 | 进行中（排队/运行） |
| 0.5 | 把 0.2–0.4 结果写入 `servo-core/gate3/探针清单.md`、`servo-core/README.md`、`CoDriving-进度总览.md`、`CoDriving-验收对照.md`、`human-shell/docs/gate2-探针清单.md`、`human-shell/docs/gate3-探针清单.md` 并提交推送 | 四仓 `git status` 干净、`origin/main` 同步 | 待 0.2–0.4 |

## 1. Gate 3 真实站点流程补全（T+2h → T+5h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 1.1 | 登录流程负向用例：错误密码 → 页面出现 `Your password is invalid!`，不跳转 | `login_flow.py --negative` 或新脚本 `login_flow_negative.py`，`login_ok: True`（负向断言） |
| 1.2 | 登录后动作：点击 `Log out` 返回登录页；验证 `logged-in-successfully` 页面标题/正文 | 脚本输出 `logout_ok: True` |
| 1.3 | 第二个真实站点登录流程（如 `https://the-internet.herokuapp.com/login`，公开凭据 `tomsmith`/`SuperSecretPassword!`） | `login_flow_site2.py`，`login_ok: True` |
| 1.4 | 验证码/挑战流程：本地 mock 挑战页（含 `#captcha` 元素）→ `browserd-mcp` 检测到挑战 → 会话 `Handoff-Suspended`（`-32007`）→ 人类 `handoff.release` → 恢复；真实站点遇验证码时同样走人工接管 | `captcha_handoff.py` 实跑 `suspended=True` → `released=True`；文档说明「不自动求解验证码，按人机共驾协议转人工」 |
| 1.5 | 登录流程中的脱敏校验：Spool 中不出现 `Password123`/`SuperSecretPassword!` 明文 | `bg-cli search Password123` 0 命中；`search 语义树` 命中 |

## 2. Gate 3 WPT 与浏览器内核验证（T+5h → T+8h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 2.1 | WPT 扩跑：`dom/parsing`、`dom/url`、`dom/workers`、`dom/events`（`--timeout-multiplier 4`）、`dom/nodes`（`--timeout-multiplier 4` 全量复跑） | 记录每个目录通过/失败数、失败用例清单；日志存 `/root/g3/wpt-*.log` |
| 2.2 | `GamepadEvent` 未实现：评估在 fork 中补最小 `GamepadEvent` 构造函数的可行性（或明确记录为上游限制并给出 issue 链接） | 结论 + 若实现则 `dom/events` 218 全过 |
| 2.3 | `dom/xpath-evaluation-detached-nodes.html` 预期 TIMEOUT 被记 CRASH：确认是 runner 行为还是真实崩溃，记录结论 | 文档记录 |
| 2.4 | 性能基线：`navigate` 延迟、`semantic.get_tree` 延迟、内存占用（WSL2 实跑 5 个站点各 3 次） | `gate3/servo-bridge/perf_baseline.py` + 结果表 |

## 3. human-shell Gate 2/3 补全（T+8h → T+11h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 3.1 | S8 输入法矩阵：WSL2 安装 `ibus` + `ibus-pinyin`/`ibus-libpinyin`，`WINIT_SMOKE_IME=1` 实跑（Xvfb + ibus-daemon） | `ime commit=...` 记录；若 ibus 在 Xvfb 下不可用则如实记录原因 |
| 3.2 | Windows 原生 IME 探测：检查本机是否有可用中文输入法（`Get-WinUserLanguageList`），尝试 `WINIT_SMOKE_IME=1` 实跑 | 结果记录（成功或明确说明无法自动化） |
| 3.3 | Windows 侧 `winit-smoke` + `browserd-mcp` + `bg-cli` 重跑（重建 Windows `browserd-mcp.exe`/`pool-ctl.exe`/`bg-cli.exe`，target 放 `D:/capy-build/g0-g1-target`，控制体积） | Windows 原生 `navigate`/`step_action`/`semantic.get_tree`/Handoff Dock 实跑记录 |
| 3.4 | `shell-servo-smoke` 4 窗格合成 pass 在 Windows 原生 WGL 的实跑（接 0.3） | `composite_*` 记录 + 文档 |
| 3.5 | 补充单元/集成测试：`shell-compositor` 合成 pass 边界、`shell-ime` 候选窗坐标、`shell-tiling` 多窗格布局 | `cargo test` 新增测试通过 |

## 4. browse-graph 与混沌/安全回归（T+11h → T+13h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 4.1 | `browse-graph` 全量测试 + 新增 Spool CRC/中断恢复/搜索脱敏用例 | `cargo test` 全过；新增测试记录 |
| 4.2 | `servo-core` `chaos-suite` 5 场景在 WSL2 复跑（SHM 违约 / 强杀轮换 / 高内存冷驱逐 / `lease.preempt` 幂等 / Spool CRC 门控） | 5 场景全过日志 |
| 4.3 | 安全回归：`mask_secrets` 对密码/令牌/邮箱的脱敏矩阵；审计日志不含明文 | 测试通过 + 文档 |
| 4.4 | `servo-core` / `human-shell` / `browse-graph` 三仓 `cargo test` 全量复跑 | 三仓测试数记录 |

## 5. CI 与工程化（T+13h → T+14.5h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 5.1 | 新增 GitHub Actions：`servo-core` Linux 测试（`cargo test`）、`human-shell` Linux 测试、`browse-graph` Linux 测试 | workflow 文件 + 一次成功 run |
| 5.2 | `cargo fmt --check` / `cargo clippy` 清理（只修不破坏行为） | 记录结果 |
| 5.3 | 清理临时文件与 C: 盘空间（保留证据日志，删除中间 target） | `df -h /c` 记录 |
| 5.4 | 最终验收报告：`CoDriving-验收对照.md` 更新 + 四仓提交推送 + 总结 | 四仓 `origin/main` 同步 |

## 6. 任务池（有余力继续做，按优先级）

- P1：`servo-bridge` 增加 `key`/`press` 动作（真实键盘事件注入），用于表单提交与快捷键测试。
- P1：`browserd-mcp` 增加 `session.screenshot`（从 `servo-bridge` 的 `HeadlessTileContext` 回读像素并编码 PNG），用于真实页面截图证据。
- P1：`human-shell` `winit-smoke` 在 WSL2 上跑完整 Handoff Dock + 命令面板 + 平铺键位回归。
- P2：`servo-core` `gate3/servo-bridge/site_baseline.py` 扩展到 8 个站点并记录加载耗时。
- P2：`browse-graph` 增加 `bg-cli` 查询性能基准。
- P2：`human-shell` `shell-hud`/`shell-widgets` 增加渲染快照测试。
- P3：整理 `gate3/探针清单.md` 的 B1–B17 证据索引与复现命令清单（`REPRO.md`）。
- P3：为 macOS 增加 `human-shell` CI（`cargo test` + `winit-smoke` 编译检查）。

## 7. 风险与降级

- **WSL 链接慢**：`servo-bridge` 带 debuginfo 链接约 15–20 分钟；后台 op 超时设 7200s，不阻塞等待，期间做其他任务。
- **磁盘空间**：Windows 构建 target 已迁至 `D:/capy-build/{servo-target,g0-g1-target,winit-smoke-target}`（`C:/tmp` 下旧路径为指向 D: 的 junction）；各 `C:\tmp\*.bat` 启动前先跑 `C:\tmp\disk-guard.ps1` 检查 D: 空间（servo ≥15GB、其余 ≥5GB），servo 构建带 `CARGO_PROFILE_DEV_DEBUG=line-tables-only`（或 0）+ `CARGO_INCREMENTAL=0` 控制体积；当前 C: 36.97GB / D: 52.28GB 可用。
- **网络不稳**：GitHub API/推送可能 TLS 超时，重试 3–5 次；CI 结果用 `gh run view` 重试获取。
- **无法本机验证项**：macOS 原生拼音（无 macOS 环境）、验证码自动求解（不做，转人工接管）、全量 WPT（仅扩跑 dom 子集）——如实标注，不虚报。

## 8. 执行结果（2026-12-29 收尾）

| 项 | 结果 |
| --- | --- |
| 0.1–0.5 收尾 | ✔ `servo-bridge`（`wait`/`key`/`screenshot`）与 `browserd-mcp`（`step_action wait/key/press`、`session.screenshot`）WSL 重编通过；真实站点 5 个流程（登录/负向/登出/第二站点/验证码接管）全过；Windows 4 窗格 GPU 合成 pass 两次一致；macOS CI `b14-macos-servo-bridge` run 52451488704 与 52452351086 全绿（含 `key_screenshot_e2e.py`）；文档全部更新并推送 |
| 1 Gate 3 真实站点流程 | ✔ 1.1–1.5 全部完成（B18） |
| 2 WPT 与内核验证 | ✔ 2.1 扩跑 868 测试（825 通过、1 TIMEOUT、36 unexpected subtest，失败集中在 `/storage/` Storage Buckets 未实现）；2.2 GamepadEvent 根因定位（`gamepad` feature 未启用）并重编复测通过；2.3 `xpath-evaluation-detached-nodes` 为 runner 归类差异；2.4 性能基线完成 |
| 3 human-shell Gate 2/3 | ✔ 3.1 `ibus` + `libpinyin` 通过；3.2 Windows IME 探测如实记录（无头自动化不可行）；3.3 Windows `winit-smoke` + MCP + servo-bridge 重跑通过；3.4 Windows 4 窗格 GPU 合成 pass 通过；3.5 新增 2 个状态快照测试（human-shell 26 passed） |
| 4 browse-graph 与混沌/安全 | ✔ 4.1–4.4 全过（browse-graph 21 passed；`chaos-suite` 5/5 PASS；`mask_secrets_matrix` 新增；三仓测试复跑通过） |
| 5 CI 与工程化 | ✔ 5.1 三仓 Linux CI 通过 + `human-shell`/`browse-graph` macOS CI 通过；5.2 fmt 整体重排 + clippy 清理（三仓 `cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets` 0 警告；servo-core 2 个公开 API `too_many_arguments` 加 `#[allow]`、human-shell `FindState::next` → `next_match`；CI 加 `cargo fmt --check`）；5.3 磁盘 C: 25.22GB / D: 55.49GB 可用；5.4 `CoDriving-验收对照.md` 更新 |
| 6 任务池 | ✔ P1 `key`/`press` 与 `session.screenshot` 完成并三平台验证；✔ P2 8 站点基线（6 站正常 + wikipedia/HN 渲染 Servo 错误页，如实记录）、`bg-cli bench` WSL2 复跑（p50 10.813ms / p95 13.281ms PASS）、2 个状态快照测试；✔ P3 `gate3/REPRO.md` 证据索引、`human-shell`/`browse-graph` macOS CI；✔ P1 `winit-smoke` 完整 Handoff Dock + 命令面板 + 平铺键位回归（`tools/winit-smoke/regression.sh`，WSL2 Xvfb + xdotool，纯键位与 MCP 两种模式均 `REGRESSION_EXIT=0`，日志 `/tmp/winit-smoke-regression.log`） |
| 未做/未验证 | macOS 原生拼音（无 macOS 环境）、验证码自动求解（不做，转人工接管）、全量 WPT（`dom/` 全量 + `html/` 子集/其余目录已跑，`css/` 仅代表目录） |
