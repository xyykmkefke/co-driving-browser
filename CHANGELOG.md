# Changelog

个人人机共驾浏览器集群 · 立项总书 v3.4 与 Gate 0–3 交付记录

## Unreleased

### Features

- **`human-shell/tools/shell-launch` M1–M4（日常入口）**：`shell-launch [url] [--frames N] [--seconds S] [--title TEXT] [--workspace PATH] [--mcp PATH --bridge PATH --spool DIR] [--auto-release-ms N]`。M1 真实 winit 窗口 + `ShellSession` + 进程内 Servo `RenderingContext`（`https://example.com/` → `frames=15620 fences_ok=15620 gl_fences_ok=15620 panes=2 active_surfaces=1 pixels=480000 non_blank=479931 complete=true title="Example Domain" load_status="Complete" exit=0`，红色 data 页 `red=477555 exit=0`）；M2 输入模式（`Ctrl+L` 地址栏、`Ctrl+F` JS 查找计数、`Ctrl+Shift+P` 8 命令面板）+ 4px 模式色条顶栏；M3 平铺键位（`Ctrl+Shift+H/V/W`、`Alt+H/J/K/L`）+ `--workspace` 工作区往返；M4 `--mcp/--bridge/--spool` Handoff Dock 闭环（`-32007` → 浮窗 → `handoff.release released=true was_suspended=true` → `restored=true`）。回归 `tools/shell-launch/regression.sh` `LAUNCH_REGRESSION_EXIT=0`；M5 Windows 原生待验证。
- **发布/覆盖率/长时稳定性首版**：三仓 `.github/workflows/release.yml`（tag `v*`/dispatch：release 二进制打包挂 GitHub Release；`servo-core` 为 `browserd-mcp`/`pool-ctl`/`chaos-suite`/`mock-worker`，`browse-graph` 为 `bg-cli`/`browse-graphd`，`human-shell` 为 `winit-smoke.exe`）与 `.github/workflows/coverage.yml`（`cargo llvm-cov --workspace --locked --lcov --fail-under-lines 70/90/70`，上传 `lcov.info`）；`servo-core/gate3/servo-bridge/soak.py` 长时基线。

### Fixed

- **`servo-bridge` RSS 增长归因**：三组对照（仅 `semantic.get_tree` 120.7s / 79 轮 `bridge` RSS 恒 301204KB；每轮 `navigate` 300.6s / 177 轮 302248→356568KB ≈305KB/轮；每轮 `navigate` 跳过 JS 回读 121.0s / 68 轮 ≈306KB/轮）→ 增长随 `webview.load()` 次数线性增长，与 semantic 快照 / JS 回读 / `updates` 缓存无关，定位 Servo `WebView::load()` 重载路径（上游）；`browserd-mcp` RSS 基本平稳。未做上游修复，作为长时运行观察项。
- **`servo-bridge` `navigate` 慢站提前返回 / 下一页回填上一页**：等待条件改为「本次导航出现进度事件 + `webview.load_status()==Complete` + 新增 ≥2 帧 + URL 变化/匹配」；25s 超时返回 `complete=false, timed_out=true`（可重试状态）；无障碍树更新按 `nav_gen` 过滤、未 `Complete` 返回空节点 + `complete=false`；`browserd-mcp` 透传 `complete`/`timed_out`。回归 `gate3/servo-bridge/navigate_wait_e2e.py` `NAVWAIT_OK`（慢页 3.1s 标题/正文正确、下一页不回填）；真实站点 `MDN → servo.org → practicetestautomation → example.com → iana` `REALNAV_OK`（4 站 Complete，servo.org 超时可重试且下一站正确 479 节点）；`agent_quickstart.py` `AGENT_QUICKSTART_OK`；fmt 0 差异 / clippy 0 警告 / 41 passed。

### CI

