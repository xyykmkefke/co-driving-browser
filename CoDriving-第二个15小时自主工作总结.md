# 第二个 15 小时自主工作总结（2026-12-29 16:50 UTC → 2026-12-30 07:50 UTC）

> 对应计划：[`CoDriving-第二个15小时自主工作计划.md`](CoDriving-第二个15小时自主工作计划.md)
> 起点：根 `v3.4` / 三子仓 `v1.0.0`；WPT 已跑 `dom/` 全量 + `html/` 子集；三仓 CI 建立但 GitHub Actions 因账号计费无法启动。
> 版本：根 `v3.5` / 三子仓 `v1.1.0`（2026-12-30）。

## 1. 完成情况

| 计划项 | 状态 | 结果摘要 |
| --- | --- | --- |
| §0 WPT 滚动（`html/browsers` + `html/` 小目录） | 完成 | `html/browsers` 841（833 as expected）、`html/` 小目录 10 个 614（358 as expected + 91 skipped）；结果写入 `servo-core/gate3/探针清单.md` B16 与根文档 |
| §1 WPT 覆盖扩展 | 完成 | `html/semantics` 3208（3031）、`html/canvas` 4099（4078）、`js-misc` 12 个 JS API 目录 4995（4647）、`css/` 全量 86 目录 35148（30925，88%，49 个目录 `EXIT=0`）、batch5/batch6 其余顶层目录（`referrer-policy` 1483 全过、`svg` 1594、`content-security-policy` 958、`mathml` 630、`wasm` 626 全过、`websockets` 800 全过、`xhr` 442 全过、`editing` 891 全过、`shadow-dom` 390 等）；新建 `gate3/wpt-results.md` 与 `gate3/wpt-run.sh` |
| §2 工程化与仓库标准 | 完成 | 三仓 `cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets -- -D warnings` 0 警告，CI 加对应步骤；GitHub 标准文件（`CONTRIBUTING.md`、`SECURITY.md`、ISSUE/PR 模板）；四仓 `docs/ARCHITECTURE.md`（mermaid）；Windows 原生复跑 `servo-core` 33 / `human-shell` 34 / `browse-graph` 21 passed；四仓转公开（2026-12-30）后手动触发 CI 全部 success |
| §3 质量与性能 | 完成 | `browse-graph` `rebuild()` 批处理 `set_ledger_seq`/`set_stream_watermark`：同负载 2960.5ms → 2399.7ms（约 −19%），空闲复测 1921.1ms；`bg-cli bench` 加 `near_duplicates` 计时（10k 节点 9.4ms，暂不分桶）；`servo-core` `mask_secrets` +10 组用例、`zenith-arbiter` +5 测试（34 Linux / 33 Windows）；`human-shell` `shell-tiling`/`shell-ime` +6、`shell-hud` +2（34 passed）；三仓 fmt/clippy/test 全绿 |
| §4 端到端复跑 | 完成 | WSL2：`e2e_drive.py`（单进程 19→21 / 多进程 17→19）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py`、`login_flow*.py`、`logout_flow.py`、`captcha_handoff.py` 全 `EXIT=0`；`winit-smoke` 回归（纯键位 + MCP）`REGRESSION_EXIT=0`；`shell-servo-smoke` `frames=5060 gl_fences_ok=5060 composite_red=119377 EXIT=0`；Windows 原生 4 个 e2e + `winit-smoke.exe`（`frames=523674`）+ `shell-servo-smoke.exe`（`frames=4700 gl_fences_ok=4701`）全 `EXIT=0`；站点基线 6/8 站正常（wikipedia/HN 本机网络不可达）；`perf_baseline` `navigate p50=444.0ms / p95=1622.9ms` |
| §5 收尾 | 完成 | 文档随结果滚动更新；四仓 `main` 与 `origin/main` 同步；WPT/端到端日志镜像 `D:/capy-build/wpt-logs/` |
| §6 任务池 | 完成 P1/P2/P3 可做项 | `wpt-results.md` 失败归因（媒体栈/WebGL/Gamepad/Storage Buckets/Reporting API/Service Worker/Cache Storage/SharedArrayBuffer/`window.open` 等）；`shell-hud` 新增命令面板过滤与多条目 Handoff Dock 快照测试；四仓 README 加「参考与致谢」与 `docs/ARCHITECTURE.md` 链接；`servo-bridge/README.md` 补 `wpt-run.sh`/`wpt-results.md` 链接与 `request_id` 幂等说明 |

## 2. 关键改动

### `servo-core`

- `zenith-ipc` `mask_secrets` 追加矩阵用例（token/JWT/邮箱/手机号/URL query）；`zenith-arbiter` +5 测试（冷驱逐边界、背压、租约抢占）。
- 文档：`gate3/wpt-results.md`（逐目录汇总 + 失败归因）、`gate3/wpt-run.sh`（参数化 WPT 复现脚本）、`gate3/REPRO.md` WPT 章节、`docs/ARCHITECTURE.md`。

### `human-shell`

- `shell-tiling`/`shell-ime` +6 测试、`shell-hud` +2 测试（含 `hud_state_snapshot`、`command_palette_filtering_order_and_wrap`、`handoff_dock_multi_entry_state_snapshot`）；`docs/ARCHITECTURE.md`。

### `browse-graph`

- `rebuild()` 性能优化（批处理 `set_ledger_seq`/`set_stream_watermark`，−19%）；`bg-cli bench` 新增 `near_duplicates` 计时行；`docs/ARCHITECTURE.md`。

### 根仓与仓库治理

- 四仓标准文件（`CONTRIBUTING.md`、`SECURITY.md`、ISSUE/PR 模板、`docs/ARCHITECTURE.md`、`NOTICE`）；公开前扫描工作区与历史确认无真实密钥/凭据，清理了 `servo-core/fork/*.patch` 头部与 `gate0a` 文档中的个人邮箱/本机路径；四仓转公开（2026-12-30）；历史提交身份改写为 `Deckard <110240025+xyykmkefke@users.noreply.github.com>`。

## 3. 验证记录

### 本地

- 三仓单元/集成测试：`servo-core` 34 passed（Linux）/ 33 passed（Windows）、`human-shell` 34 passed、`browse-graph` 21 passed；`cargo fmt --check` 0 差异、`clippy -D warnings` 0 警告。
- WPT：`css/` 全量 86 目录 35148 测试、30925 as expected（88%）；batch5/batch6 顶层目录逐目录结果见 `servo-core/gate3/wpt-results.md`。
- 端到端：WSL2 与 Windows 原生两侧全部通过（见 §1 §4 行）。
- 性能：`browse-graph` `bg-cli bench` 查询 `p50=8.908ms / p95=10.317ms` PASS；重建 1921.1ms（空闲）；`near_duplicates` 9.4ms。

### GitHub Release

- 根仓 `v3.5`（2026-12-30）；三子仓 `v1.1.0`。

### CI

- 四仓转公开后手动触发全部 success：`servo-core` linux-tests（run 52681125910）+ b14-macos-servo-bridge（52681259183）、`human-shell` linux-tests（52681130786）+ macos-tests（52681134725）、`browse-graph` linux-tests（52681139016）+ macos-tests（52681143241）。

## 4. 未完成与风险

- WPT 未全量：`css/` 全量已跑，`/storage/`、`webgl`/`webgpu`/`svg`/`mathml`/`webrtc`/`service-workers` 等其余顶层目录未跑（后续轮次扩展）；`css/` 低通过率目录（`css-view-transitions`、`css-typed-om`、`css-highlight-api`、`css-anchor-position`、`css-contain`、`css-layout-api`、`motion`、`css-multicol` 等）为 Servo 未实现对应规范。
- 外网不可达站点：`wikipedia.org`、`news.ycombinator.com` 本机 curl 15s 超时（记录为网络原因，非引擎问题）。
- 长期不做项：验证码自动求解（按人机共驾协议转人工接管）、Storage Buckets API（Servo 上游未实现）。

## 5. 结论

本轮把 WPT 从 `dom/`+`html/` 子集扩到 `css/` 全量 86 目录 + 其余顶层目录第一批（batch5/batch6），把 fmt/clippy 门禁、GitHub 标准文件、四仓架构图补齐，并解除 GitHub Actions 计费阻塞（四仓转公开后 CI 全绿）；`browse-graph` `rebuild()` 提速约 19%；发布根 `v3.5` / 三子仓 `v1.1.0`。
