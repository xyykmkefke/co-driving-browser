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
| 4.1 | `human-shell` 日常入口 `tools/shell-launch` | 可 `cargo check` 通过的二进制骨架 + README 用法 | 完成（M1–M5 实跑：M1 `frames=15620 non_blank=479931 complete=true title="Example Domain" exit=0`、红色 data 页 `red=477555`；M2–M4 含每窗格独立 WebView 多窗格合成与查找滚动高亮 `regression.sh` `LAUNCH_REGRESSION_EXIT=0`；M5 Windows 原生 `shell-launch.exe` `example.com` → `non_blank=479564 complete=true title="Example Domain" exit=0`、红色 data 页 `red=476118 exit=0`、红/蓝两窗格 `red=238400 blue=240000 panes=2 exit=0`） |
| 5.1 | `servo-bridge` `navigate` 等待策略（等 `Complete` 或超时返回可重试状态；避免回填上一页状态） | 修改 + 单用例/端到端复跑 | 完成（`NAVWAIT_OK`；真实站点 `REALNAV_OK`；`AGENT_QUICKSTART_OK`） |
| 6.1 | 预编译二进制 / 覆盖率 / 长时稳定性基线 | 评估与计划 | 完成（三仓 `release.yml` + `coverage.yml`；`servo-core/gate3/servo-bridge/soak.py` 基线 120s 74 轮 0 错误） |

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
- 2026-12-31 03:57 — §4.1 `tools/shell-launch` M1：新建 `human-shell/tools/shell-launch`（`Cargo.toml` + `src/main.rs`，复用 `HeadlessTileContext`/`ShellSession` 单窗格，CLI `[url] [--frames N] [--seconds S] [--title TEXT]`），WSL2 用 `/root/g0c/servo` 补丁源 + `CARGO_TARGET_DIR=/root/g0c/target-linux` 构建通过；Xvfb 实跑 `https://example.com/` → `frames=15620 fences_ok=15620 gl_fences_ok=15620 panes=2 active_surfaces=1 pixels=480000 non_blank=479931 red=0 complete=true title="Example Domain" load_status="Complete" exit=0`（`EXAMPLE_EXIT=0`）；红色 data 页 → `red=477555 non_blank=478415 complete=true exit=0`（`DATA_EXIT=0`）；`cargo fmt -- --check` 0 差异。`docs/DAILY_DRIVER.md` 更新 M1 状态与实跑记录，README/CHANGELOG 同步。
- 2026-12-31 04:05 — §5.1 `servo-bridge` `navigate` 等待策略修复：等待条件改为「本次导航出现进度事件 + `webview.load_status()==Complete` + 新增 ≥2 帧 + URL 变化/匹配」；25s 超时返回 `complete=false, timed_out=true`；无障碍树更新按 `nav_gen` 过滤、未 `Complete` 时返回空节点 + `complete=false`；`browserd-mcp` 透传 `complete`/`timed_out`。新增回归脚本 `gate3/servo-bridge/navigate_wait_e2e.py`（`NAVWAIT_OK`，慢页 `dt=3.1s` 标题/正文正确、下一页不回填）；真实站点复核（MDN → servo.org → practicetestautomation → example.com → iana）`REALNAV_OK`（4 站 Complete；servo.org 25s 超时 `HeadParsed complete=false nodes=0` 可重试，下一站 practicetestautomation 正确 479 节点）；`agent_quickstart.py` 复跑 `AGENT_QUICKSTART_OK`；`cargo fmt --check` 0 差异 / `cargo clippy -D warnings` 0 警告 / `cargo test --workspace --locked` 41 passed。
- 2026-12-31 05:10 — 追加完成（用户「都做」）：
  - `shell-launch` M2–M4：输入模式 `Normal/Address/Find/Palette`（`Ctrl+L` 地址栏、`Ctrl+F` JS 查找计数、`Ctrl+Shift+P` 8 命令面板）、4px 模式色条顶栏、平铺键位、`--workspace` 工作区往返、`--mcp/--bridge/--spool` Handoff Dock 接管闭环；新增 `tools/shell-launch/regression.sh`，M2+M3+M4 全 PASS `LAUNCH_REGRESSION_EXIT=0`（`find query="find-target" matches=1`、`palette exec cmd:split-h`、`workspace roundtrip (panes=3 focused=3)`、`dock window created`、`handoff.release released=true was_suspended=true`、`restored=true`）；`cargo fmt -- --check` 0 差异。
  - RSS 增长归因：E2 仅 `semantic.get_tree`（`SOAK_NAVIGATE=0`，120.7s / 79 轮）`bridge` RSS 恒 301204KB；E1 每轮 `navigate`（300.6s / 177 轮）302248→356568KB（≈305KB/轮，线性）；E3 每轮 `navigate` 跳过 JS 回读（`BRIDGE_NO_JS=1` 实验构建，121.0s / 68 轮）305104→325948KB（≈306KB/轮）→ 定位 Servo `WebView::load()` 重载路径（上游），与 semantic/JS/`updates` 无关。
  - M5（Windows 原生）：首次尝试把 WSL 的 servo 源码复制到 `D:/capy-build/g0-fork/servo` 因 9p 过慢中止（后续已改用 tarball 方案完成，见下条）。