- 三仓新增 `coverage.yml`：首次 dispatch 均 success，行覆盖 `servo-core` 72.6%（2667/3674）、`human-shell` 96.1%（2751/2864）、`browse-graph` 72.8%（1982/2721）；加门槛 `--fail-under-lines 70/90/70` 后复跑 success（`servo-core` run 52900935715、`human-shell` run 52900973523、`browse-graph` run 52901009695）。
- 三仓新增 `release.yml`：dispatch 验证 build job —— `servo-core` run 52900597656 success（Linux/Windows/macOS 三平台 `browserd-mcp`/`pool-ctl`/`chaos-suite`/`mock-worker`）、`browse-graph` run 52900618136 success（三平台 `bg-cli`/`browse-graphd`）、`human-shell` run 52900607489 success（Windows `winit-smoke.exe`）；非 tag 时 release job skipped。
- **tag 触发的 Release（`v1.3.0`）**：三仓 `release.yml` 全部 success 并上传资产 —— `servo-core` run 52909377676（Linux tar.gz / Windows zip / macOS tar.gz）、`human-shell` run 52909388834（Windows zip，含 `winit-smoke.exe`）、`browse-graph` run 52909399431（Linux tar.gz / Windows zip / macOS tar.gz）；根仓 `v3.7`（`880b0ae`）tag 与 Release 已创建。

### Tests

