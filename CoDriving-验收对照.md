# Gate 0–3 验收对照报告

> 日期：2026-12-28（最近更新 2027-01-01）　｜　范围：根仓 `co-driving-browser` + `servo-core` + `human-shell` + `browse-graph`
> 规则：只记录**已实测**证据；每条判据区分「本机已验证」与「外部环境待验」。本机环境：Windows x86_64 + WSL2 Ubuntu 24.04（`Ubuntu2Test`，Xvfb + llvmpipe 软件 GL）。

## 1. 门禁总览

| 门禁 | 状态 | 证据 | 验证环境 |
| --- | --- | --- | --- |
| Gate 0a（无窗口缓存驻留） | ✔ 通过 | [`servo-core/gate0a/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate0a/探针清单.md) §9/§10（A0–A1、P1–P8） | Windows + fork `gate0a-p6p7` |
| Gate 0b（0px 几何等价 / 绘制归零 / SHM 违约） | ✔ 通过 | [`servo-core/gate0b/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate0b/探针清单.md) §7（B0–B4） | Windows + fork |
| Gate 0c（沙箱与 250ms 热轮换） | ✔ 通过 | [`servo-core/gate0c/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate0c/探针清单.md) §8/§9/§10（C0、C1a/C1b、C2、C3a/C3、C4a/C4） | WSL2 Linux + macOS 26 arm64 CI（C2） |
| Gate 1（ACL / 写三元组 / SessionPolicy / 脱敏 / Spool） | ✔ 通过 | [`servo-core/gate1/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate1/探针清单.md)（G1–G5，含 fork 原生 `SetTrustedInputValue`） | Windows + fork |
| Gate 2 第 2 项（`browse-graph` 检索与 MCP） | ✔ 通过 | [`browse-graph/docs/gate2-探针清单.md`](https://github.com/xyykmkefke/browse-graph/blob/main/docs/gate2-探针清单.md)（H1–H6；p50 9.184ms / p95 10.549ms） | Windows + WSL2 |
| Gate 2 第 1 项（`human-shell` OSR 壳层与输入法） | ◑ 本机可验证部分通过（S1–S7、S9 含 Windows 原生 WGL 4 窗格 GPU 合成 pass；S8 Linux `fcitx5` + `ibus` 均通过；macOS 原生拼音已搁置，不再作为验收项） | [`human-shell/docs/gate2-探针清单.md`](https://github.com/xyykmkefke/human-shell/blob/main/docs/gate2-探针清单.md)（S1–S9） | Windows + WSL2 Xvfb |
| Gate 3（`servo-core` 侧） | ✔ 通过 | [`servo-core/gate3/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate3/探针清单.md)（B1–B17） | Windows + WSL2 |
| Gate 3（`human-shell` 侧） | ☑ 通过（本机可验证部分，D1–D14） | [`human-shell/docs/gate3-探针清单.md`](https://github.com/xyykmkefke/human-shell/blob/main/docs/gate3-探针清单.md)（D1–D14） | Windows + WSL2 Xvfb |
| Gate 3（`browse-graph` 侧） | ✔ 通过 | [`browse-graph/docs/gate3-探针清单.md`](https://github.com/xyykmkefke/browse-graph/blob/main/docs/gate3-探针清单.md)（T1–T8） | Windows + WSL2 |

## 2. Gate 2 第 1 项（`human-shell`）逐条对照

| ID | 判据 | 证据 | 状态 |
| --- | --- | --- | --- |
| S1 | 三段式坐标变换往返零偏移 | `shell-tiling`：`three_stage_transform_zero_offset`、`candidate_rect_zero_offset` | ☑ 本机已验证 |
| S2 | 二叉树平铺布局与焦点跳转 | `shell-tiling`：`split_layout_and_close` | ☑ 本机已验证 |
| S3 | 输入法状态机 + dead-key + 候选框坐标 | `shell-ime`：`preedit_commit_dismissed`、`dead_key_compat`、`candidate_rect_zero_offset` | ☑ 本机已验证 |
| S4 | 自研页内查找栏 | `shell-widgets`：`find_in_page_next_prev_wrap` | ☑ 本机已验证 |
| S5 | `<select>` 下拉浮层 | `shell-widgets`：`select_popup_navigation` | ☑ 本机已验证 |
| S6 | 逐 `WebView` 帧调度器（60/20/0 fps） | `shell-app`：`frame_scheduler_tiered_refresh` | ☑ 本机已验证 |
| S7 | OS Keychain 来源绑定填充 | `shell-app`：`keychain_origin_binding` | ☑ 本机已验证 |
| S8 | Linux `fcitx5`/`ibus` 输入法矩阵（macOS 原生拼音已搁置） | WSL2 Xvfb + `fcitx5 5.1.7` + `pinyin` + winit XIM：`tools/winit-smoke` `WINIT_SMOKE_IME=1` 实跑 `ime preedit="" cursor=None` → `ime commit="你好"`，`ime summary preedit_count=1 commit_count=1 last_commit="你好"`，候选窗 `Fcitx5 Input Window 367x58+100+110` 与 `set_ime_cursor_area((100,100),(2,20))` 一致（x=100、y=110），`APP_EXIT=0`；WSL2 Xvfb + `ibus 1.5.29` + `ibus-libpinyin 1.15.7` + winit XIM：preedit 序列 `年→你→你和→你哈→你好` → `ime commit="你好"`，`ime summary preedit_count=7 commit_count=1 last_commit="你好"`，候选窗 `ibus-ui-gtk3 359x64+100+100` 位于光标区域原点（x=100、y=100），`APP_EXIT=0`；macOS 原生拼音无 macOS 环境 | ☑ Linux `fcitx5` + `ibus` 通过；macOS 已搁置（2026-12-31 决定，不再作为验收项） |
| S9 | winit/servo 壳层接线（真实窗口 + 合成面/GPU Fence + 覆盖层） | `tools/shell-servo-smoke`：winit 0.30 事件循环 + `shell-compositor` 合成面/GPU Fence + 真实 Servo `RenderingContext` 直接接线（`HeadlessTileContext`：surfman Generic + `RenderingContext`），WSL2 Xvfb 实跑 `frames=9700 fences_ok=9700 panes=2 active_surfaces=1`、回读 `pixels=480000 non_blank=480000 red=477474`、`title="Shell Servo S9" load_status="Complete"`、`APP_EXIT=0`（无 panic/segfault）；Windows 原生（surfman WGL）实跑 `frames=7300 fences_ok=7301`、回读 `pixels=480000 non_blank=480000 red=478239`、`APP_EXIT=0`；WSL2 追加真实 GL Fence（`gl_fences_ok=3540`）与 4 窗格 GPU 合成 pass（`gl.blit_framebuffer` 合成到纹理 FBO 左上象限 + 3 个覆盖层象限，回读 `composite_pixels=480000 composite_red=119377 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`panes=5 active_surfaces=4`、`APP_EXIT=0`）；Windows 原生（surfman WGL，真实 GPU 驱动）重编后 4 窗格 GPU 合成 pass 两次一致：`frames=1160/1220 fences_ok=1161/1221 gl_fences_ok=1161/1221 panes=5 active_surfaces=4 composite_pixels=480000 composite_red=119561 composite_green=120000 composite_blue=120000 composite_yellow=120000 title="Shell Servo S9" load_status="Complete"`、`APP_EXIT=0`；`tools/winit-smoke` 另验证真实 winit 窗口 + 键位驱动平铺/命令面板 + 合成面 `present`/`wait_fence` | ☑ 本机已验证（WSL2 Xvfb + Windows 原生 WGL 真实 GPU 驱动） |

**Gate 2 第 1 项结论**：S1–S7、S9 本机可验证部分通过（S9 含 WSL2 与 Windows 原生 WGL 上的真实 GL Fence 与 4 窗格 GPU 合成 pass）；S8 Linux `fcitx5` 部分通过（WSL2 Xvfb + fcitx5 pinyin + winit XIM）；macOS 原生拼音需在 macOS 平台补验。

## 3. Gate 3 逐条对照

### 3.1 `servo-core`（B1–B17）

| ID | 判据 | 证据 | 状态 |
| --- | --- | --- | --- |
| B1 | 完整适配器覆盖契约二 ACL 矩阵 | `bin/browserd-mcp/tests/gate3.rs::acl_matrix_full_adapter` | ☑ 本机已验证 |
| B2 | 写三元组 / 幂等 / 抢占 / 失败重试 | `gate3.rs::write_triplet_idempotency_preempt_and_retry` | ☑ 本机已验证 |
| B3 | 出口 PEP 与租约归属（`-32007` → `Handoff-Suspended` → `handoff.release`） | `gate3.rs::agent_egress_pep_handoff_release_and_lease` + stdio 实跑 | ☑ 本机已验证 |
| B4 | 出口脱敏 Spool 与真 `bg-cli` 闭环 | `gate3.rs::spool_export_desensitized_and_status` + 真 `bg-cli` | ☑ 本机已验证 |
| B5 | 审计日志 | `gate3.rs::acl_matrix_full_adapter` + `audit.tail` | ☑ 本机已验证 |
| B6 | 租约感知 `Cold-Evicted` 内存仲裁与背压 | `zenith-arbiter` 测试 + 适配器集成 | ☑ 本机已验证 |
| B7 | 违约子进程写 SHM 触发校验失败路径 | `zenith-shm` 测试（Windows 6 / Linux 7） | ☑ 本机已验证 |
| B8 | 随机强杀 Content Worker 与 `GAP_MARKER` | `zenith-pool --test gate3_pool` | ☑ 本机已验证 |
| B9 | 系统级混沌套件 5 场景 | `chaos-suite` 实跑 `5/5 PASS` | ☑ 本机已验证 |
| B10 | 适配器 ↔ 子进程池联动 | `gate3.rs::worker_pool_integration` | ☑ 本机已验证 |
| B11 | 语义树返回脱敏 | `gate3.rs::semantic_tree_is_desensitized` | ☑ 本机已验证 |
| B12 | MCP 协议兼容 | `gate3.rs::mcp_protocol_compat` | ☑ 本机已验证 |
| B13 | SHM 帧校验与强杀轮换联动 | `gate3.rs::shm_frame_validation_and_kill_rotate` | ☑ 本机已验证 |
| B14 | `browserd-mcp` 驱动真实 Servo `WebView`（`gate3/servo-bridge`） | WSL2 `e2e_drive.py`（单进程 + `--multiprocess`）；Windows 实跑；macOS CI `b14-macos-servo-bridge` run 52451488704 全绿（补丁应用 + 构建 + e2e 单进程 19→21 节点 / 多进程 17→19 节点 + `content-process` 拉起）；`key_screenshot_e2e.py`：`step_action key`/`press` 真实键盘事件（`type #q "hello"` + `key Enter` → 表单 GET 提交 `submitted.html?q=hello`，`key a` + `Control` → `keydown:a+ctrl`）与 `session.screenshot`（`take_screenshot` → 800×600 PNG 6725 字节、`non_blank_pixels=479481/480000`）；`interaction_e2e.py`：`click_at 80,40` → `real-click`、`hover 120,100` → `hovered`、`wheel 400,300 -600` → `scrollY=600`、`back`/`forward`/`reload` 历史导航（`INTERACTION_EXIT=0`）；`form_controls_e2e.py`：`type_keys #q "abc"` → `value=abc`、`scroll_by 600` → `scrollY=600`、`select` 按 index 1 → `b|1`、按 label `Gamma` → `c|2`（`FORM_CONTROLS_EXIT=0`）；Windows 原生（2026-12-29 重编 `servo-bridge.exe` 17:09 + `browserd-mcp.exe` 17:21 后）上述 4 个脚本全部通过（`e2e_drive.py` `EXIT=0`、`key_screenshot_e2e.py` `KEY_SCREENSHOT_EXIT=0`、`interaction_e2e.py` `INTERACTION_EXIT=0`、`form_controls_e2e.py` `FORM_CONTROLS_EXIT=0`） | ☑ 已验证（Linux/WSL2 + Windows 本机实跑；macOS via CI） |
| B15 | `zenith-pool` 管理真实 Servo Content Worker（`RealContentPool` + `pool-ctl`） | WSL2 与 Windows 均实跑 `real_worker_e2e.py`：`rotate` 后 `navigate` 加载目标页、语义树 11 节点、`registered content worker pids after rotate` 含新 PID、`new content worker spawned: True`、`bg-cli ingest events=2 gaps=2` | ☑ 本机已验证（Linux/WSL2 + Windows） |
| B16 | WPT 核心子集回归 | WSL2 `./mach test-wpt`：核心子集 19 测试全过；全目录 `dom/nodes` 453（450 通过 + 3 个 `NodeList` debug 超时，`--timeout-multiplier 4` 重跑 3 个全过）、`dom/events` 218（217 通过 + 1 个 GamepadEvent 未暴露）、`html/dom` 391 全过；`dom/collections` + `dom/abort` + `dom/traversal` + `dom/ranges` 118 全过；`dom/lists` + `dom/observable` + 6 个顶层 dom 测试 62 个中 61 通过 + 1 个 `dom/xpath-evaluation-detached-nodes.html` 预期 TIMEOUT 被记为 CRASH；扩跑 `dom/events dom/nodes url console hr-time gamepad touch-events storage`（`--timeout-multiplier 4`）868 个测试：825 通过、1 个 TIMEOUT（`dom/nodes/moveBefore/moveBefore-range-iframe-crash.html`）、36 个 unexpected subtest（22 个 `/storage/` Storage Buckets API 未实现 + GamepadEvent 未暴露 + 其余子测试），`url`/`console`/`hr-time`/`gamepad`/`touch-events` 全过；用 `--features "bundled,harfrust,js_jit,multiprocess,gamepad"` 重编 servoshell 后复测 `dom/events/Event-timestamp-high-resolution.https.html` 通过（`Subtests passed 1/1. Unexpected 0`，exit=0） | ☑ 本机已验证（非全量 WPT） |
| B17 | 常访问站点公开页基线 | WSL2 `site_baseline.py`：docs.rs / baidu.com / bing.com / example.com 均 `Complete`；`perf_baseline.py` 性能基线：navigate p50 244.1ms / p95 6079.1ms，semantic.get_tree p50 1700.0ms / p95 6471.9ms（每站 3 次） | ☑ 本机已验证（公开页） |
| B18 | 真实站点登录/登出/负向/第二站点/验证码接管 | WSL2 实跑 `login_flow.py`（practicetestautomation.com 公开凭据 `student`/`Password123`：`Logged In Successfully`、`Congratulations student`、`Log out`，`login_ok: True`）、`login_flow_negative.py`（错误密码 `Your password is invalid!` 且不跳转，`negative_login_ok: True`）、`logout_flow.py`（点击 `Log out` 回到登录页，`logout_ok: True`）、`login_flow_site2.py`（demo.guru99.com 真实 form POST `success.html` → `Successfully Logged in...`，`bg-cli search secret123` 无命中，`password_leaked_in_spool: False`，`site2_login_ok: True`）、`captcha_handoff.py`（Agent 会话遇挑战页 `-32005 Handoff-Suspended` → `handoff.release released=true was_suspended=true` → 人类手动完成 `Verified by human`，`captcha_handoff_ok: True`；不自动求解验证码） | ☑ 本机已验证（WSL2） |

### 3.2 `human-shell`（D1–D14）

| ID | 判据 | 证据 | 状态 |
| --- | --- | --- | --- |
| D1 | `Handoff Dock` 接管 / 外部逃生舱 | `shell-hud`：`handoff_dock_takeover_and_external_escape` | ☑ 本机已验证 |
| D2 | 一键派生协同（Split & Delegate） | `shell-hud`：`split_and_delegate_spawns_isolated_agent_session` | ☑ 本机已验证 |
| D3 | 租约感知 `Cold-Evicted` 内存仲裁与背压 | `shell-hud`：`lease_aware_cold_eviction_and_backpressure` | ☑ 本机已验证 |
| D4 | 真实窗口 / 控制面联调 | `tools/winit-smoke`：WSL2 Xvfb X11 与 Windows 原生窗口均创建真实 winit 0.30 窗口；经 `browserd-mcp` 驱动真实 Servo `WebView`（`load_status=Complete`、13 节点、`password=[REDACTED]`、`leaked=false`）；Agent 越域 `-32007` → `Handoff Dock` 真实 winit 浮窗（X11 窗口树可观测）→ 人类释放 → `handoff.release`（`released=true, was_suspended=true, owner=human`）→ `session.list` 恢复 `Human-Owned`；`Handoff Dock` 自绘内容：surfman widget surface + GL 清屏/高亮条 + 回读校验（WSL2 `highlight_pixels=4920 total_pixels=43200`、Windows `highlight_pixels=7440 total_pixels=97200`，`APP_EXIT=0`） | ☑ 本机已验证（WSL2 Xvfb + Windows 原生） |
| D5 | 命令面板模糊检索活跃与冷驱逐会话 | `shell-hud`：`command_palette_fuzzy_search_active_and_evicted` | ☑ 本机已验证 |
| D6 | 无头壳层会话接线 | `shell-app`：`shell_session_wires_handoff_delegate_and_palette` | ☑ 本机已验证 |
| D7 | 多窗格合成显存预算与 GPU Fence | `shell-compositor`：`surface_bytes_match_4k_math`、`budget_fallback_to_headless_and_cold_evict`、`gpu_fence_ordering_and_headless_no_submit` | ☑ 本机已验证 |
| D8 | Stylo 规则切换器 + 遥测 HUD | `shell-hud`：`style_switcher_and_telemetry_hud` | ☑ 本机已验证 |
| D9 | 其余 `EmbedderControl` 覆盖层 | `shell-widgets`：`embedder_controls_state_machines` | ☑ 本机已验证 |
| D10 | 全键盘平铺键位映射 | `shell-app`：`keymap_and_full_keyboard_tiling` | ☑ 本机已验证 |
| D11 | 工作区布局持久化 | `shell-tiling`：`workspace_persistence_roundtrip` | ☑ 本机已验证 |
| D12 | `ShellSession` ↔ `shell-compositor` 合成面接线 | `shell-app`：`shell_session_compositor_surfaces_and_fences` | ☑ 本机已验证 |
| D13 | `ShellSession` 工作区保存/恢复 | `shell-app`：`shell_session_workspace_save_and_restore` | ☑ 本机已验证 |
| D14 | winit 0.30 真实窗口事件循环 smoke | `tools/winit-smoke`：WSL2 Xvfb + xdotool `frames=3113051 fences_ok=3113051`、`dock_observed_poll=5 id=2097155`、`app_exit=0`；Windows 原生 `frames=347168 fences_ok=347168`、`app_exit=0`；Windows 原生 + MCP + servo-bridge 重跑：`navigate title="Winit Shell E2E" load_status=Complete`、`semantic.get_tree nodes=13 redacted=true leaked=false`、Agent 越域 `-32007` → `Handoff Dock` 浮窗（`highlight_pixels=7440 total_pixels=97200`）→ `handoff.release released=true was_suspended=true` → `restored=true`、`frames=402311 fences_ok=402311`、`APP_EXIT=0` | ☑ 本机已验证 |

### 3.3 `browse-graph`（T1–T8）

| ID | 判据 | 证据 | 状态 |
| --- | --- | --- | --- |
| T1 | `text_simhash` 近重复聚类 | `graph-cas`：`simhash_near_duplicates`；`graph-index`：`near_duplicates_clusters_similar_text` | ☑ 本机已验证 |
| T2 | `browse-graphd` 守护进程 | `browse-graphd --once` 实跑 | ☑ 本机已验证 |
| T3 | Spool 中断写入（截断行 / 坏行 / CRC 失败） | `graph-ingest --test chaos`：`interrupted_spool_truncated_line_and_crc_failure_stop_ack` | ☑ 本机已验证 |
| T4 | `GAP_MARKER` 与 `producer_epoch` 回退 | `graph-ingest --test chaos`：`gap_marker_and_producer_epoch_rollover` | ☑ 本机已验证 |
| T5 | 幂等重放 | `graph-ingest --test chaos`：`idempotent_replay_does_not_duplicate_ledger_or_index`、`preexisting_ack_skips_events` | ☑ 本机已验证 |
| T6 | 开放格式导出 | `graph-index`：`export_writes_markdown_and_manifest` + `bg-cli export` | ☑ 本机已验证 |
| T7 | 完整性校验 | `graph-index`：`verify_detects_integrity_problems` + `bg-cli verify` | ☑ 本机已验证 |
| T8 | MCP 只读聚合工具（`list_gaps` / `graph_stats`） | `graph-mcp --test gate2`：`gate2_mcp_auth_acl_audit_and_anti_injection` | ☑ 本机已验证 |

## 4. 本机已验证 vs 外部环境待验

**本机已验证（Windows + WSL2 Ubuntu 24.04）**

- Gate 0a/0b/0c、Gate 1 全部判据；Gate 2 第 2 项 H1–H6；Gate 3 `servo-core` B1–B18、`human-shell` D1–D14、`browse-graph` T1–T8。
- 测试规模：`servo-core` 33 passed（Windows）/ 34 passed（Linux，含 `mask_secrets_matrix`、`zenith-arbiter` 7 个）；`browse-graph` 21 passed / 21 passed（Linux，含 `redacted_disposition_and_search_acl`）；`human-shell` 34 passed / 34 passed（含 `hud_state_snapshot`、`widgets_state_snapshot`、`command_palette_filtering_order_and_wrap`、`handoff_dock_multi_entry_state_snapshot` 确定性状态快照测试、`shell-ime` 5、`shell-tiling` 8）；独立 workspace `tools/winit-smoke`、`tools/shell-servo-smoke` 在 WSL2 Xvfb 与 Windows 原生实跑 `APP_EXIT=0`；三仓新增 Linux CI workflow（`linux-tests.yml`，`cargo test --workspace --locked`）均通过（servo-core 40s、human-shell 33s、browse-graph 1m8s）；`human-shell` 与 `browse-graph` 新增 macOS CI `macos-tests.yml`（run 52454213582 / 52454014863 均 success）；`servo-core` macOS CI `b14-macos-servo-bridge` run 52451488704 与 52452351086 全绿。
- 真实 Servo 联调：`gate3/servo-bridge` 在 WSL2 与 Windows 驱动真实 `WebView`（`navigate` / `step_action` / `semantic.get_tree`）；`RealContentPool` + `pool-ctl` 在 WSL2 与 Windows 强杀内容进程后自动拉起新进程（B15）；`shell-servo-smoke` 在壳层进程内直接接线 `RenderingContext` 并回读真实像素（S9）；`winit-smoke` 的 `Handoff Dock` 用 surfman widget surface + GL 自绘内容并回读校验（D4）。
- 工程化检查（WSL2，2026-12-29）：`cargo fmt --all` 已整体重排三仓（servo-core 16 文件 / human-shell 6 文件 / browse-graph 11 文件），`cargo fmt --all -- --check` 三仓均 0 差异；`cargo clippy --offline --workspace --all-targets` 三仓均 0 警告（`servo-core` `zenith-ipc` 两个公开 API 的 `too_many_arguments` 加 `#[allow]`；`human-shell` `FindState::next` 改名 `next_match`；`browse-graph` 0 警告）；三仓 CI 已加 `cargo fmt --all -- --check` 步骤；重排后 WSL 复跑测试 `servo-core` 29 passed / `human-shell` 26 passed / `browse-graph` 21 passed。磁盘（2026-12-29 清理后）：Windows 构建 target 已迁至 D:（`D:/capy-build/servo-target`、`g0-g1-target`、`winit-smoke-target`），`C:/tmp` 下旧路径保留指向 D: 的目录 junction；`C:/tmp/*.bat` 启动前先跑 `C:/tmp/disk-guard.ps1`（servo 构建要求 D: ≥15GB，其余 ≥5GB），servo 构建设 `CARGO_PROFILE_DEV_DEBUG=line-tables-only`（或 0）+ `CARGO_INCREMENTAL=0` 控制体积；C: 可用 36.97GB，D: 可用 52.28GB。

**外部环境待验（本机无法验证，未虚报通过）**

- `human-shell` Gate 2 S8 剩余：macOS 原生拼音 —— **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**；Linux `fcitx5` 与 `ibus` 两部分已通过（WSL2 Xvfb + fcitx5 5.1.7 + pinyin / ibus 1.5.29 + ibus-libpinyin 1.15.7 + winit XIM）。
- `human-shell` S9：真实 GPU 合成已在 Windows 原生 WGL（真实 GPU 驱动）实跑通过（4 窗格 GPU 合成 pass 两次一致：`composite_red=119561 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`gl_fences_ok=1161/1221`、`APP_EXIT=0`）；WSL2 Xvfb 为 llvmpipe 软件 GL，亦已跑通真实 GL Fence 与 4 窗格 GPU 合成 pass。
- `servo-core` B14 的 macOS 侧（**macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**，以下为搁置前的历史记录）：已通过 GitHub Actions `b14-macos-servo-bridge`（`macos-latest` arm64 runner，run 52451488704、52452351086、52463659438 与 52467092167）全绿验证：补丁应用（servo v0.9.0 + gate0c/gate1/gate3）、`servo-bridge` 与 `browserd-mcp` 构建、`e2e_drive.py` 单进程（`navigate` `Complete`/`Servo Bridge E2E`、19→21 节点、`clicked-by-step-action=True`、`spool.status next_seq=2`）与多进程（17→19 节点、`content-process` 拉起、`multiprocess=true`）、`key_screenshot_e2e.py`（`Submitted|...submitted.html?q=hello`、`keydown:a+ctrl`、800×600 PNG 11684 字节、`non_blank_pixels=478785/480000`、`KEY_SCREENSHOT_EXIT=0`）、`interaction_e2e.py`（`click_at` → `real-click`、`hover` → `hovered`、`wheel` → `scrollY=600`、`back`/`forward`/`reload`、`INTERACTION_EXIT=0`）、`form_controls_e2e.py`（`type_keys` → `value=abc`、`scroll_by` → `scrollY=600`、`select` index 1 → `b|1`、label `Gamma` → `c|2`、`FORM_CONTROLS_EXIT=0`）均通过；`bg-cli` 步骤在 macOS runner 上因未构建 `browse-graph` 而跳过（`BG_CLI_BIN` 可指定）。
- Gate 3 第 2 项剩余：真实站点登录/登出/负向/第二站点/验证码接管流程已通过（B18：practicetestautomation.com 公开凭据登录成功、错误密码 `Your password is invalid!`、`Log out` 回登录页、demo.guru99.com 真实 form POST `Successfully Logged in...` 且 Spool 无明文密码、挑战页 Agent 会话 `-32005 Handoff-Suspended` → 人类接管手动完成验证；验证码不自动求解）；WPT 扩跑 868 个测试：825 通过、1 个 TIMEOUT（`dom/nodes/moveBefore/moveBefore-range-iframe-crash.html`）、36 个 unexpected subtest（22 个 `/storage/` Storage Buckets API 未实现 + GamepadEvent 未暴露 + 其余子测试）；GamepadEvent 用 `--features "bundled,harfrust,js_jit,multiprocess,gamepad"` 重编 servoshell 后复测通过（`Subtests passed 1/1. Unexpected 0`）；`dom/nodes` 3 个 `NodeList-static-length-getter-tampered-indexOf` 在 debug 构建下 77s 超时（`--timeout-multiplier 4` 重跑全部通过）；全量 `dom/` 目录 865 测试：`863 ran as expected`、1 个 TIMEOUT（`moveBefore-range-iframe-crash.html`）、1 个 CRASH [expected TIMEOUT]（`xpath-evaluation-detached-nodes.html`）；`html/` 子集（`rendering`/`syntax`/`webappapis`/`interaction`/`editing`）1821 测试：`1816 ran as expected`、4 个 CRASH（`video-aspect-ratio.html`、`video-default-object-width-constrained-by-max-height.html`、`video-default-object-height-constrained-by-max-width.html`、`document-write/contentType.window.html`）、1 个 unexpected subtest（`document-write/iframe_005.html` PASS [expected FAIL]）；`html/semantics` 3208 测试：`3031 ran as expected`、150 CRASH、5 ERROR、18 TIMEOUT、16 unexpected subtest（失败集中在媒体栈：`media-elements`/`the-video-element`/`the-audio-element`）；`html/canvas` 4099 测试：`4078 ran as expected`、12 CRASH、1 ERROR、3 TIMEOUT、1 passed unexpectedly、8 unexpected subtest（`imagebitmap`/`wide-gamut-canvas` 视频用例 + `OffscreenRenderingContextId` 缺 `webgl`）；`html/browsers` 841 测试：`833 ran as expected`、4 CRASH、1 unexpectedly okay、4 unexpected subtest（`read-media` 视频用例 + `window-open-aboutblank` + `indexed-browsing-contexts-02`）；`html/` 小目录 614 测试：`358 ran as expected`、91 skipped、1 CRASH、13 ERROR、29 TIMEOUT、245 unexpected subtest（Reporting API、Service Worker/Cache Storage、SharedArrayBuffer 未实现）；`js-misc` 合集 4995 测试：`4647 ran as expected`、6 CRASH、140 ERROR、3 TIMEOUT、1 unexpectedly okay、201 unexpected subtest（WebCryptoAPI `crypto.subtle is undefined`、fetch content-encoding/orb/metadata/range、IndexedDB sharedworker 超时）；`css/` 代表目录 14 个：`css-color` 396、`css-variables` 252、`css-cascade` 162、`selectors` 842、`css-grid` 2617、`css-backgrounds` 669、`css-writing-modes` 1272、`css-ui` 1089、`css-transforms` 937 全部 `EXIT=0`；`css-text` 2070（2052）、`css-flexbox` 1445（1444）、`css-overflow` 1028（1026，视频 TIMEOUT）、`css-sizing` 883（830，contain-intrinsic-size/Web Animations）、`css-fonts` 576（572）；`css/` 其余 72 个目录（batch4）20910 测试：16765 as expected（80%），40 个目录 `EXIT=0`，低通过率集中在 `css-view-transitions`（30/558）、`css-typed-om`（13/412）、`css-highlight-api`（15/141）、`css-anchor-position`（82/555）、`css-contain`（266/605）、`css-layout-api`（19/154）、`motion`（17/158）、`css-multicol`（317/727）；`css/` 全量 86 目录合计 35148 测试、30925 as expected（88%）；batch5/batch6：`referrer-policy` 1483（1483，`EXIT=0`）、`svg` 1594（1593）、`content-security-policy` 958（923）、`mathml` 630（628）、`webvtt/parsing+api` 75（73）、`navigation-api` 534（10）、`service-workers` 336（67）、`shadow-dom` 390（389；fork 0004+0005 后 390/390），`mixed-content` 388（366）、`scroll-animations` 288（25）、`speculation-rules` 551（30）、`wasm` 626（全过，`EXIT=0`）、`webaudio` 358（350）、`wai-aria` 35（3）、`trusted-types` 250（248）、`web-animations` 208（97）、`webrtc` 271（16）、`upgrade-insecure-requests` 194（188）、`custom-elements` 227（225）、`html-ruby-extensions` 84（4）、`resource-timing` 176（174）、`core-aam` 1（0）、`accname` 22（14）、`webxr` 182（68）、`permissions-policy` 125（26）、`client-hints` 132（47）、`websockets` 800（全过，`EXIT=0`）、`xhr` 442（全过，`EXIT=0`）、`webidl` 63（全过，`EXIT=0`）、`infrastructure` 192（167）、`editing` 891（全过，`EXIT=0`）、`domparsing` 100（全过，`EXIT=0`）、`domxpath` 37（全过，`EXIT=0`）、`webstorage` 54（53）、`webmessaging` 167（166）、`eventsource` 109（全过，`EXIT=0`）、`cookies` 89（72）、`encoding-detection` 75（全过，`EXIT=0`）、`mimesniff` 7（6）、`x-frame-options` 6（全过，`EXIT=0`）、`secure-contexts` 13（全过，`EXIT=0`）、`subresource-integrity` 39（38）、`preload` 90（87）、`performance-timeline` 76（全过，`EXIT=0`）、`user-timing` 61（全过，`EXIT=0`）、`element-timing` 53（0）、`event-timing` 77（64）、`navigation-timing` 62（61）、`paint-timing` 59（57）、`largest-contentful-paint` 75（71）、`layout-instability` 83（6）、`longtask-timing` 22（0）、`scheduler` 118（0）、`requestidlecallback` 21（0）、`page-visibility` 11（全过，`EXIT=0`）、`page-lifecycle` 6（1）、`compat` 41（全过，`EXIT=0`）、`quirks` 55（全过，`EXIT=0`）、`imagebitmap-renderingcontext` 14（全过，`EXIT=0`）、`fullscreen` 102（全过，`EXIT=0`）、`picture-in-picture` 18（2）、`clipboard-apis` 62（全过，`EXIT=0`）、`notifications` 31（全过，`EXIT=0`）、`web-locks` 91（5）、`animation-worklet` 39（0）、`font-access` 12（4）、`screen-orientation` 15（13）、`screen-wake-lock` 19（全过，`EXIT=0`）、`credential-management` 16（全过，`EXIT=0`）、`webdriver` 699（251）、`webgl` 29（2）、`webcodecs` 364（5）、`webauthn` 56（47）、`battery-status` 17（1）、`beacon` 17（16）、`compression` 78（42）、`contenteditable` 6（全过，`EXIT=0`）、`document-policy` 10（0）、`encrypted-media` 100（0）、`fedcm` 82（79）、`file-system-access` 10（0）、`forced-colors-mode` 64（15）、`geolocation` 24（全过，`EXIT=0`）、`html-aam` 36（13）、`html-media-capture` 2（0）、`https-upgrades` 6（1）、`import-maps` 59（全过，`EXIT=0`）、`inert` 29（全过，`EXIT=0`）、`input-events` 35（13）、`keyboard-lock` 7（0）、`loading` 53（18）、`media-capabilities` 12（0）、`media-source` 99（1）、`mediacapture-streams` 60（44）、`netinfo` 3（0）、`network-error-logging` 12（0）、`orientation-event` 29（18）、`payment-request` 33（13）、`permissions-request` 2（全过，`EXIT=0`）、`permissions-revoke` 2（全过，`EXIT=0`）、`pointerlock` 20（7）、`presentation-api` 13（0）、`push-api` 18（2）、`screen-capture` 15（10）、`speech-api` 18（5）、`uievents` 75（全过，`EXIT=0`）、`web-share` 15（8）、`webhid` 6（1）、`webmidi` 1（0）、`webnn` 610（93）、`webrtc-extensions` 14（0）、`webrtc-stats` 11（2）、`webtransport` 151（0）、`webusb` 49（2）、`mediasession` 9（8）、`permissions` 19（全过，`EXIT=0`）、`savedata` 2（0）、`serial` 9（0）、`server-timing` 10（1）、`trust-tokens` 3（0）、`ua-client-hints` 4（0）、`urlpattern` 30（全过，`EXIT=0`）、`vibration` 4（1）、`viewport` 1（0）、`virtual-keyboard` 3（0）、`visual-viewport` 21（全过，`EXIT=0`）、`window-management` 5（4）、`xml` 33（18）；WPT 累计 71598 测试、60071 as expected（83.9%）；batch6 全部 23 个目录、batch7 全部 43 个目录、batch8 全部 61 个目录、batch9 全部 94 个目录跑完（batch9 新增 80 个目录 1787 测试 / 781 as expected，另 14 个 js-misc/dom 合集目录单独复跑 3836 / 3794；batch9 合计 5623 / 4575，81.4%）。
- `browse-graph`：`rebuild` 在 10k 节点 debug 构建约 97s（仅记录未优化）；`near_duplicates` 为全表扫描（10k 内可接受）。

## 5. 复现命令（摘要）

```text
# Windows 单元测试
servo-core:   C:\tmp\servo-test.bat test --offline --workspace -j 2
human-shell:  build.bat test --workspace
browse-graph: build.bat test --workspace

# WSL2 单元测试
cd /root/g3/servo-core && cargo test --offline --workspace -j 2
cd /root/g3/human-shell && cargo test --offline --workspace -j 2
cd /root/g3/browse-graph && cargo test --offline --workspace -j 2

# WSL2 Xvfb：S9 直接 RenderingContext 接线
Xvfb :97 -screen 0 1024x768x24 &
export DISPLAY=:97; unset WAYLAND_DISPLAY
/root/g0c/target-linux/debug/shell-servo-smoke

# WSL2 Xvfb：D4 Handoff Dock + handoff.release 控制面闭环 + Dock 自绘
WINIT_SMOKE_MCP=/root/g3/servo-core/target/debug/browserd-mcp \
WINIT_SMOKE_BRIDGE=/root/g0c/target-linux/debug/servo-bridge \
WINIT_SMOKE_SPOOL=/tmp/winit-smoke-spool \
/root/g3/human-shell/tools/winit-smoke/target/debug/winit-smoke

# WSL2 Xvfb：键位/命令面板/Handoff Dock 回归脚本（纯键位与 MCP 两种模式）
cd /root/g3/human-shell/tools/winit-smoke && ./regression.sh
WINIT_SMOKE_MCP=/root/g3/servo-core/target/debug/browserd-mcp \
WINIT_SMOKE_BRIDGE=/root/g0c/target-linux/debug/servo-bridge \
WINIT_SMOKE_SPOOL=/tmp/winit-smoke-spool ./regression.sh

# Windows：D4 Handoff Dock + Dock 自绘
WINIT_SMOKE_MCP="D:/capy-build/g0-g1-target/debug/browserd-mcp.exe" \
WINIT_SMOKE_BRIDGE="D:/capy-build/servo-target/debug/servo-bridge.exe" \
WINIT_SMOKE_SPOOL="C:/tmp/winit-smoke-win-spool" \
"D:/capy-build/winit-smoke-target/debug/winit-smoke.exe"

# Windows / WSL2：B15 RealContentPool 强杀轮换
python gate3/servo-bridge/real_worker_e2e.py   # 环境变量见 servo-core/gate3/探针清单.md

# WSL2：B18 真实站点登录/登出/负向/第二站点/验证码接管
cd /root/g3/servo-core/gate3/servo-bridge
python3 login_flow.py            # practicetestautomation.com 正向登录
python3 login_flow_negative.py   # 错误密码负向用例
python3 logout_flow.py           # 登录后 Log out
python3 login_flow_site2.py      # demo.guru99.com 真实 form POST + Spool 脱敏校验
python3 captcha_handoff.py       # 本地 mock 挑战页 → Handoff-Suspended → 人类接管
python3 key_screenshot_e2e.py    # 真实键盘事件（type + Enter 表单提交、Ctrl+a）与 session.screenshot PNG 回读
python3 interaction_e2e.py       # 真实鼠标点击/悬停/滚轮 + back/forward/reload 历史导航
python3 form_controls_e2e.py     # 真实逐字符键盘输入 + 真实 Scroll 事件 + <select> EmbedderControl

# WSL2：B16 WPT 扩跑（--timeout-multiplier 4）
export PATH=/root/.local/bin:$PATH
cd /root/g0c/servo && ./mach test-wpt --bin /root/g0c/target-linux/debug/servoshell \
  --no-manifest-update --processes 2 --timeout-multiplier 4 \
  dom/events dom/nodes url console hr-time gamepad touch-events storage

# WSL2：GamepadEvent 复测（需 gamepad feature 重编 servoshell）
cd /root/g0c/servo && RUSTUP_TOOLCHAIN=1.99.1-x86_64-unknown-linux-gnu \
  CARGO_TARGET_DIR=/root/g0c/target-linux cargo build --offline --bin servoshell \
  --no-default-features --features "bundled,harfrust,js_jit,multiprocess,gamepad"
./mach test-wpt --bin /root/g0c/target-linux/debug/servoshell --no-manifest-update \
  --processes 1 dom/events/Event-timestamp-high-resolution.https.html

# WSL2：性能基线
python3 /root/g3/servo-core/gate3/servo-bridge/perf_baseline.py

# WSL2 Xvfb：S8 ibus + libpinyin
apt-get install -y ibus ibus-libpinyin
Xvfb :98 -screen 0 1024x768x24 &
export DISPLAY=:98; unset WAYLAND_DISPLAY
export XMODIFIERS=@im=ibus GTK_IM_MODULE=ibus QT_IM_MODULE=ibus IBUS_USE_PORTAL=0
ibus-daemon -drx; ibus engine libpinyin
WINIT_SMOKE_IME=1 /root/g3/human-shell/tools/winit-smoke/target/debug/winit-smoke &
xdotool windowfocus --sync <wid>; xdotool type --delay 200 "nihao"; xdotool key space; xdotool key Return

# Windows：S9 4 窗格 GPU 合成 pass（surfman WGL 真实 GPU 驱动）
C:\tmp\shell-servo-smoke-win-nodebug.bat   # 构建（CARGO_PROFILE_DEV_DEBUG=0, CARGO_INCREMENTAL=0）
D:\capy-build\servo-target\debug\shell-servo-smoke.exe
```

## 6. 结论

- Gate 0、Gate 1、Gate 2 第 2 项、Gate 3 三个仓库侧的本机可验证判据全部通过，证据见各仓探针清单。
- Gate 2 第 1 项（`human-shell`）为本机可验证部分通过：S1–S7、S9（含 WSL2 与 Windows 原生 WGL 上的真实 GL Fence 与 4 窗格 GPU 合成 pass），S8 Linux `fcitx5` + `ibus` 均通过；**macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**。
- 所有未验证项已在 §4 明确列出，未计入通过。

## 2026-12-30/31 复跑记录（第三个 15 小时）

- WPT：batch8（61 目录）+ batch9（94 目录，含 80 个新目录与 14 个合集目录单独复跑）+ batch10（21 个剩余顶层目录，15 个有测试 + 6 个无 WPT 测试）完成，累计 **71598 测试 / 60071 as expected（83.9%）**；逐目录与归因见 `servo-core/gate3/wpt-results.md`。
- 崩溃：`shadow-dom/build-deep-detached-shadow-then-append-text.html` 经 fork 0004+0005 修复后单用例 `EXIT=0`、`shadow-dom/` 390/390；其余 30 条非媒体 CRASH 为挂起 / 并行偶发 / 归类差异（`servo-core/gate3/wpt-crash-triage.md`）。
- 三仓测试：`servo-core` 41（Linux）/ 40（Windows）、`human-shell` 39、`browse-graph` 24，全部通过；`cargo fmt --check` 0 差异、`cargo clippy --all-targets -- -D warnings` 0 警告（WSL2 与 Windows 原生）。
- 端到端：WSL2 6 个 e2e 脚本 + 5 个真实站点流程 + `perf_baseline.py` + `site_baseline.py` + `winit-smoke/regression.sh`（键位 + MCP）+ `shell-servo-smoke` 全部 `EXIT=0`；Windows 原生 4 个 e2e + `winit-smoke.exe` + `shell-servo-smoke.exe` 全部 `EXIT=0`。基线：`navigate` p50 475.4ms / p95 1615.2ms、`semantic.get_tree` p50 6042.4ms / p95 8855.1ms；站点 6/8 真实内容（wikipedia/HN 本机 DNS 污染）。
- CI（2026-12-31 补链）：三仓 `windows-tests`（Windows `cargo test --workspace --locked`）与 `audit`（`cargo audit`）首次运行 success；`servo-core` `b14-macos-servo-bridge`（run 52893703794，11m29s）与新增 `wpt-smoke.yml`（run 52893756222，17m13s）均 **success**——`wpt-smoke` 在 ubuntu-24.04 构建带 `0004`/`0005` 的 `servoshell` 后 `Ran 434 tests … 434 ran as expected`（`shadow-dom/` + `dom/collections/` + `dom/abort/` + `dom/traversal/`）。
- 真实数据（2026-12-31）：真实 Servo 抓 11 站 → 脱敏 Spool（15 事件）→ `bg-cli ingest events=15 visits=15`、`verify OK`、`rebuild 512ms`、`export 19 files`、真实语料 `search` p50 1.6ms / p95 1.7ms（`servo-core/gate3/探针清单.md` §5）。
- Agent 接入（2026-12-31）：`docs/AGENT_INTEGRATION.md` + `gate3/servo-bridge/agent_quickstart.py` 实跑 `AGENT_QUICKSTART_OK`（`servo-core/docs/AGENT_INTEGRATION.md` §4）。
- 日常入口 M1（2026-12-31）：`human-shell/tools/shell-launch` WSL2 Xvfb 实跑 `https://example.com/` → `frames=15620 fences_ok=15620 gl_fences_ok=15620 non_blank=479931 complete=true title="Example Domain" load_status="Complete" exit=0`（`EXAMPLE_EXIT=0`）；红色 data 页 → `red=477555 non_blank=478415 complete=true exit=0`（`DATA_EXIT=0`）；`cargo fmt -- --check` 0 差异（`human-shell/docs/DAILY_DRIVER.md` §4）。
- `navigate` 等待策略修复（2026-12-31）：`gate3/servo-bridge/navigate_wait_e2e.py` `NAVWAIT_OK`（慢页 `dt=3.1s`、`complete=True`、标题/正文正确、下一页 `Page C` 不回填）；真实站点 `REALNAV_OK`（MDN 1.9s / practicetestautomation 1.7s / example 1.4s / iana 4.1s 均 `Complete`；servo.org 25s 超时 `HeadParsed complete=false nodes=0` 可重试，下一站 practicetestautomation 标题/正文正确 479 节点）；`AGENT_QUICKSTART_OK`；`cargo fmt --check` 0 差异、`cargo clippy -D warnings` 0 警告、`cargo test --workspace --locked` 41 passed（`servo-core/gate3/探针清单.md` §5 修复后复核）。
- 长时稳定性基线（2026-12-31）：`gate3/servo-bridge/soak.py` 新桥 121.0s / 74 轮 0 错误（`browserd-mcp` RSS max 7544KB、`servo-bridge` RSS 303436→328144KB），旧桥 120.2s / 69 轮 0 错误（`bridge` 308760→329620KB）；RSS 归因对照：仅 semantic（`SOAK_NAVIGATE=0`，120.7s / 79 轮）`bridge` RSS 恒 301204KB（0 增长），每轮 navigate（300.6s / 177 轮）302248→356568KB（≈305KB/轮，线性），跳过 JS 回读仍 ≈306KB/轮 → 定位 Servo `WebView::load()` 重载路径（上游）。
- 日常入口 M2–M4（2026-12-31）：`tools/shell-launch/regression.sh`（WSL2 Xvfb + xdotool）`LAUNCH_REGRESSION_EXIT=0` —— `address open`、`find query="find-target" matches=1`、`palette open`、`palette exec cmd:split-h`、`key Ctrl+Shift+V -> SplitVertical ok=true`、`key Alt+H -> FocusLeft ok=true`、`key Ctrl+Shift+W -> ClosePane ok=true`、`navigate url=http://127.0.0.1:8796/index.html`、`workspace roundtrip (panes=3 focused=3)`、`workspace restored`；MCP 模式追加 `dock window created`、`dock release action=`、`dock window closed`、`handoff.release released=true was_suspended=true`、`restored=true`。
- 日常入口多窗格 + 查找滚动 + M5（2026-12-31 追加）：每窗格独立 Servo `WebView` + `HeadlessTileContext` 按 layout CPU 拼接合成回读；`regression.sh` 升级后普通/MCP 两模式均 `LAUNCH_REGRESSION_EXIT=0`（`find query="needle-item" count=3 index=0 scrollY=0` → Enter → `count=3 index=1 scrollY=949`、`view created pane=2/3`、红/蓝两页分屏 `composite views=2 panes=2 composited=2 pixels=480000 non_blank=480000 red=237428 blue=237286`、`workspace roundtrip (panes=2 focused=1)`、`workspace restored` + `view created pane=2` + `composite views=2`）；Windows 原生 `shell-launch.exe`（`D:/capy-build/servo-target/debug/shell-launch.exe`）：`example.com` → `frames=4760 fences_ok=4761 gl_fences_ok=4761 panes=1 views=1 pixels=480000 non_blank=479564 complete=true title="Example Domain" exit=0`，红色 data 页 → `red=476118 exit=0`，红/蓝两窗格工作区恢复 → `views=2 composited=2 red=238400 blue=240000 panes=2 complete=true exit=0`（`human-shell/docs/DAILY_DRIVER.md` §4.2/§4.3）。
- 日常入口上屏 + 输入 + 文字 UI + Dock 自绘（2026-12-31 续做）：`WindowPresenter`（surfman widget surface + 画布纹理 `glBlitFramebuffer` + `present_bound_surface` swap + 默认帧缓冲回读统计）；winit 鼠标/滚轮/键盘 → Servo `InputEvent` 路由（WSL2 回归：`page title="Scroll:76"`、`mouse button=Primary action=Down pane=1 x=80 y=55`、`page title="Typed:abc"`）；`ab_glyph` 顶栏/HUD/面板文字；查找 DOM `<mark>` 高亮 + `rect=(82,290,96,19)`；Dock 窗口自绘（`dock present size=360x120 canvas=360x120 highlight_pixels=2651 total_pixels=43200 bright=148`）；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`；Windows 原生 `present frames=1 size=800x600 canvas=800x600 bright=466188`、红/蓝两窗格 `present frames=4 … red=232800 blue=232800 bright=1067`、`present=276 exit=0`，窗口实拍 `screenshots/03-shell-launch-windows-multipane.png`（`human-shell/docs/DAILY_DRIVER.md` §4.4）。
- 日常入口动态画布 + 缩放重排 + 历史/状态栏（2026-12-31 自主推进）：`WindowEvent::Resized` 重建 presenter 纹理/FBO 与各窗格离屏 `SurfaceType::Generic` surface（修复 `resize_bound_surface` 对 Generic 报 `NoWidgetAttached`/Windows 不重绘）、`webview.resize` 触发 Servo 重绘；WSL2 回归普通/MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`（`presenter resized physical=1000x700 canvas=1000x700`、`view resized pane=1 size=1000x700`、缩放后重绘 `present … total=700000`、`composite views=2 panes=2 composited=2 pixels=700000 red=337970 blue=339886`、`history back can=true`、`history forward can=true`、`reload pane=1`、`page url=…/red.html`）；Windows 原生 `MoveWindow` 实时缩放 `1478x994` 两窗格重绘 `non_blank=1469132 red=734566 blue=734566 exit=0`、`example.com` `frames=3011 … title="Example Domain" exit=0`（`human-shell/docs/DAILY_DRIVER.md` §4.5）。
- 日常入口事件驱动空闲循环 + Ctrl+Q（2026-12-31 自主推进续）：`WinitWaker` + `ControlFlow::Wait` + `ui_dirty` 按需合成 + 空闲 4ms 休眠；WSL2 交互空闲主线程 CPU 3s 窗口 2.60s→0.18s，Windows 交互 8s 累计 CPU 9.39s→1.17s（`frames=22 fences_ok=21 … complete=true title="Example Domain" exit=0`，窗口关闭触发 `CloseRequested`）；`Ctrl+Q` 退出（`key Ctrl+Q -> quit`、`frames=1748 … exit=0`）；`regression.sh` 交互阶段断言 `present frames=1 size=800x600 canvas=800x600`、`key Ctrl+Q -> quit`、`frames=[1-9]… exit=0`，普通/MCP `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.6）。
- 日常入口 IME/右键菜单/剪贴板/拖选/链接 + Windows 自动化（2026-12-31「都做」）：IME `ime control pane=1 type=Text position=(20,40,246,34)` → `ime cursor area x=20 y=40 w=246 h=34`、`ime_composition` 单测；Servo ContextMenu 自绘 `context menu open pane=1 items=7 labels=["Cut", "Copy", "Paste", "Select All", "Back", "Forward", "Reload"]` + `context menu dismiss pane=1`；`arboard` 剪贴板 `clipboard set/get text_len=15` → `page title="Typed:abclect-me-text mo"`、链接点击 `page title="Red Pane"`；Windows `win-input-test.ps1` 实跑 `clipboard set/get text_len=18`、`Typed:lect-me-text more`、`ime commit ui mode=address text="http://127.0.0.1:8789/red.html"` → `address submit` → `Red Page` → `history back can=true` → `exit=0`；`cargo test --offline --bin shell-launch` 2 passed；WSL2 普通/MCP `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.7）。
- 日常入口多窗格 GPU 合成（2026-12-31「都做」续）：`SharedGl`（单一 widget surface GL 上下文）+ `GpuPaneContext`（每窗格 RGBA8 FBO 纹理）+ `GpuPresenter`（`glBlitFramebuffer` 合成 + 透明 UI 叠加层 GLSL 着色器混合）；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`（`composite views=2 panes=2 composited=2 pixels=700000 red=337970 blue=339886`、`present frames=1237 size=1000x700 canvas=1000x700 red=337970 blue=339886 bright=2151`）；Windows `example.com` `frames=4210 … exit=0`、红/蓝两窗格 `red=229200 blue=229200 exit=0`、`MoveWindow` 1478×994 `red=714613 blue=714613 exit=0`、`win-input-test.ps1` `exit=0`、交互空闲 8s CPU 0.5s；`cargo test --offline --bin shell-launch` 2 passed（`human-shell/docs/DAILY_DRIVER.md` §4.8）。
- 发布收口（`v1.3.1` / `v3.7.1`）：`human-shell` `release.yml run 52947979038 success，自动创建 Release 并上传 `human-shell-x86_64-pc-windows-msvc.zip`（489887 B）；随后经 API 上传 `shell-launch.exe`（188207616 B，Windows x86_64 单文件，仅依赖系统 DLL + VC++ 运行库 `MSVCP140`/`VCRUNTIME140`）并验证资产下载（HTTP 206，`MZ` 头）；Release notes 替换为策划文案（`C:/tmp/rel-hs-131.md`）；根仓 `v3.7.1`（`8ca53c7`）tag 与 Release 已创建（`C:/tmp/rel-root-371.md`）；⑥ 上游 RSS 观察项保持记录。

## 2026-12-31 第五轮增量（自主推进）

- 日常入口 embedder controls（`<select>`/`<input type=color>`/`<input type=file>`/`alert`·`confirm`·`prompt`/`img alt` tooltip）自绘叠加层 + IME `[preedit]` 浮层 + overlay 激活时 `set_ime_allowed(false)`/`Ime::Commit` 兜底（Windows 系统输入法不再吞 Enter/组合字母）：WSL2 手动 E2E `/tmp/manual-controls-test.log` 全通过；Windows `win-input-test.ps1` `Select:beta`/`Probe:#00ff00`/`File:win-upload.txt`/`AlertDone`/`Confirm:false`/`Confirm:true`/`Prompt:dz`/`tooltip show/hide`。
- Servo fork `0006`：`<select>` 只在 `blur` 时隐藏（`!= "blur"` → `== "blur"`，上游 main 同写法）；`servo-core/fork/0006-gate3-select-hide-control-on-blur.patch` 进库，`wpt-smoke.yml`/`b14-macos-servo-bridge.yml`/`fork/build-servoshell-linux.sh` 补丁链与 `fork/README.md` 同步。
- 历史/书签/标签页：`--history`/`--bookmarks`、`Ctrl+H`/`Ctrl+B`/`Ctrl+D`/`Ctrl+T`/`Ctrl+Tab`/`Ctrl+Shift+Tab`/`Ctrl+W`、`pending_nav` 守卫、命令面板 17 命令、退出保存；WSL2 `/tmp/manual-history-tabs-test.log`（history 8 / bookmarks 2）与 Windows `win-input-test.ps1`（`bookmarks open entries=2`、`history open entries=5`、`tab new/switch/close` 至 `Blue Page`）通过。
- `shell-launch` × `browse-graph`：`SpoolWriter`（规范 JSON CRC32、sha256 `semantic_hash`、epoch/seq 跨运行）→ `bg-cli ingest` → `Ctrl+G` 搜索/打开（`REOPEN_FROM_GRAPH`）；WSL2 手动 E2E `/tmp/manual-graph-test.log`（`crc_fail=0`、`ledger_seq=5`、`nodes=3 edges=2`）与回归（`nodes=17 edges=16 ledger_seq=33`）通过。
- 发布工程：`human-shell/release.yml` 新增 `build-linux-shell-launch` job（servo v0.9.0 + `servo-core` 补丁链 → `human-shell-x86_64-unknown-linux-gnu.tar.gz`）+ `SHA256SUMS.txt`；`tools/shell-launch/README.md`、`build-windows.ps1` 入库；`docs/DAILY_DRIVER.md` §4.9。
- 证据：`human-shell/docs/DAILY_DRIVER.md` §4.9、[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md) §7、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §6。

发布：`human-shell` tag `v1.3.2`（重打到 `254f7d2`）`release.yml` run `52984885609` **success**（`build-linux-shell-launch` 15m11s：Linux `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50781483 B、Windows `human-shell-x86_64-pc-windows-msvc.zip` 489887 B、`SHA256SUMS.txt`）；经 API 上传 `shell-launch.exe`（188578304 B，SHA256 `C12C5B72…ACAB4`，asset id 978712937）并验证下载（exe HTTP 206 `MZ`、tar.gz SHA256 与 `SHA256SUMS.txt` 一致）；根仓 `v3.7.2`（`f6e16d7`）tag 与 Release 已建。首次 tag 触发 run `52982734327` 在 `cargo build` 失败——servo 克隆在 human-shell 工作区内被 cargo 当作本仓 workspace 成员、继承 `workspace.package` 缺 `rust-version`；改为克隆到 `$RUNNER_TEMP/servo-build`（`254f7d2`）后复跑成功。

## 2026-12-31 第六轮增量（用户「都做」：④ 长时稳定性 + ⑤ 收尾项）

- ④ RSS 增长定位：`rss_probe.py` 默认 80 次导航 +≈300 KB/次（`smaps`：`[anon:js-gc-heap]` +13004 KB、匿名堆 +9628 KB），`SERVO_BRIDGE_HISTORY_MAX=2` 仍 +≈305 KB/次；插桩显示 GC 后存活堆 1.2–4.3 MiB、1500 次导航仅 6 次 GC（GC 堆 ~37 MiB 才回收，每次 RSS 回落 ~44 MiB）→ 非泄漏，GC 触发过懒。
- ④ 修复：fork `0007-gate3-script-gc-after-pipeline-exit.patch`（`handle_exit_pipeline_msg` 收尾 `JSGC_BYTES > 8 MiB` → `JS_GC(cx, GCReason::API)`），WSL/Windows fork + `servo-core` 三处 CI 补丁链 + `human-shell/release.yml` + `fork/README.md`（12 个补丁）；`servo-bridge` 新增 `SERVO_BRIDGE_HISTORY_MAX`。
- ④ 复测：`rss_probe.py PROBE_N=1500` 平台期 322→325.0 MB（HWM 325.3 MB，30.5 s）；`soak.py` 120 s 80 轮 0 错误、`servo-bridge` 301736→315120 KB（max 318904 KB，GC 回落 318652→312224 KB；修复前 69 轮 308760→329620 KB）。
- ⑤ `servo-core` #2：`triage2` 7 用例 6 as expected、1 `CRASH [expected TIMEOUT]`（`dom/xpath-evaluation-detached-nodes.html`）；`contentType.window.js`、`select-appearance-button-after-option.html`、`interestfor-plain-inline-element.tentative.html`、`NodeList-…indexOf-{1,2,3}.html` 均按预期通过；`window-open-nourl.html` 单独复跑 3/3 `EXIT=0`。
- ⑤ WPT batch11：16 个剩余顶层目录 57 测试 / 7 as expected / 2 ERROR / 48 unexpected subtest / 无 CRASH·TIMEOUT；累计 71655 测试、60078 as expected（83.8%）；日志镜像 `D:/capy-build/wpt-logs/`。
- 证据：`servo-core/gate3/探针清单.md`、`servo-core/gate3/wpt-results.md`、`servo-core/gate3/wpt-crash-triage.md`、`servo-core/fork/README.md`、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §7。

发布：`human-shell` tag `v1.3.3`（`d2ffbaa`）`release.yml` run `53027711815` **success**（`build-linux-shell-launch` 16m52s → `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50760786 B / SHA256 `4ad0f95a…7d25`；`build` → `human-shell-x86_64-pc-windows-msvc.zip` 489886 B；`release` job 生成并上传 `SHA256SUMS.txt` 215 B）；经 API 上传 `shell-launch.exe`（188569600 B，SHA256 `16ab906a…9546`，asset id `979976545`，Release id `505785186`，notes `C:/tmp/rel-hs-133.md`）；根仓 `v3.7.3`（`9034fcf`）tag 与 Release 已创建（Release id `505771913`，notes `C:/tmp/rel-root-373.md`）。

## 2027-01-01 第七轮增量（用户「自主完成全部」：1→2→3→4，完成）

| 项 | 状态 | 证据 |
| --- | --- | --- |
| 1 · `shell-launch` 地址栏补全 / 缩放 / 另存页面 | 完成 | 单测 6 passed（新增 `address_suggestions_priority_and_dedupe`）、`cargo fmt -- --check` 0 差异；WSL2 普通 + MCP `LAUNCH_REGRESSION_EXIT=0`（`PASS: zoom factor=1.10/0.91/1.00`、`PASS(re): page saved path=.* bytes=[1-9][0-9]*`、`PASS(re): address select url=…/red.html source=history index=0`） |
| 2 · 稳定性第二阶段（fork `0008` + Windows 无输入注入观测） | 完成 | 0008 进补丁链；WSL A/B 峰值 385.6 → 364.8 MB（0008 锯齿 331–365 MB）；Windows 300 s 297 采样锯齿 222.4–291.7 MB 无单调增长；`PROBE_N=1500` 无回退（328.4 MB / HWM 328.8 MB / 31.6 s） |
| 3 · `win-input-test.ps1` 确定性加固 | 完成（干净 `ASSERT_OK` 待无干扰时补跑） | `FocusWindow`/`EnsureFocus` + `ABORT` 退出 2、固定几何、en-US 布局 + IME 解除、20 项日志断言、`EnumWindows` 找真实窗口；全流程一次 `frames=729 … exit=0`；前台被抢时安全 `ABORT` 未误发 Ctrl+Q |
| 4 · #1 可执行清单 + 2 个 WPT bug | 完成 | `servo-core/gate3/wpt-actionable.md`；fork `0009` → `window-management/` 5/5 as expected；fork `0010` → `beacon/` 17/17 as expected |
| 发版 | 完成 | `human-shell` `v1.3.4` Release `506098259`（4 资产，`shell-launch.exe` 188613632 B / SHA256 `469b84bb…d6a9`）；根仓 `v3.7.4` |

- **item 1 · `shell-launch` 地址栏自动补全 + 页面缩放 + 另存页面**：`Ctrl+L` 输入时从书签（倒序优先）+ 历史（倒序）匹配 URL/标题、按 URL 去重、跳过 `about:blank`、最多 8 条，`↑`/`↓` 循环选择（日志 `address select url=… source=history|bookmark index=…`），未选中时 Enter 仍按原样提交；`Ctrl+=` / `Ctrl+-` / `Ctrl+0` 调原生 `WebView::set_page_zoom`（×1.1 / ÷1.1 / 复位，clamp 0.5–2.5，仅焦点窗格，日志 `zoom factor=1.10 pane=1`）；`Ctrl+S` 把 `documentElement.outerHTML` 写到工作区目录 `page-<ms>.html`（日志 `page saved path=… bytes=…`）；命令面板 17 → 21 命令。单测 6 passed（新增 `address_suggestions_priority_and_dedupe`），`cargo fmt -- --check` 0 差异；`regression.sh` 主运行 `--seconds 62 → 78` 并新增 5 条断言，WSL2 普通 + MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`。
- **item 2 · 稳定性第二阶段（fork `0008` + Windows 无输入注入长时观测）**：`0008-gate3-script-gc-live-heap-threshold.patch` 在 `ScriptThread::handle_messages` 每批消息后按 `JSGC_BYTES > 上次 GC 后存活 + 8 MiB` 触发 `JS_GC(cx, GCReason::API)`（thread-local `LAST_GC_LIVE_BYTES`），覆盖不导航的长时单页。WSL A/B（0007 vs 0008+0009+0010，`--headless` 60 s，DOM+字符串分配页）：峰值 385.6 MB → 364.8 MB，0008 稳定在 331–365 MB 锯齿（0007 55 s 时仍在爬升）；纯 JS 垃圾页两者同平台期（~468 MB）。Windows 新 `shell-launch.exe` `--frames 5 --seconds 300` 无输入注入观测：297 采样锯齿 222.4–291.7 MB（峰值 291.7 MB，无单调增长），页面 4782 tick（约 2 GB 垃圾），`frames=221860 fences_ok=221861 present=22191 exit=0`。`servo-bridge` 含 0008 重跑 `PROBE_N=1500` 导航探针 RSS 248→328.4 MB（HWM 328.8 MB，31.6 s）与 0007 基线（322→325.0 MB，HWM 325.3 MB，30.5 s）同平台期。
- **item 3 · `win-input-test.ps1` 确定性加固**：`FocusWindow`/`EnsureFocus`（置顶 + `AttachThreadInput` + `SetForegroundWindow`，每步校验前台窗口，5 次重试仍失败 `ABORT` 退出 2，绝不把输入发给别的窗口）、固定几何 800×600@40,40、地址栏键入前切 en-US 布局并 `ImmAssociateContext($h,0)`、结尾 20 项日志断言（`ASSERT_OK checks=20` 退出 0 / `ASSERT_FAIL` 退出 1）。实跑发现 `Process.MainWindowHandle` 取到 winit 隐藏事件目标窗口（class `Winit Thread Event Target`，15×15）导致输入落空，改用 `EnumWindows`（PID + 可见 + 尺寸 ≥200×150 + class 不含 `Event Target`）找真实窗口；一次全流程跑完（19 STEP，`frames=729 … exit=0`，断言页面标题误写为 `Red Pane`/`Blue Pane` 已修正为 `Red Page`/`Blue Page`），另一次中途应用被关闭时 `EnsureFocus` 在 `ctrl+q` 步骤安全 `ABORT`（没有把 Ctrl+Q 发给前台其他窗口）；因桌面活动干扰尚未取得干净的 `ASSERT_OK checks=20`。
- **item 4 · `servo-core` #1 可执行清单 + 2 个 fork 可落地的 WPT bug**：新增 `servo-core/gate3/wpt-actionable.md`（判据 / 已落地 0004–0010 / A 类 P1–P3 / B 类上游大改 / C 类媒体栈不可做 / 执行流程）。fork `0009`（Additional Windowing Controls：`Window.webidl` + `Bindings.conf` realm 列表 + `window.rs` `reject_windowing_control`）让 `window-management/additional-windowing-controls.tentative.https.html` 5/5 子测试通过、`window-management/` 5/5 as expected（原 4/5）；fork `0010`（`CoreResourceManager::fetch` 在 `spawn_task` 前同步登记 `InFlightKeepAliveRecord`）让 `beacon/beacon-basic.https.window.html` 25/25 子测试通过、`beacon/` 17/17 as expected（原 16/17）。fork 补丁 12 → 15 个，CI 补丁链（`wpt-smoke.yml`、`b14-macos-servo-bridge.yml`、`fork/build-servoshell-linux.sh`、`release.yml`）同步，纯净 v0.9.0 重放 `CHAIN_APPLY_OK`。
- **提交 / 发布**：`servo-core` `e28c0ef`（+ 探针文档提交）、`human-shell` `4d411d4`（tag `v1.3.4`）+ `d045dce`（win-input 窗口发现修正），根仓 `v3.7.4`；`browse-graph` 无改动（`196b268`）。Windows `shell-launch.exe` 用含 `0008/0009/0010/0011` + 新功能的 fork 重建（188613632 B，SHA256 `93462d201286d85a140457c579abc3b0217ef125e6e433697ef3d94ac5b37c9d`）并上传 `human-shell` `v1.3.4` Release。

发布：`human-shell` tag `v1.3.4`（`4d411d4`）`release.yml` run `53082417873` **success** —— `build-linux-shell-launch` → `human-shell-x86_64-unknown-linux-gnu.tar.gz`（50797292 B，SHA256 `38779c6d8148ba1d8572dbac5344133968256075472d0cc1d31e4361755f1c46`，含 fork `0008/0009/0010`）；`build` → `human-shell-x86_64-pc-windows-msvc.zip`（489887 B，SHA256 `1ea04abfd77fbfba5a12565da4b7ea2475a955feda203dc4263e08d2bf6f8ae9`）；`release` job 生成并上传 `SHA256SUMS.txt`（215 B，SHA256 `13319872ae2bf0bb92d6028d28e85495d2c50ce7fad7fa7ea535bd29e7577068`）；经 API 上传 `shell-launch.exe`（188613632 B，SHA256 `93462d201286d85a140457c579abc3b0217ef125e6e433697ef3d94ac5b37c9d`，asset id `981751821`），Release id `506098259`，notes `C:/tmp/rel-hs-134.md`；根仓 `v3.7.4`（`b603d79`）tag 与 Release 已创建（Release id `506100112`，notes `C:/tmp/rel-root-374.md`）。
- **第七轮续（2027-01-01，自主推进）**：fork **`0011`（Get Installed Related Apps）** —— `Navigator.webidl` 新增 `RelatedApplication` 字典与 `[SecureContext] Promise<sequence<RelatedApplication>> getInstalledRelatedApps()`，`Bindings.conf` 登记 `Navigator.realm` 方法，`navigator.rs` 在 iframe 内以 `InvalidStateError` 拒绝、顶层解析为空序列；`installedapp/` 2 测试 **2/2 as expected**（原 0/2）。`webmessaging/postMessage_CryptoKey_insecure.sub.html` 单用例复跑 `EXIT=0`（`Expected results: 2 / Unexpected results: 0`，top3 的 `TIMEOUT [expected OK]` 未再复现）。`win-input-test.ps1` 干净实跑 **`ASSERT_OK checks=20`**（`PS_EXIT=0`，`frames=757 … exit=0`）。补丁链 15 → 16 个；Windows `shell-launch.exe` 重编含 `0008–0011`（188613632 B，SHA256 `93462d201286d85a140457c579abc3b0217ef125e6e433697ef3d94ac5b37c9d`，asset id `981751821`）替换 `human-shell` `v1.3.4` Release 资产（旧资产 `981669511` 已删除）。
- **稳定性第三阶段 · 300 s soak（含 `0008` 的 `servo-bridge`）**：301.3 s / 192 轮 / **0 错误** / 18 节点稳定；`browserd-mcp` RSS 7380→8008 KB（max 8008 KB），`servo-bridge` RSS 299144→314876 KB（max 319376 KB，期间 GC 回落）；对照 0007 的 300 s soak（300.8 s / 190 轮 / 0 错误 / bridge 300864→287164 KB，max 319432 KB）同一量级，无回退。
- **`servo-core` wpt-smoke CI（16 补丁链）**：run `53085754691`（`c0065c0`，0004–0010 链）**success**：step 6 clone+patches ✓、step 7 build servoshell ✓（6m17s）、step 8 WPT subset ✓（3m40s）；run `53086759422`（`652e10f`，含 `0011` 的 16 补丁链）**success**：step 6 `clone servo v0.9.0 + fork patches (incl. 0004-0011)` ✓（27s）、step 7 build servoshell ✓（8m54s）、step 8 WPT subset ✓（4m16s）。
- **开销备注**：`0008` 在 `handle_messages` 每批消息读一次 `JSGC_BYTES`（`JS_GetGCParameter`），`PROBE_N=1500` 导航探针从 30.5 s（0007）到 31.6 s（0008–0010），约 +3.6%，可接受。


## 2027-01-01 第八至十一轮增量（`human-shell` `v1.3.5`–`v1.3.8` / 根 `v3.7.5`–`v3.7.8`）

- 门禁结论不变：Gate 0a/0b/0c、Gate 1、Gate 2 第 2 项、Gate 3 三侧通过；Gate 2 第 1 项本机可验证部分通过（S8 Linux `fcitx5` + `ibus` 通过，macOS 已搁置）——**验收口径内无缺口**。
- 第八轮：`trusted-types` P2 结案（`crypto.subtle` 已暴露，`script-enforcement-008/009` 2/2、`WebCryptoAPI/digest/` 2/2、`trusted-types/` 250/249 唯一意外单跑通过）；`shell-launch` 缩放持久化、地址栏 `about:`/`file:`、另存页面绝对 URL、图谱 Spool 原子读取。
- 第九轮：`WebCryptoAPI/` 全目录 **340/340 as expected**（226.4 s，`EXIT=0`）；`shell-launch` 下载 / 标签页持久化 / 历史删除 / 书签改名。
- 第十轮：`Shift+Enter` 查找上一个、`Ctrl+Shift+T` 重开标签页、`upload-release-exe.sh`；**1 小时 soak** `seconds=3600.2 / cycles=2319 / errors=0 / nodes_last=18`（`/tmp/soak-3600.json`）。
- 第十一轮：`shell-launch-ci.yml`（fmt + 8 单测 + Xvfb `regression.sh` + `cargo llvm-cov` 8.6%，门槛 8）run `53123481632`/`53126701103` success；Windows `shell-launch.exe` 改 `--release`（118259712 B，SHA256 `b64a24373b6f7862217ee3694709f6230601b2d934ac086b66ec91f124783555`）；`browserd-mcp` 内存上限修复（`servo-core` `ec1e362`）+ 40 分钟 soak（`seconds=2401.2 / cycles=1501 / errors=0`，`browserd-mcp` RSS 持平 9920 KB 达 690 s / 432 轮）；查找大小写不敏感、下载上限 16 MiB；测试 `servo-core` 42（Linux）/ 41（Windows）、`human-shell` 40、`browse-graph` 24、`shell-launch` 8；WPT 累计 71655 / 60078（83.8%，所有顶层目录已跑完）。
- 发布：`human-shell` `v1.3.8`（Release id `506381629`，notes `C:/tmp/rel-hs-138.md`）；根仓 `v3.7.8`（Release id `506389272`，notes `C:/tmp/rel-root-378.md`）；`servo-core` `2b3cf76`；`browse-graph` 无改动（`196b268`）。
- 仍未做：上游 Servo 能力缺口（B 类：媒体栈、Navigation API、Service Worker、WebRTC 等）与 `shell-launch` 体验长尾（C 类）见 `CoDriving-进度总览.md`。