- 2026-12-31 06:45 — 追加完成（用户第二次「都做」）：
  - `shell-launch` 多窗格渲染：`App.views: Vec<PaneView>` 每窗格独立 Servo `WebView` + `HeadlessTileContext`（尺寸=平铺 rect，attach `SurfaceSpec(w,h,2)`），`sync_views()` 随分割/关闭/工作区恢复建删；`readback_composite()` 按 layout 用 CPU 拼接回读到 800×600 主缓冲，日志 `composite views=… panes=… composited=… red=… blue=…`；fresh 启动复用初始窗格（`panes=1 views=1`）。
  - `shell-launch` 查找滚动高亮：JS `TreeWalker(SHOW_TEXT)` + `indexOf` 统计全部命中，`Range`/`Selection` 选中当前命中 + `scrollIntoView({block:'center'})`，Enter 循环下一个；日志 `find query="…" count=N index=K scrollY=Y`；WSL2 Xvfb 回归 `regression.sh` 全 PASS `LAUNCH_REGRESSION_EXIT=0`（`find query="needle-item" count=3 index=0 scrollY=0` → Enter → `index=1 scrollY=949`；`view created pane=2/3`；红/蓝两页分屏 `composite views=2 panes=2 composited=2 pixels=480000 non_blank=480000 red=237428 blue=237286`；`workspace roundtrip (panes=2 focused=1)`；MCP 模式 Handoff Dock 断言不变），`cargo fmt -- --check` 0 差异。
  - `shell-launch` M5（Windows 原生 WGL）完成：`gh api repos/servo/servo/tarball/d3c09dcb1` 下载 v0.9.0 基线（166MB）→ `D:/capy-build/g0-fork/servo` 解压 → `git apply` 全补丁链（0001–0003、c1b（排除 Cargo.lock）、c3、c4、c2、g3b（webview.rs 手动合入）、0004、0005、zenith-content-worker），与 WSL fork 33 个改动文件 md5 一致；`mozjs_sys` 内置 curl 下载失败后回退源码又因 target 目录名 panic，改用 `gh release download mozjs-sys-v153.8.0-0 -R servo/mozjs` 预编译包 + `MOZJS_ARCHIVE` 解决；`D:/capy-build/servo-target/debug/shell-launch.exe`（187MB）原生实跑：`https://example.com/` → `frames=4760 fences_ok=4761 gl_fences_ok=4761 panes=1 views=1 pixels=480000 non_blank=479564 complete=true title="Example Domain" load_status="Complete" exit=0`；红色 data 页 → `red=476118 complete=true exit=0`；红/蓝两窗格工作区恢复 → `view created pane=1/2 size=400x600`、`composite views=2 panes=2 composited=2 red=238400 blue=240000`、`workspace saved panes=2 focused=1`、`complete=true exit=0`。
  - 跨平台 DPI 修复：窗口改用 `PhysicalSize::new(800, 600)`、离屏画布固定 800×600、忽略 `Resized`（修复前 Windows 1.5× 缩放窗口 1200×900 → surfman WGL surface resize 后只合成左下 800×600 导致回读半屏 240000）。