- **WPT 覆盖扩展（`servo-core/gate3/wpt-results.md`）**：新增 `html/semantics`（3208 测试，3031 as expected）、`html/canvas`（4099，4078 as expected）、`html/browsers`（841，833 as expected）、`html/` 小目录 10 个（614，358 as expected + 91 skipped）、`js-misc` 12 个 JS API 目录（4995，4647 as expected，失败集中在 WebCryptoAPI `crypto.subtle is undefined`）、`css/` 全量 86 个目录（35148，30925 as expected，88%，其中 49 个目录 `EXIT=0`）、`referrer-policy` 1483（全过）、`svg` 1594（1593）、`content-security-policy` 958（923）、`mathml` 630（628）、`navigation-api` 534（10）、`service-workers` 336（67）、`shadow-dom` 390（389）、`webvtt/parsing+api` 75（73）、`mixed-content` 388（366）、`scroll-animations` 288（25）、`speculation-rules` 551（30）、`wasm` 626（全过）、`webaudio` 358（350）、`wai-aria` 35（3）、`trusted-types` 250（248）、`web-animations` 208（97）、`webrtc` 271（16）、`upgrade-insecure-requests` 194（188）、`custom-elements` 227（225）、`html-ruby-extensions` 84（4）、`resource-timing` 176（174）、`core-aam` 1（0）、`accname` 22（14）、`webxr` 182（68）、`permissions-policy` 125（26）、`client-hints` 132（47）、`websockets` 800（全过）；batch7 剩余顶层目录：`xhr` 442（全过）、`webidl` 63（全过）、`infrastructure` 192（167）、`editing` 891（全过）、`domparsing` 100（全过）、`domxpath` 37（全过）、`webstorage` 54（53）、`webmessaging` 167（166）、`eventsource` 109（全过）、`cookies` 89（72）、`encoding-detection` 75（全过）、`mimesniff` 7（6）、`x-frame-options` 6（全过）、`secure-contexts` 13（全过）、`subresource-integrity` 39（38）、`preload` 90（87）、`performance-timeline` 76（全过）、`user-timing` 61（全过）、`element-timing` 53（0）、`event-timing` 77（64）、`navigation-timing` 62（61）、`paint-timing` 59（57）、`largest-contentful-paint` 75（71）、`layout-instability` 83（6）、`longtask-timing` 22（0）、`scheduler` 118（0）、`requestidlecallback` 21（0）、`page-visibility` 11（全过）、`page-lifecycle` 6（1）、`compat` 41（全过）、`quirks` 55（全过）、`imagebitmap-renderingcontext` 14（全过）、`fullscreen` 102（全过）、`picture-in-picture` 18（2）、`clipboard-apis` 62（全过）、`notifications` 31（全过）、`web-locks` 91（5）、`worklets` 22（0）、`animation-worklet` 39（0）、`font-access` 12（4）、`screen-orientation` 15（13）、`screen-wake-lock` 19（全过）、`credential-management` 16（全过）、`webdriver` 699（251）（`fonts`/`images` 目录无测试）；batch8 剩余 61 个顶层目录：`webgl` 29（2）、`webcodecs` 364（5）、`webauthn` 56（47）、`battery-status` 17（1）、`beacon` 17（16）、`compression` 78（42）、`contenteditable` 6（全过）、`document-policy` 10（0）、`encrypted-media` 100（0）、`fedcm` 82（79）、`file-system-access` 10（0）、`forced-colors-mode` 64（15）、`geolocation` 24（全过）、`html-aam` 36（13）、`html-media-capture` 2（0）、`https-upgrades` 6（1）、`import-maps` 59（全过）、`inert` 29（全过）、`input-events` 35（13）、`keyboard-lock` 7（0）、`loading` 53（18）、`media-capabilities` 12（0）、`media-source` 99（1）、`mediacapture-streams` 60（44）、`mediasession` 9（8）、`netinfo` 3（0）、`network-error-logging` 12（0）、`orientation-event` 29（18）、`payment-request` 33（13）、`permissions` 19（全过）、`permissions-request` 2（全过）、`permissions-revoke` 2（全过）、`pointerlock` 20（7）、`presentation-api` 13（0）、`push-api` 18（2）、`savedata` 2（0）、`screen-capture` 15（10）、`serial` 9（0）、`server-timing` 10（1）、`speech-api` 18（5）、`trust-tokens` 3（0）、`ua-client-hints` 4（0）、`uievents` 75（全过）、`urlpattern` 30（全过）、`vibration` 4（1）、`viewport` 1（0）、`virtual-keyboard` 3（0）、`visual-viewport` 21（全过）、`web-share` 15（8）、`webhid` 6（1）、`webmidi` 1（0）、`webnn` 610（93）、`webrtc-extensions` 14（0）、`webrtc-stats` 11（2）、`webtransport` 151（0）、`webusb` 49（2）、`window-management` 5（4）、`xml` 33（18）（`webgpu`/`html-longdesc`/`interfaces` 目录无测试）；累计 71598 测试、60071 as expected（83.9%）；batch6 全部 23 个目录 + batch7 全部 43 个目录 + batch8 全部 61 个目录 + batch9 全部 94 个目录（新增 80 个目录 1787 测试 / 781 as expected；14 个 js-misc/dom 合集目录单独复跑 3836 / 3794；batch9 合计 5623 / 4575，81.4%）完成；batch10（21 个剩余顶层目录，15 个有测试 + 6 个无 WPT 测试，`/root/g3/wpt-batch10.done`）完成，新增 485 测试 / 161 as expected（`cookiestore` 76/76、`accessibility` 60/59、`acid` 3/3、`cssom` 2/2、`print` 1/1；`ai` 5/200、`connection-allowlist` 9/90、`js-self-profiling` 0/28）；失败归因集中在媒体栈、WebGL 枚举、Reporting API、Service Worker/Cache Storage、SharedArrayBuffer、SubtleCrypto、View Transitions/Typed OM/Highlight API/Anchor Positioning/Container Queries/Layout API 等 Servo 上游未实现规范，见 `servo-core/gate3/探针清单.md` B16 与 §4。
- 新增 `servo-core/gate3/wpt-run.sh` 参数化 WPT 复现脚本、`servo-core/gate3/wpt-crash-triage.md`（212 条 CRASH 去重分类：媒体栈 173、非媒体 39，含 shadow-dom 深树栈溢出复现）与 `servo-core/gate3/wpt-crash-repro.sh`；servo-core 建 3 个 WPT 追踪 issue（#1 未实现 API、#2 CRASH、#3 覆盖扩展）。`servo-core/gate3/REPRO.md` §3 改为脚本用法。
- 三仓单元/集成测试（本轮增补后）：`servo-core` **41 passed（Linux）/ 40 passed（Windows）**（`zenith-shm` 1 项 `cfg(target_os = "linux")`）、`human-shell` **39 passed**、`browse-graph` **24 passed**；三仓 `cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets -- -D warnings` 0 警告（WSL2 与 Windows 原生各复跑一遍）。
- 本轮新增测试与修复：`servo-core` `zenith-ipc` `mask_secrets` 新增 **Cookie 头脱敏**正则（`Cookie: ...` → `Cookie: [REDACTED]`，整行值掩码）并追加 8 组矩阵用例（URL query `access_token`、多行 `password=hunter2\nnext line stays`、小写 `bearer`、Unicode 前后缀、`refresh_token`/`client_secret`、`Cookie` 头）与多行保留断言；`zenith-arbiter` +4 边界测试（0 预算、超大请求背压不提交驱逐、`evict_cold`/`restore` 往返与重复错误、`restore` 冲突保留归档记录）；`zenith-pool` +3 测试（注册表发现去重与坏行、`kill_and_rotate` 递增 epoch 与 `GAP_MARKER`、spawn 失败与空池）；`human-shell` `shell-hud` 命令面板空查询/状态/样式覆盖、`shell-tiling` `Rect` 边界与零尺寸布局、`shell-ime` `Dismissed` 保留 dead key 与空/多字符提交、`shell-widgets` `find_all` 不重叠与空查询、`<select>` 空/全禁用选项与 `ColorPicker` 十六进制规范化；`browse-graph` `graph-index` tokenizer/域名/检索空查询与通配符转义、`bg-cli` `percentile` 边界。
- 端到端与基线复跑（2026-12-31，最终代码 + fork 0004/0005 重编译的 `servoshell`/`servo-bridge`）：WSL2 `e2e_drive.py`（单进程 + `--multiprocess`）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py` 全 `EXIT=0`；真实站点 `login_flow.py`（practicetestautomation.com 登录成功）、`login_flow_negative.py`（`Your password is invalid!`）、`logout_flow.py`、`login_flow_site2.py`（demo.guru99.com `Successfully Logged in...`）、`captcha_handoff.py` 全 `EXIT=0`；`perf_baseline.py` `navigate` p50 475.4ms / p95 1615.2ms、`semantic.get_tree` p50 6042.4ms / p95 8855.1ms（5 站 × 3 次，`EXIT_PERF=0`）；`site_baseline.py` 8 站 `EXIT=0`（6 站真实内容；wikipedia / HN 因本机 DNS 污染 `Error loading page`）；`winit-smoke/regression.sh` 纯键位与 MCP 均 `REGRESSION_EXIT=0`（`PASS: handoff.release released=true`）、`shell-servo-smoke` `gl_fences_ok=6300` `composite_red=119377` `EXIT=0`；Windows 原生 `e2e_drive.py`（单/多进程）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`winit-smoke.exe`、`shell-servo-smoke.exe` 全 `EXIT=0`（日志 `C:/tmp/win-e2e-sec45.log`）；日志镜像 `D:/capy-build/wpt-logs/`（381 文件 / 166MB）。
- 端到端复跑（fmt/clippy 后代码，WSL2）：`e2e_drive.py`（单进程 + `--multiprocess`）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py`、`login_flow.py`、`login_flow_negative.py`、`logout_flow.py`、`login_flow_site2.py`、`captcha_handoff.py` 全部 `EXIT=0`；`tools/winit-smoke/regression.sh`（纯键位 + MCP）与 `tools/shell-servo-smoke` 重编后 `REGRESSION_EXIT=0` / `EXIT=0`。
- `login_flow.py` / `login_flow_negative.py` / `logout_flow.py` 修复：等待 `document.readyState === 'complete'` 且 `#username`/`#password`/`#submit` 就绪后再输入（站点慢加载时避免在 `DOMContentLoaded` 处理器挂载前点击），`logout_flow.py` 的 `request_id` 改为全局唯一计数（避免 browserd-mcp 幂等缓存返回旧响应）。

