# 项目进度总览（截至 2026-12-28）

> 四个仓库：根仓 `co-driving-browser` + `servo-core` + `human-shell` + `browse-graph`，均以 `main` 为唯一分支并同步 `origin/main`。
> 本文件只记录**已实测**的状态；未验证项明确标注「待对应平台 / 待联调」。

## 门禁状态

| 门禁 | 状态 | 证据 |
| --- | --- | --- |
| Gate 0a | ✔ 通过 | [`servo-core/gate0a/探针清单.md`](servo-core/gate0a/探针清单.md) |
| Gate 0b | ✔ 通过 | [`servo-core/gate0b/探针清单.md`](servo-core/gate0b/探针清单.md) |
| Gate 0c | ✔ 通过（含 macOS C2 via CI） | [`servo-core/gate0c/探针清单.md`](servo-core/gate0c/探针清单.md) |
| Gate 1 | ✔ 通过（G1–G5，含 fork 原生 `SetTrustedInputValue`） | [`servo-core/gate1/探针清单.md`](servo-core/gate1/探针清单.md) |
| Gate 2 第 2 项（`browse-graph`） | ✔ 通过（双模检索 p50 9.18ms / p95 10.55ms、域 ACL + 防注入 MCP、删库重建 `missing_cas=0`） | [`browse-graph/docs/gate2-探针清单.md`](browse-graph/docs/gate2-探针清单.md) |
| Gate 2 第 1 项（`human-shell`） | ◑ 平台无关核心通过（S1–S7）；S9 直接 `RenderingContext` 接线 + 真实 GL Fence + 4 窗格 GPU 合成 pass 通过（本机可验证部分，WSL2 Xvfb 与 Windows 原生 WGL `tools/shell-servo-smoke`）；S8 Linux `fcitx5` + `ibus` 部分通过（WSL2 Xvfb + fcitx5 pinyin / ibus-libpinyin + winit XIM），macOS 原生拼音待对应平台 | [`human-shell/docs/gate2-探针清单.md`](human-shell/docs/gate2-探针清单.md) |
| Gate 3（`browse-graph` 侧） | ✔ 通过（T1–T8：simhash 近重复、`browse-graphd`、Spool 混沌回归、开放格式导出、完整性校验、MCP 只读聚合工具 `list_gaps`/`graph_stats`） | [`browse-graph/docs/gate3-探针清单.md`](browse-graph/docs/gate3-探针清单.md) |
| Gate 3（`servo-core` 侧） | ✔ 通过（B1–B18：`browserd-mcp` 完整适配器、`zenith-arbiter`、`zenith-shm`（Linux 真实 `memfd` 双映射 + `rkyv` 校验）、`zenith-pool`（含 `RealContentPool` + `pool-ctl` 管理真实 Servo Content Worker；Linux/WSL2 与 Windows 强杀后均自动拉起新内容进程）、`chaos-suite` 5 场景、适配器↔Worker 池联动、语义树返回脱敏、MCP 协议兼容、SHM 帧校验与强杀轮换联动、`gate3/servo-bridge` 在 WSL2 与 Windows 上驱动真实 Servo `WebView` 端到端（`navigate`/`step_action`/`semantic.get_tree`/`wait`，含多进程内容子进程）、真实站点登录/登出/负向/第二站点/验证码接管流程（practicetestautomation.com 公开凭据登录成功、错误密码 `Your password is invalid!`、`Log out` 回登录页、demo.guru99.com 真实 form POST `Successfully Logged in...` 且 Spool 无明文密码、挑战页 Agent 会话 `-32005 Handoff-Suspended` → 人类接管手动完成验证）、WPT 核心子集 19 测试全过（全目录：`dom/nodes` 453 测试 450 通过 + 3 个 `NodeList` debug 超时，`--timeout-multiplier 4` 重跑 3 个全部通过；`dom/events` 218 测试 217 通过 + 1 个 GamepadEvent 未暴露；`html/dom` 391 测试全过、`dom/collections` + `dom/abort` + `dom/traversal` + `dom/ranges` 118 测试全过、`dom/lists` + `dom/observable` + 6 个顶层 dom 测试 62 个中 61 通过 + 1 个预期 TIMEOUT 被记为 CRASH；扩跑 `dom/events dom/nodes url console hr-time gamepad touch-events storage` 868 测试 825 通过 + 1 TIMEOUT + 36 unexpected subtest（22 个 `/storage/` Storage Buckets 未实现 + GamepadEvent 未暴露），`url`/`console`/`hr-time`/`gamepad`/`touch-events` 全过；GamepadEvent 用 `--features "bundled,harfrust,js_jit,multiprocess,gamepad"` 重编 servoshell 后复测通过）、常访问站点公开页基线 + 性能基线（navigate p50 244.1ms / p95 6079.1ms，semantic.get_tree p50 1700.0ms / p95 6471.9ms）、真实键盘事件（key/press）与截图（session.screenshot）、真实鼠标/滚轮/历史导航（click_at/hover/wheel/back/forward/reload，interaction_e2e.py 全过）、真实表单控件（type_keys/scroll_by/select，form_controls_e2e.py 全过）） | [`servo-core/gate3/探针清单.md`](servo-core/gate3/探针清单.md) |
| Gate 3（`human-shell` 侧） | ☑ 通过（本机可验证部分，D1–D14）：平台无关核心 + `tools/winit-smoke` 在 WSL2 Xvfb X11 与 Windows 原生窗口创建真实 winit 0.30 窗口、xdotool 键位驱动分割/关闭/命令面板、合成面 `present`/`wait_fence`；经 `browserd-mcp` 控制面驱动真实 Servo `WebView`（`navigate` Complete、13 节点、脱敏）；Agent 越域 `-32007` → `Handoff Dock` 真实 winit 浮窗（X11 窗口树可观测）→ 人类释放 → `handoff.release`（`released=true, was_suspended=true`）→ 恢复 `Human-Owned`；浮窗用 surfman widget surface + GL 自绘内容（WSL2 Xvfb `highlight_pixels=4920 total_pixels=43200`、Windows 原生 `highlight_pixels=7440 total_pixels=97200`，`APP_EXIT=0`）；S9 4 窗格 GPU 合成 pass 已在 Windows 原生 WGL（真实 GPU 驱动）实跑通过（`composite_red=119561 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`gl_fences_ok=1161`、`APP_EXIT=0`） | [`human-shell/docs/gate3-探针清单.md`](human-shell/docs/gate3-探针清单.md) |

## 本机可验证的测试规模（Windows + WSL2 Linux，2026-12-28）

| 仓库 | 测试 | Windows | Linux（WSL2 Ubuntu 24.04） |
| --- | --- | --- | --- |
| `servo-core` | `browserd-mcp` gate3 10、`chaos-suite` 1、`zenith-arbiter` 2、`zenith-ipc` gate1 6（含 `mask_secrets_matrix`）、`zenith-pool` 3（含 `RealContentPool`）、`zenith-shm` 6（Linux 7，含真实 `memfd` 双映射） | 27 passed / 0 failed | 29 passed / 0 failed |
| `browse-graph` | graph-cas 3、graph-dag 3、graph-index 6、graph-ingest chaos 5（含 `redacted_disposition_and_search_acl`）、graph-ledger 1、graph-mcp 2 + gate2 1 | 21 passed / 0 failed | 21 passed / 0 failed |
| `human-shell` | shell-app 6、shell-compositor 3、shell-hud 6（含 `hud_state_snapshot`）、shell-ime 3、shell-tiling 4、shell-widgets 4（含 `widgets_state_snapshot`）；另有独立 workspace `tools/winit-smoke`（X11 真实窗口事件循环 smoke，WSL2 Xvfb + xdotool 实跑 exit 0）与 `tools/shell-servo-smoke`（S9 直接 `RenderingContext` 接线，WSL2 Xvfb 实跑 `frames=9700 fences_ok=9700`、回读 `red=477474`、`APP_EXIT=0`；Windows 原生 WGL 实跑 `frames=7300 fences_ok=7301`、回读 `red=478239`、`APP_EXIT=0`；WSL2 追加真实 GL Fence 与 4 窗格 GPU 合成 pass `gl_fences_ok=3540`、`composite_red=119377 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`panes=5 active_surfaces=4`、`APP_EXIT=0`；Windows 原生 WGL 重编后 4 窗格 GPU 合成 pass 两次一致：`frames=1160/1220 fences_ok=1161/1221 gl_fences_ok=1161/1221 composite_red=119561 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`APP_EXIT=0`） | 26 passed / 0 failed | 26 passed / 0 failed |

## 仍未做（需对应平台 / 真实 Servo / 网络环境）

- `human-shell` Gate 2 S8 剩余：macOS 原生拼音（无 macOS 环境）；Linux `fcitx5` 与 `ibus` 两部分已通过（WSL2 Xvfb + fcitx5 5.1.7 + pinyin / ibus 1.5.29 + ibus-libpinyin 1.15.7 + winit XIM，候选窗坐标零偏移）。S9：`tools/shell-servo-smoke` 已在 WSL2 Xvfb 与 Windows 原生 WGL（真实 GPU 驱动）跑通直接 `RenderingContext` 接线、真实 GL Fence 与 4 窗格 GPU 合成 pass（Windows 两次一致：`composite_red=119561 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`gl_fences_ok=1161/1221`、`APP_EXIT=0`）。
- `human-shell` Gate 3 D4：WSL2 Xvfb/Windows 原生窗口事件循环、合成面 `present`/`wait_fence`、`handoff.release` 控制面闭环、`Handoff Dock` surfman widget surface + GL 自绘内容与回读校验均已跑通；S9 4 窗格 GPU 合成 pass 已在 Windows 原生 WGL 实跑通过。
- `servo-core`：B14 已在 Linux/WSL2、Windows 与 macOS（GitHub Actions `b14-macos-servo-bridge` run 52451488704、52452351086、52463659438 与 52467092167 全绿：补丁应用 + `servo-bridge`/`browserd-mcp` 构建 + `e2e_drive.py` 单进程与多进程 + `key_screenshot_e2e.py` 真实键盘事件与截图 + `interaction_e2e.py` 真实鼠标/滚轮/历史导航 + `form_controls_e2e.py` 真实逐字符输入/Scroll 事件/`<select>` EmbedderControl）三平台通过 `gate3/servo-bridge` 实跑；Windows 侧 `browserd-mcp.exe` 已重编（含新动作），`servo-bridge.exe` 重编中（含新桥方法）；未配置 `BROWSERD_SERVO_BRIDGE` 时仍走适配器内占位。
- Gate 3 第 2 项剩余：真实站点登录/登出/负向/第二站点/验证码接管流程已通过（B18：practicetestautomation.com 公开凭据登录成功、错误密码 `Your password is invalid!`、`Log out` 回登录页、demo.guru99.com 真实 form POST `Successfully Logged in...` 且 Spool 无明文密码、挑战页 Agent 会话 `-32005 Handoff-Suspended` → 人类接管手动完成验证；验证码不自动求解）；WPT 扩跑 868 个测试：825 通过、1 个 TIMEOUT（`dom/nodes/moveBefore/moveBefore-range-iframe-crash.html`）、36 个 unexpected subtest（22 个 `/storage/` Storage Buckets API 未实现 + GamepadEvent 未暴露 + 其余子测试）；GamepadEvent 用 `--features "bundled,harfrust,js_jit,multiprocess,gamepad"` 重编 servoshell 后复测通过（`Subtests passed 1/1. Unexpected 0`）；`dom/nodes` 3 个 `NodeList-static-length-getter-tampered-indexOf` 在 debug 构建下 77s 超时（`--timeout-multiplier 4` 重跑全部通过）；全量 `dom/` 目录 865 测试：`863 ran as expected`、1 个 TIMEOUT（`moveBefore-range-iframe-crash.html`）、1 个 CRASH [expected TIMEOUT]（`xpath-evaluation-detached-nodes.html`）；非全量 WPT（`html/`、`css/` 未全量）。
- `browse-graph`：`rebuild` 在 10k 节点 debug 构建约 97s（仅记录未优化）；`near_duplicates` 为全表扫描（10k 内可接受）。

## 下一步建议顺序

1. 在 macOS / Linux 桌面补 S8 输入法矩阵（Linux `fcitx5` 已在 WSL2 Xvfb 通过；真实 GPU 合成与 4 窗格覆盖层渲染已在 Windows 原生 WGL 实跑通过）。
2. macOS 侧真实 Servo `WebView` 已通过 CI `b14-macos-servo-bridge` 验证（run 52451488704 全绿）；`human-shell` 与 `browse-graph` 已加 macOS CI `macos-tests`（run 52454213582 / 52454014863 均 success，含快照测试与 clippy 清理后的最新提交）；后续可在 macOS 桌面补 S8 原生拼音。
3. 补真实站点登录/验证码基线（需账号凭据）；扩大 WPT 覆盖并处理 `dom/events` 的 GamepadEvent 未实现失败。