- 2026-12-31 04:18 — §6.1：三仓新增 `release.yml`（tag `v*`/dispatch：Linux/Windows/macOS release 二进制打包并挂 GitHub Release；`human-shell` 构建 `winit-smoke.exe`）与 `coverage.yml`（`cargo llvm-cov --workspace --locked --lcov` 上传 `lcov.info`）；新增 `servo-core/gate3/servo-bridge/soak.py` 长时稳定性基线：旧桥 120.2s / 69 轮 0 错误（`mcp` RSS max 7416KB、`bridge` RSS 308760→329620KB），新桥 121.0s / 74 轮 0 错误（`mcp` RSS max 7544KB、`bridge` RSS 303436→328144KB）；`bridge` RSS 约 +20–25MB/2min 记录为后续观察项。

- 2026-12-31 15:10 — 追加（用户「思考 找先进经验 继续推进」）：`shell-launch` 从「离屏回读验证版」推进到「窗口里真正能看到、能点击/滚动/输入」——
  - 参考先进经验：Servo 官方 `winit_minimal` 嵌入范式（窗口 `RenderingContext` + `paint`/`present` + `notify_input_event`）、本仓 `winit-smoke` 的 surfman widget surface `DockRenderer` 与 `shell-servo-smoke` 的 FBO `glBlitFramebuffer`、CEF/Electron OSR 架构（离屏渲染 → 合成 → present 到宿主窗口 + 输入转发）。
  - **上屏（`WindowPresenter`）**：surfman `SurfaceType::Widget`（winit 窗口原生句柄）+ 800×600 RGBA8 画布纹理 + FBO；每帧行翻转 → `glTexSubImage2D` → `glBlitFramebuffer` 铺满窗口 → 默认帧缓冲回读统计 red/blue/bright（证明画到窗口上的像素）→ `present_bound_surface` swap；`Resized` → `resize_bound_surface`。日志 `presenter ready size=…`、`present frames=… size=WxH canvas=800x600 red=… blue=… bright=… total=…`。
  - **输入路由**：winit `CursorMoved`/`MouseInput`/`MouseWheel`/`KeyboardInput`/`Ime` → `session.layout()` 命中窗格 + `PaneTransform::window_to_device`（三段式坐标）→ `InputEvent::MouseMove/MouseLeftViewport/MouseButton/Wheel/Keyboard/Ime` 发给对应 WebView；点击切换聚焦窗格并同步 `set_focused`；Normal 模式除应用 chord 外按键直接输入页面。
  - **自绘文字 UI**：新增 `ab_glyph 0.2` + 系统字体（Windows `consola.ttf`/`segoeui.ttf`/`msyh.ttc`，Linux `DejaVuSans.ttf`/NotoSansCJK，`SHELL_LAUNCH_FONT` 可覆盖），18px 模式顶栏渲染 `NORMAL <url>` / `ADDR:` / `FIND: n/N` / `PALETTE:` 与右侧 HUD `panes/views/frames/focused`，命令面板展开 8 条结果。
  - **查找高亮**：DOM `<mark id="__shellFindMark" style="background:#ffe600">` 包裹当前命中（页面内真实高亮，下次查找还原旧 mark）+ `scrollIntoView`；读取 mark `getBoundingClientRect` + `scrollY`，日志 `find query="…" count=N index=K scrollY=Y rect=(x,y,w,h)`，CPU 叠加层再画半透明黄框。
  - **Handoff Dock 自绘**：Dock 窗口接 `WindowPresenter`（360×120 画布），绘制 `HANDOFF DOCK`/session/原因/`[Enter] release auto-release Nms`/橙色高亮条；Enter 立即释放、Esc 走外部逃生舱并释放；日志 `dock presenter ready`、`dock present size=360x120 canvas=360x120 highlight_pixels=2651 total_pixels=43200 bright=148`。
  - 实测：WSL2 Xvfb 回归（普通 + MCP 两模式）全 PASS `LAUNCH_REGRESSION_EXIT=0`——`present frames=1 size=800x600 canvas=800x600 red=0 blue=0 bright=466096 total=480000`、`page title="Scroll:76/152/304"`、`mouse wheel dy=-76 mode=DeltaLine pane=1`、`mouse button=Primary action=Down pane=1 x=80 y=55`、`page title="Typed:abc"`、`find query="needle-item" count=3 index=1 scrollY=949 rect=(82,290,96,19)`、`present … red=237428 blue=237286`、`dock present … highlight_pixels=2651 total_pixels=43200 bright=148`；Windows 原生 `example.com` → `present frames=1 … bright=466188`、`frames=1980 … present=204 exit=0`，红/蓝两窗格工作区 → `present frames=4 size=800x600 canvas=800x600 red=232800 blue=232800 bright=1067`、`present=276 exit=0`，窗口实拍 `screenshots/03-shell-launch-windows-multipane.png`（左红右蓝 + 顶栏文字 + HUD）。

  - 2026-12-31 15:40 — 追加（用户「自主推进」）：把 `shell-launch` 继续推向日常浏览器入口——动态画布/窗口缩放重排、历史后退/前进/重载、悬停状态栏——
  - **动态画布 + 缩放重排**：`App` 新增 `canvas_w/canvas_h/ui_scale`（`resumed` 取 `scale_factor().clamp(1.0,3.0)`，日志 `ui scale=1.5 initial=800x600`）；`WindowEvent::Resized` 更新画布/`session.window`、`WindowPresenter::resize` 重建纹理/FBO 并 `resize_bound_surface`（`presenter resized physical=WxH canvas=WxH`）、`sync_views()` 把每窗格 `webview.resize` 到新平铺 rect（`view resized pane=… size=WxH`）；合成/UI 叠加/输入坐标按动态画布与 `ui_scale` 计算。
  - **缩放后重绘修复**：`HeadlessTileContext::resize` 原先 `resize_bound_surface` 对 surfman `Generic` surface 在 WSL 报 `NoWidgetAttached`（旧帧被拉伸）、Windows 返回成功但不重绘；改为 `unbind_surface_from_context` → `destroy_surface` → 按新尺寸 `create_surface(Generic)` → `bind_surface_to_context` → `make_context_current` 重建离屏 surface，并由 `webview.resize` 触发 Servo `set_needs_repaint(Resize)`；缩放后现有页面按新尺寸完整重绘（WSL 1000×700 单页 `non_blank=699311 red=699109`；Windows 1478×994 两窗格 `non_blank=1469132 red=734566 blue=734566`）。
  - **历史后退/前进/重载**：`history_back()`/`history_forward()`/`reload_focused()` 调用聚焦 WebView `can_go_back`/`go_back(1)`、`can_go_forward`/`go_forward(1)`、`reload()`；Normal 模式 `Alt+Left`/`Alt+Right`/`Ctrl+R` 与命令面板 `cmd:back`/`cmd:forward`（共 10 命令）/`cmd:reload` 触发；`step()` 同步聚焦 view `url()` 到 `current_url`/pane.url（`page url=…`）。
  - **悬停状态栏**：聚焦 WebView `status_text()` 非空时在画布底部画深色状态条 + URL 文本（按 `ui_scale` 缩放）。
  - 实测：WSL2 Xvfb 回归（普通 + MCP 两模式）`LAUNCH_REGRESSION_EXIT=0`——`presenter resized physical=1000x700 canvas=1000x700`、`view resized pane=1 size=1000x700`、缩放后重绘 `present frames=215 size=1000x700 canvas=1000x700 bright=679545 total=700000`、红/蓝分屏 `composite views=2 panes=2 composited=2 pixels=700000 red=337970 blue=339886`、`history back can=true` / `history forward can=true` / `reload pane=1` / `page url=…/red.html`；Windows 原生 `MoveWindow(1000,700)`（1.5× DPI → 物理 1478×994）→ `presenter resized physical=1478x994 canvas=1478x994`、`view resized pane=1/2 size=739x994`、`frames=1520 … pixels=1469132 non_blank=1469132 red=734566 blue=734566 exit=0`；`example.com` 复跑 `presenter resized physical=1898x1115` → `800x600`、`frames=3011 … title="Example Domain" exit=0`。

  - 2026-12-31 16:05 — 追加（用户「自主推进」续）：`shell-launch` 事件驱动空闲循环 + `Ctrl+Q` 退出——
  - **真实 waker + 按需合成**：Servo `event_loop_waker` 由 `NoopWaker` 换成 `WinitWaker(EventLoopProxy<ShellUserEvent>)`，事件循环用 `EventLoop::with_user_event()`；交互模式（无 `--frames/--seconds`）`ControlFlow::Wait`（Dock 倒计时 `WaitUntil`），新增 `ui_dirty`（键鼠/IME/焦点/缩放/状态栏/MCP）与 `last_status`，`step()` 仅在 `any_dirty || ui_dirty` 时 `readback_composite()`；空闲且无 Dock 上屏时 `about_to_wait` 休眠 4ms 规避 X11/Xvfb 空转；`--frames/--seconds` 测试模式保持原 `Poll` 节奏。
  - **Ctrl+Q 退出**：Normal 与文本模式 `Ctrl+Q` → `pending_quit` → `finish`（保存工作区 + 摘要，`key Ctrl+Q -> quit`、`exit=0`）；交互模式 `RedrawRequested` 标 `ui_dirty` 以便遮挡恢复后重绘。
  - 实测：WSL2 Xvfb 交互空闲主线程 CPU 3s 窗口 **2.60s → 0.18s**（约 -93%，`/proc/<tid>/stat`）；Windows 原生交互 8s 累计 CPU **9.39s → 1.17s**（`frames=22 fences_ok=21 … complete=true title="Example Domain" exit=0`，窗口关闭触发 `CloseRequested`）；WSL2 回归新增交互模式阶段（无自动退出参数启动 → `Ctrl+Q`）：`present frames=1 size=800x600 canvas=800x600`、`key Ctrl+Q -> quit`、`frames=[1-9]… exit=0`，普通 + MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`；Windows auto-exit 复跑 `example.com` `frames=2250 … present=232 exit=0`、红/蓝两窗格 `red=240000 blue=240000 exit=0`、`MoveWindow` 1478×994 `red=734566 blue=734566 exit=0`。

  - 2026-12-31 17:55 — 追加（用户「都做」）：`shell-launch` IME 预编辑/候选框定位、Servo 右键菜单自绘、剪贴板/拖选/链接点击、Windows 输入自动化——
  - **IME**：`Ime::Preedit` → `ime_composition` 状态机（Start/Update/End）→ `ImeEvent::Composition`；`Ime::Commit` Normal 转发页面、文本模式插入自绘输入框并显示 `[preedit]`；`show_embedder_control(InputMethod)` 记录输入框区域 → `window.set_ime_cursor_area`（`ime control pane=1 type=Text position=(20,40,246,34)` → `ime cursor area x=20 y=40 w=246 h=34`）；`hide_embedder_control` 清理。
  - **右键菜单**：`EmbedderControl::ContextMenu` → 自绘菜单（`context menu open pane=1 items=7 labels=["Cut", "Copy", "Paste", "Select All", "Back", "Forward", "Reload"]`），Up/Down/Enter/Esc + 鼠标命中 → `select(action)`/`dismiss()`。
  - **剪贴板/拖选/链接**：`arboard 3` 直接依赖 + `ShellClipboard: ClipboardDelegate`（`clipboard set/get/clear text_len=…`）；页面 `Ctrl+C/V/X/A` 与自绘输入框 `Ctrl+C/X/V`；回归拖选 → 复制 → 粘贴（`text_len=15` → `Typed:abclect-me-text mo`）、链接点击 `Red Pane` → `Alt+Left` 返回。
  - **Windows 输入自动化**：`tools/shell-launch/win-input-test.ps1` + `win-input-page/`（DPI-aware user32 鼠标/键盘）；Windows 实跑 `clipboard set/get text_len=18` → `Typed:lect-me-text more`、右键菜单 + Esc、`Ctrl+L` 地址栏经 `ime commit ui mode=address text="http://127.0.0.1:8789/red.html"` 提交 → `Red Page` → `Alt+Left` → `Ctrl+Q exit=0`。
  - 验证：`cargo test --offline --bin shell-launch` 2 passed（`ime_composition_state_machine`、`normalize_url_rules`）；WSL2 回归普通 + MCP `LAUNCH_REGRESSION_EXIT=0`（`--seconds 34`）。

  - 2026-12-31 18:25 — 追加（用户「都做」续）：`shell-launch` 多窗格 GPU 合成——
  - `SharedGl`（窗口 widget surface 单一 surfman 设备/上下文）+ `GpuPaneContext`（每窗格共享上下文内 RGBA8 纹理/FBO，替代 `HeadlessTileContext`）+ `GpuPresenter`（`glBlitFramebuffer` 窗格 FBO → 窗口 widget surface，透明 UI 叠加层 `ui_buf` 上传 `ui_tex` 后 GLSL 150/300 es 着色器 `SRC_ALPHA/ONE_MINUS_SRC_ALPHA` 混合）；`fill_rect`/`draw_text` 改 `blend_over` source-over 兼容透明覆盖层与 Dock 不透明画布；窗口帧缓冲回读仅统计 `red/blue/bright/non_blank`。
  - 实测：WSL2 回归普通 + MCP `LAUNCH_REGRESSION_EXIT=0`（`composite views=2 panes=2 composited=2 pixels=700000 red=337970 blue=339886`、`present frames=1237 size=1000x700 canvas=1000x700 red=337970 blue=339886 bright=2151`）；Windows 原生 `example.com` `frames=4210 … exit=0`、红/蓝两窗格 `red=229200 blue=229200 exit=0`、`MoveWindow` 1478×994 `red=714613 blue=714613 exit=0`、`win-input-test.ps1` 全流程 `exit=0`、交互空闲 8s CPU 0.5s；`cargo test --offline --bin shell-launch` 2 passed。
  - 2026-12-31 18:45 — 发布收口（用户「都做」③）：`human-shell` tag `v1.3.1`（`f70edca`）与根仓 tag `v3.7.1`（`8ca53c7`）推送；`human-shell` `release.yml run 52947979038 success，自动创建 Release 并上传 `human-shell-x86_64-pc-windows-msvc.zip`（489887 B）；随后经 API 上传 `shell-launch.exe`（188207616 B，Windows x86_64 单文件，仅依赖系统 DLL + VC++ 运行库 `MSVCP140`/`VCRUNTIME140`）并验证资产下载（HTTP 206，`MZ` 头）；Release notes 替换为策划文案（`C:/tmp/rel-hs-131.md`）；根仓 `v3.7.1`（`8ca53c7`）tag 与 Release 已创建（`C:/tmp/rel-root-371.md`）。