### Fixed

- **WPT 非媒体 CRASH 中唯一确定性崩溃已修复**：`shadow-dom/build-deep-detached-shadow-then-append-text.html`（999 层嵌套 shadow root）原在 debug 构建 `Script#1` 栈溢出（exit 139）。按上游 servo/servo#43998 根因写出 fork 补丁 `0004`（`ShadowRoot::bind_to_tree` 只在 `is_shadow_tree == No` 时做 `ShadowIncluding::Yes` 遍历、`attachShadow` 用 `IsShadowTree::No`）与 `0005`（`SERVO_STYLE_THREAD_STACK_SIZE_KB` 8192 → 32768，只打 0004 时崩溃点移到 `StyleThread#1`）。重编译 `servoshell` 后单用例 `EXIT=0`（0 unexpected）、`shadow-dom/` **390/390 as expected**（原 389/390）。

### Changed

- `browse-graph`：`rebuild()` 批处理 `set_ledger_seq`/`set_stream_watermark`（10k 节点 2960.5ms → 2399.7ms，空闲复测 1921.1ms），`bg-cli bench` 新增 `near_duplicates` 计时行（9.4ms）。
- 三仓 `cargo fmt --all` 0 差异 + `cargo clippy --workspace --all-targets -- -D warnings` 0 警告，CI 加入对应步骤。