## 6. 完成情况（截至 2026-12-31 04:25 UTC，本轮完成）

| 项 | 状态 | 产出 |
| --- | --- | --- |
| §1.1 `0004`/`0005` 本地 `git apply --check` | 完成 | `OK0004` / `OK0005`（3 文件 +18/−9） |
| §1.2 CI 补链 | 完成 | `b14`（含 `0004`/`0005`）run 52893703794 success 11m29s；`wpt-smoke` run 52893756222 success 17m13s（`Ran 434 tests … 434 ran as expected`）；三仓 `windows-tests`/`audit` 首次 success；dependabot 6 个 PR 关闭并移除 |
| §1.3 `build-servoshell-linux.sh` | 完成 | `servo-core/fork/build-servoshell-linux.sh` |
| §1.4 `fork/README.md` 上游参考 | 完成 | servo/servo#44016、#44052、#43888 |
| §2.1/2.2 Agent 接入 | 完成 | `docs/AGENT_INTEGRATION.md` + `agent_quickstart.py`（`AGENT_QUICKSTART_OK`） |
| §3.1/3.2 真实数据 browse-graph | 完成 | 11 站 / 15 事件 / 29739 字节；ingest 623ms、verify 2ms OK、rebuild 512ms、export 19 files、真实语料 search p50 1.6ms / p95 1.7ms；`navigate` 慢站提前返回 `HeadParsed` + 标题滞后已记录 |
| §4.1 `tools/shell-launch` | 完成（M1–M5，含多窗格渲染与查找滚动高亮） | M1：`example.com` → `frames=15620 fences_ok=15620 gl_fences_ok=15620 non_blank=479931 complete=true title="Example Domain" exit=0`，红色 data 页 `red=477555 exit=0`；M2–M4：`tools/shell-launch/regression.sh` `LAUNCH_REGRESSION_EXIT=0`（查找 `count=3 index=0` → `index=1 scrollY=949`、`view created pane=2/3`、红/蓝分屏 `red=237428 blue=237286`、`workspace roundtrip (panes=2 focused=1)`、Handoff Dock `released=true restored=true`）；M5：Windows 原生 `shell-launch.exe` `example.com` → `non_blank=479564 complete=true title="Example Domain" exit=0`、红色 data 页 `red=476118 exit=0`、红/蓝两窗格 `red=238400 blue=240000 panes=2 exit=0`；`docs/DAILY_DRIVER.md` §4/§4.1/§4.2/§4.3 |
| §5.1 `navigate` 等待策略修复 | 完成 | `servo-bridge` 等待 `Complete`（进度事件 + `load_status()==Complete` + 新帧 + URL 变化），超时返回 `complete=false/timed_out=true`；`nav_gen` 语义树过滤 + 未完成返回空节点；`browserd-mcp` 透传字段；`navigate_wait_e2e.py` `NAVWAIT_OK`；真实站点 `REALNAV_OK`（4 站 Complete + servo.org 可重试超时、下一站不回填）；`AGENT_QUICKSTART_OK`；fmt/clippy/test 41 passed |
| §6.1 预编译二进制 / 覆盖率 / 长时稳定性 | 完成（评估 + 首版落地 + tag Release 验证） | 三仓 `release.yml` + `coverage.yml`（行覆盖 72.6% / 96.1% / 72.8%，门槛 70/90/70）；`soak.py` 基线 + RSS 归因（仅 semantic 0 增长、每轮 navigate ≈305KB/轮 → Servo `WebView::load()` 重载路径）；`v1.3.0` tag Release 三仓 success 并上传 7 个二进制资产，根 `v3.7` Release 已创建 |
| §4.2 日常入口续做（上屏/输入/文字 UI/Dock 自绘） | 完成 | `WindowPresenter` widget surface 上屏（`present frames=… red=… blue=… bright=…`）；鼠标滚轮/点击/键盘输入路由（`page title="Scroll:76"`、`Typed:abc`）；`ab_glyph` 顶栏/HUD/面板文字；DOM `<mark>` 查找高亮 + `rect=(82,290,96,19)`；Handoff Dock 自绘（`highlight_pixels=2651 total_pixels=43200`）；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`；Windows 原生上屏实拍 `screenshots/03-shell-launch-windows-multipane.png` |
| §4.2 日常入口续做（动态画布/缩放重排/历史/状态栏） | 完成 | 动态画布 + `Resized` 重排各窗格并重建离屏 surface 触发重绘（WSL `presenter resized physical=1000x700 canvas=1000x700`、`present … total=700000`；Windows `MoveWindow` 1478×994 两窗格重绘 `red=734566 blue=734566 exit=0`）；历史 `Alt+Left`/`Alt+Right`/`Ctrl+R` + `cmd:back`/`cmd:forward`（10 命令）→ `history back/forward can=true`、`reload pane=1`、`page url=…`；底部悬停链接状态栏；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.5） |
| §4.2 日常入口续做（事件驱动空闲循环 + Ctrl+Q） | 完成 | `WinitWaker` + `ControlFlow::Wait` + `ui_dirty` 按需合成 + 空闲 4ms 休眠；WSL2 交互空闲 CPU 2.60s→0.18s/3s 窗口，Windows 交互 8s CPU 9.39s→1.17s（`frames=22 present=7 exit=0`）；`Ctrl+Q` 退出（`key Ctrl+Q -> quit`、`exit=0`）；回归新增交互模式阶段，WSL2 普通/MCP `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.6） |
| §4.2 日常入口续做（IME/右键菜单/剪贴板/拖选/链接/Windows 自动化） | 完成 | IME 预编辑状态机 + `show_embedder_control` → `set_ime_cursor_area`（`ime control`/`ime cursor area`）；Servo ContextMenu 自绘 + 键鼠选择（`context menu open/dismiss`）；`arboard` 剪贴板 + 拖选 + 链接点击（`clipboard set/get text_len=15`、`Red Pane`）；`win-input-test.ps1` Windows 原生自动化全流程 `exit=0`；`cargo test --bin shell-launch` 2 passed；WSL2 普通/MCP `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.7） |
| §4.2 日常入口续做（多窗格 GPU 合成） | 完成 | `SharedGl` + `GpuPaneContext`（每窗格 FBO 纹理）+ `GpuPresenter`（`glBlitFramebuffer` 直出窗口 + 透明 UI 叠加层着色器混合）；`blend_over` source-over；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`（`composite views=2 panes=2 composited=2 pixels=700000 red=337970 blue=339886`）；Windows `example.com` `frames=4210 exit=0`、红/蓝 `red=229200 blue=229200 exit=0`、1478×994 `red=714613 blue=714613 exit=0`、`win-input-test.ps1` `exit=0`、交互空闲 8s CPU 0.5s（`human-shell/docs/DAILY_DRIVER.md` §4.8） |