### Known issues

- GitHub Actions 计费阻塞已解决（2026-12-30）：四仓转为公开仓库（公开仓库标准 Runner 免费，且此前扫描确认工作区与历史无真实密钥/凭据，仅清理了 `servo-core/fork/*.patch` 头部与 `gate0a` 文档里的个人邮箱/本机路径），随后手动触发 CI 全部 success：`servo-core` linux-tests + b14-macos-servo-bridge、`human-shell` linux-tests + macos-tests、`browse-graph` linux-tests + macos-tests（含新增的 `cargo fmt --check` 与 `cargo clippy -D warnings` 步骤）。

### CI

- 三仓新增 `windows-tests.yml`（Windows `cargo test --workspace --locked`）与 `audit.yml`（`cargo audit`，push/PR 依赖变更 + 每日 20:00 UTC cron）；首次运行均 success。
- `servo-core` `wpt-smoke.yml` 首次运行 **success**（run 52893756222，17m13s：ubuntu-24.04 构建带 `0004`/`0005` 的 `servoshell` → `Ran 434 tests finished in 207.7 seconds. • 434 ran as expected.`，`shadow-dom/` + `dom/collections/` + `dom/abort/` + `dom/traversal/`）；`b14-macos-servo-bridge`（run 52893703794，11m29s）success。
- `servo-core`：`b14-macos-servo-bridge.yml` 补丁链加入 `fork/0004`/`0005`；新增 `wpt-smoke.yml`（`workflow_dispatch` + 每日 18:00 UTC：v0.9.0 + fork 补丁 → 构建 `servoshell` → 跑 `shadow-dom/` + `dom/collections/` + `dom/abort/` + `dom/traversal/`）；新增 `fork/build-servoshell-linux.sh`。dependabot 试开 6 个 bump PR 后关闭并移除配置。

### Docs

- `servo-core/docs/AGENT_INTEGRATION.md`（Agent 接入指南）+ `gate3/servo-bridge/agent_quickstart.py`（WSL2 实跑 `AGENT_QUICKSTART_OK`）；`servo-core/gate3/探针清单.md` §5 与 `browse-graph/docs/gate3-探针清单.md` 记录真实 11 站 → Spool → `bg-cli` 验证（ingest 15/15、verify OK、rebuild 512ms、export 19 files、真实语料 search p50 1.6ms / p95 1.7ms）；`fork/README.md` 补上游参考（servo/servo#44016、#44052、#43888）；`human-shell/docs/DAILY_DRIVER.md` 日常入口设计稿；新增 `CoDriving-第四个15小时自主工作计划.md`。

### Docs

- 工作区文档按 PdfDecomp 习惯整理（2026-12-31）：`PLAN-15H.md` / `PLAN-15H-2.md` / `PLAN-15H-3.md` 改名为 `CoDriving-第一个/第二个/第三个15小时自主工作计划.md`，`STATUS.md` → `CoDriving-进度总览.md`，`ACCEPTANCE.md` → `CoDriving-验收对照.md`（均 `git mv` 保留历史）；新增 `CoDriving-第一个/第二个/第三个15小时自主工作总结.md`、`CoDriving-交接全案-v3.6.md`（一键接管 Master Prompt、设计铁律、架构地图、契约、验证、发布、验收清单、附录、每轮增量章）、`CoDriving-构建验收报告.md`、`CoDriving-复查评估.md`、`screenshots/`（2 张编号截图证据）；`README.md` 增加「文档导航」并同步版本与测试规模；全部旧文件名引用同步替换。
- 工作区布局照 PdfDecomp 迁移（2026-12-31）：工作区 `Human-AI Co-Driving Browser 工作区/` 为普通文件夹——`CoDriving-*.md`（11 份）与 `screenshots/` 平铺在工作区根（工作区级文档；本仓保留它们的跟踪副本，由 `C:/tmp/sync-docs.sh` 从工作区根同步，副本内跨仓链接改写为 GitHub 绝对 URL），本仓移为 `co-driving-browser/`，`servo-core/`、`human-shell/`、`browse-graph/` 提到工作区根同级；本 README 改为 `../` 引用工作区文档与三个子仓；`C:/tmp/push-all.sh` 指向新路径。

## v3.4 — 2026-12-29

### Highlights

- **Gate 0（0a/0b/0c）通过**：无窗口缓存驻留全通（0a）；0px 几何等价与 DisplayList 截断绘制归零、SHM 令牌双缓冲与违约写槽 0 panic（0b）；Linux seccomp-bpf + userns / macOS Seatbelt 沙箱与 250ms 热轮换（0c，C2 via CI）。
- **Gate 1 通过**：ACL 矩阵、写三元组/幂等/lease 抢占、`SetTrustedInputValue`（fork 原生入口）、入口脱敏、Rust `SpoolWriter` → 真 `bg-cli` 闭环。
- **Gate 2 第 2 项（`browse-graph`）通过**：`jieba-rs` 双模分词 + FTS5 三级检索（10k 节点 `p50 9.184ms` / `p95 10.549ms`）、只读 MCP（令牌认证 + 域 ACL + 审计 + 防注入）、删库全量灾备重建 `missing_cas=0`。
- **Gate 2 第 1 项（`human-shell`）本机可验证部分通过**：平台无关核心（三段式坐标/平铺/IME 状态机/页内查找/`<select>` 浮层/帧调度器）、`tools/shell-servo-smoke` 直接 `RenderingContext` 接线 + 真实 GL Fence + 4 窗格 GPU 合成 pass（WSL2 Xvfb 与 Windows 原生 WGL）、S8 Linux `fcitx5`/`ibus` 通过（macOS 原生拼音待对应平台）。
- **Gate 3（`servo-core`）通过（B1–B18）**：`browserd-mcp` 完整适配器、`zenith-arbiter` / `zenith-shm` / `zenith-pool` / `chaos-suite`、`RealContentPool` + `pool-ctl`、`gate3/servo-bridge` 驱动真实 Servo `WebView`（`navigate`/`step_action`/`semantic.get_tree`/`wait`/`key`/`screenshot`/`mouse`/`history`/`type`/`scroll`/`select`）、真实站点登录/登出/负向/第二站点/验证码接管流程、WPT 全量 `dom/`（865 测试）与 `html/` 子集（1821 测试）。
- **Gate 3（`human-shell`）通过（D1–D14，本机可验证部分）**：Handoff Dock、Split & Delegate、租约感知内存仲裁、命令面板、工作区持久化、`tools/winit-smoke` 真实窗口事件循环与键位/命令面板/Handoff Dock 回归脚本。
- **Gate 3（`browse-graph`）通过（T1–T8）**：`text_simhash` 近重复聚类、`browse-graphd`、Spool 混沌回归、开放格式导出、完整性校验、只读聚合工具 `list_gaps`/`graph_stats`。
- **工程化**：三仓 Linux CI（`linux-tests.yml`）+ `human-shell`/`browse-graph` macOS CI（`macos-tests.yml`）+ `servo-core` macOS `b14-macos-servo-bridge`；Windows 构建 target 迁至 `D:/capy-build/` 并加 `disk-guard.ps1` 磁盘守卫；四仓标准化（README / CHANGELOG / LICENSE / NOTICE）。

### Docs

- `README.md`、`CoDriving-进度总览.md`、`CoDriving-验收对照.md`、`CoDriving-第一个15小时自主工作计划.md`、`00-总书/`；各仓 `gate*/探针清单.md`、`gate3/REPRO.md`。

### Tests

- 三仓单元/集成测试：`servo-core` 33 passed（Windows）/ 34 passed（Linux）、`browse-graph` 21 passed、`human-shell` 32 passed。
- 端到端：`e2e_drive.py` / `key_screenshot_e2e.py` / `interaction_e2e.py` / `form_controls_e2e.py` 在 WSL2、Windows 原生与 macOS CI 均通过。