未完成 / 说明：`shell-launch` M1–M5 + 上屏/输入/文字 UI/Dock 自绘 + 动态画布/缩放重排/历史/状态栏 + IME/右键菜单/剪贴板/拖选/链接 + 多窗格 GPU 合成（共享 GL 上下文 + 窗格 FBO 纹理 blit + 透明 UI 叠加层着色器混合）已完成；仍保留的限制：无标签页/书签/历史 UI（只有键盘与命令面板后退/前进/重载）、WebGL external image 不可用（`connection()/adapter()` 返回 `None`）、窗口缩放后首帧统计可能为过渡帧、`<select>`/`<input type=file|color>`/`alert()`/权限条/tooltip 等其它 embedder control 未接、IME 候选窗未自绘（仅 `set_ime_cursor_area`，真实中文 IME 需人工验证）；`servo-bridge` 的 `servo.org` 在 25s 内是否 `Complete` 取决于网络/资源（超时按可重试状态处理），RSS 增长已归因到 Servo `WebView::load()` 重载路径（上游，约 250–305KB/次）；`release.yml`/`coverage.yml` 首次运行结果见 `CoDriving-第四个15小时自主工作总结.md`；`servoshell` 重编成本仍是迭代瓶颈；已重打 tag：`human-shell` `v1.3.1`（`f70edca`）与根仓 `v3.7.1`（`8ca53c7`），`servo-core`/`browse-graph` 本轮无改动保持 `v1.3.0`；`v1.3.1` Release 资产含 `shell-launch.exe` + `human-shell-x86_64-pc-windows-msvc.zip`；⑥ 上游 RSS 观察项保持记录。
