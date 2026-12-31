# 接下来 15 小时自主工作计划（2026-12-29 16:50 UTC → 2026-12-30 07:50 UTC）

> 原则：只记录**已实测**结果；每项都有明确产出与验收命令；不阻塞等待后台任务（每 ~10–15 分钟短检查并汇报）；Windows 构建 target 在 `D:/capy-build/`（C: 不写大缓存）；每完成一项即提交并推送对应仓库。
> 任务量按「尽可能多」排，未完成不影响已交付部分。

## 0. 正在进行（T+0 → T+1.5h）

| # | 任务 | 产出 / 验收 | 状态 |
|---|------|-------------|------|
| 0.1 | `html/browsers`（841 测试）+ `html/` 小目录（~430 测试）WPT 重跑（设备离线时在 155/841 中断，已用 4 进程重启） | `/root/g3/wpt-html-browsers.log`、`/root/g3/wpt-html-small.log` 出现 `Ran N tests` 汇总 | 进行中 |
| 0.2 | 0.1 结果写入 `servo-core/gate3/探针清单.md` B16、`CoDriving-进度总览.md`、`CoDriving-验收对照.md`、`servo-core/README.md` 并提交推送 | 根仓 + servo-core `origin/main` 同步 | 待 0.1 |

## 1. WPT 覆盖扩展（T+1h → T+7h，后台长跑 + 分段写文档）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 1.1 | `css/` 代表目录第一批：`css/css-color`、`css/css-variables`、`css/css-cascade`、`css/css-text` | 每目录日志 `/root/g3/wpt-css-*.log` + 汇总行，写入 B16 |
| 1.2 | `css/` 第二批：`css/css-flexbox`、`css/selectors`、`css/css-sizing`、`css/css-overflow` | 同上 |
| 1.3 | `fetch/`（fetch API 全套） | 日志 + 汇总 |
| 1.4 | `workers/`、`encoding/`、`streams/` | 日志 + 汇总 |
| 1.5 | `FileAPI/`、`IndexedDB/`、`WebCryptoAPI/` | 日志 + 汇总 |
| 1.6 | `pointerevents/`、`resize-observer/`、`intersection-observer/`、`selection/`、`focus/` | 日志 + 汇总 |
| 1.7 | 新建 `servo-core/gate3/wpt-results.md`：全部已跑目录汇总表（目录 / 测试数 / as expected / 失败分类 / 日志路径 / 结论） | 文档 + 推送 |
| 1.8 | 新建 `servo-core/gate3/wpt-run.sh`：可复现 WPT 脚本（参数化目录列表、进程数、日志路径） | 脚本 + `REPRO.md` 引用 |

## 2. 工程化与仓库标准补全（T+1h → T+4h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 2.1 | 三仓 CI 加 `cargo clippy --workspace --all-targets -- -D warnings` 步骤（WSL 已验证 0 警告） | workflow 更新 + CI 绿 |
| 2.2 | 手动触发三仓 `linux-tests.yml`（及 `human-shell`/`browse-graph` `macos-tests.yml`），确认 `cargo fmt --check` 与新 clippy 步骤通过 | **完成**（2026-12-30）：此前 GitHub Actions 因账号计费/额度无法启动（annotation 原文见根 CHANGELOG）；四仓转为公开后（公开仓库标准 Runner 免费；公开前已扫描工作区与历史，无真实密钥，清理了个人邮箱/本机路径）手动触发全部 success：`servo-core` linux-tests（run 52681125910）+ b14-macos-servo-bridge（52681259183）、`human-shell` linux-tests（52681130786）+ macos-tests（52681134725）、`browse-graph` linux-tests（52681139016）+ macos-tests（52681143241） |
| 2.3 | GitHub 标准文件：四仓 `CONTRIBUTING.md`、`.github/ISSUE_TEMPLATE/{bug_report,feature_request}.md`、`.github/PULL_REQUEST_TEMPLATE.md`、`SECURITY.md` | 文件 + 推送 |
| 2.4 | 四仓 `docs/ARCHITECTURE.md`（mermaid：servo-core 控制面/SHM/内容进程、human-shell 壳层、browse-graph 数据流、集群总图） | 文档 |
| 2.5 | Windows 原生复跑三仓 `cargo test`（fmt 后代码） | 27 / 21 / 26 passed 记录 |
| 2.6 | `servo-core/gate3/REPRO.md` 增加 WPT 复现章节（各目录命令 + 预期汇总） | 文档 |

## 3. 代码质量与性能（T+4h → T+9h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 3.1 | `browse-graph` `rebuild` 性能：10k 节点 `bg-cli bench` 重建计时 | 已完成（`c55f222`）：逐条 `set_ledger_seq`/`set_stream_watermark` 改内存归并循环外各写一次；同负载 2960.5ms → 2399.7ms（约 -19%），空闲复测 1921.1ms；查询 `p50=8.908ms / p95=10.317ms` PASS |
| 3.2 | `browse-graph` `near_duplicates` 优化（候选分桶/前缀过滤）或给出结论 | 已完成（`c55f222`）：`bg-cli bench` 加计时行，10k 节点 `max_distance=24` 9.4ms（命中 3359）→ 全表扫描已满足，暂不分桶 |
| 3.3 | `servo-core` `zenith-arbiter` 补充测试（冷驱逐边界、背压、租约抢占） | 新增测试通过 |
| 3.4 | `human-shell` `shell-ime` 候选窗坐标 + `shell-tiling` 多窗格布局补充测试 | 新增测试通过 |
| 3.5 | `servo-core` `mask_secrets` 追加矩阵用例（token/JWT/邮箱/手机号/URL query） | 测试通过 |
| 3.6 | 三仓 `cargo test --workspace` + `cargo fmt --check` + `cargo clippy` 全量复跑 | 测试数记录 |

## 4. 真实站点与端到端复跑（T+9h → T+12h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 4.1 | 重跑 `e2e_drive.py`（单进程 + 多进程）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`（WSL） | 全 `EXIT=0` |
| 4.2 | 重跑 `login_flow.py` / `login_flow_negative.py` / `logout_flow.py` / `login_flow_site2.py` / `captcha_handoff.py`（外网依赖） | 结果记录（成功或网络原因） |
| 4.3 | 重跑 `perf_baseline.py` / `site_baseline.py`（8 站） | 数据表更新 |
| 4.4 | 重跑 `real_worker_e2e.py`（B15） | 日志 |
| 4.5 | 重跑 `human-shell/tools/winit-smoke/regression.sh`（纯键位 + MCP）与 `shell-servo-smoke`（WSL Xvfb） | `REGRESSION_EXIT=0`、`APP_EXIT=0` |
| 4.6 | Windows 原生复跑 `winit-smoke` + `browserd-mcp` + `servo-bridge` 链路 | 记录 |

## 5. 收尾（T+12h → T+15h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 5.1 | 结果写入本文件 §8、`CoDriving-进度总览.md`、`CoDriving-验收对照.md`、`servo-core/README.md`、各仓 `CHANGELOG.md` | 文档 |
| 5.2 | 四仓提交推送 + `origin/main` 同步核对 | 四仓同步 |
| 5.3 | WPT 日志镜像到 `D:/capy-build/wpt-logs/`，磁盘空间记录 | 空间记录 |

## 6. 任务池（有余力继续做，按优先级）

- P1：`css/css-grid`（3826）、`css/css-transforms`（1248）、`css/css-contain`（836）分批跑。
- P1：`servo-core` `gate3/wpt-results.md` 增加「失败归因」小节（Servo 上游缺失 vs 本项目回归）。
- P2：`human-shell` `shell-hud` 增加更多确定性状态快照测试（命令面板过滤、Handoff Dock 状态）。
- P2：`browse-graph` `bg-cli bench` 增加 `near_duplicates` / `rebuild` 耗时基准。
- P3：四仓 README 增加 mermaid 架构图链接与「参考/致谢」小节。
- P3：`servo-core/gate3/servo-bridge/README.md` 补充 `wpt-run.sh` 与 `wpt-results.md` 链接。

## 7. 风险与降级

- **WPT 长跑**：每个目录单独日志（`/root/g3/wpt-*.log`）；后台 op 6h 超时前切换目录；日志镜像到 `D:/capy-build/wpt-logs/`；设备离线中断时从日志解析已跑部分并重启该目录。
- **外网依赖任务**（真实站点登录/基线）：失败不阻塞，如实记录原因。
- **磁盘**：Windows 构建 target 在 `D:/capy-build/`，C: 不写大缓存；WSL 磁盘 891GB 可用。
- **GitHub 网络**：推送/gh API 间歇失败，用重试循环（最多 20–25 次）。

## 8. 执行结果（2026-12-30 更新）

### 完成情况

| 任务 | 状态 | 结果摘要 |
|---|---|---|
| §1 WPT 覆盖扩展 | 完成（css/ 全量 + html/ 主要目录 + dom/ + 12 个 JS API 目录） | 新增 `html/semantics` 3208（3031 as expected）、`html/canvas` 4099（4078）、`html/browsers` 841（833）、`html/` 小目录 10 个 614（358 as expected + 91 skipped）；`js-misc` 合集（`fetch`/`workers`/`encoding`/`streams`/`FileAPI`/`IndexedDB`/`WebCryptoAPI`/`pointerevents`/`resize-observer`/`intersection-observer`/`selection`/`focus`）4995 测试、4647 as expected（WebCryptoAPI `crypto.subtle is undefined` 为主）；`css/` 14 个代表目录 14238 测试、14160 as expected（`css-color`/`css-variables`/`css-cascade`/`selectors`/`css-grid`/`css-backgrounds`/`css-writing-modes`/`css-ui`/`css-transforms` 全过）；`css/` 其余 72 个目录 20910 测试、16765 as expected（80%，40 个目录 `EXIT=0`）；**`css/` 全量 86 目录合计 35148 测试、30925 as expected（88%）**。**batch5/batch6 顶层目录**：`referrer-policy` 1483（全过）、`svg` 1594（1593）、`content-security-policy` 958（923）、`mathml` 630（628）、`webvtt/parsing+api` 75（73）、`navigation-api` 534（10）、`service-workers` 336（67）、`shadow-dom` 390（389；fork 0004+0005 后 390/390），`mixed-content` 388（366）、`scroll-animations` 288（25）、`speculation-rules` 551（30）、`wasm` 626（全过，`EXIT=0`）、`webaudio` 358（350）、`wai-aria` 35（3）、`trusted-types` 250（248）、`web-animations` 208（97）、`webrtc` 271（16）、`upgrade-insecure-requests` 194（188）、`custom-elements` 227（225）、`html-ruby-extensions` 84（4）、`resource-timing` 176（174）、`core-aam` 1（0）、`accname` 22（14）、`webxr` 182（68）、`permissions-policy` 125（26）、`client-hints` 132（47）、`websockets` 800（全过，`EXIT=0`）、`xhr` 442（全过，`EXIT=0`）、`webidl` 63（全过，`EXIT=0`）、`infrastructure` 192（167）、`editing` 891（全过，`EXIT=0`）、`domparsing` 100（全过，`EXIT=0`）、`domxpath` 37（全过，`EXIT=0`）、`webstorage` 54（53）、`webmessaging` 167（166）、`eventsource` 109（全过，`EXIT=0`）、`cookies` 89（72）、`encoding-detection` 75（全过，`EXIT=0`）、`mimesniff` 7（6）、`x-frame-options` 6（全过，`EXIT=0`）、`secure-contexts` 13（全过，`EXIT=0`）、`subresource-integrity` 39（38）、`preload` 90（87）、`performance-timeline` 76（全过，`EXIT=0`）、`user-timing` 61（全过，`EXIT=0`）、`element-timing` 53（0）、`event-timing` 77（64）、`navigation-timing` 62（61）、`paint-timing` 59（57）、`largest-contentful-paint` 75（71）、`layout-instability` 83（6）、`longtask-timing` 22（0）、`scheduler` 118（0）、`requestidlecallback` 21（0）、`page-visibility` 11（全过，`EXIT=0`）、`page-lifecycle` 6（1）、`compat` 41（全过，`EXIT=0`）、`quirks` 55（全过，`EXIT=0`）、`imagebitmap-renderingcontext` 14（全过，`EXIT=0`）、`fullscreen` 102（全过，`EXIT=0`）、`picture-in-picture` 18（2）、`clipboard-apis` 62（全过，`EXIT=0`）、`notifications` 31（全过，`EXIT=0`）、`web-locks` 91（5）、`animation-worklet` 39（0）、`font-access` 12（4）、`screen-orientation` 15（13）、`screen-wake-lock` 19（全过，`EXIT=0`）、`credential-management` 16（全过，`EXIT=0`）、`webdriver` 699（251）、`webgl` 29（2）、`webcodecs` 364（5）、`webauthn` 56（47）、`battery-status` 17（1）、`beacon` 17（16）、`compression` 78（42）、`contenteditable` 6（全过，`EXIT=0`）、`document-policy` 10（0）、`encrypted-media` 100（0）、`fedcm` 82（79）、`file-system-access` 10（0）、`forced-colors-mode` 64（15）、`geolocation` 24（全过，`EXIT=0`）、`html-aam` 36（13）、`html-media-capture` 2（0）、`https-upgrades` 6（1）、`import-maps` 59（全过，`EXIT=0`）、`inert` 29（全过，`EXIT=0`）、`input-events` 35（13）、`keyboard-lock` 7（0）、`loading` 53（18）、`media-capabilities` 12（0）、`media-source` 99（1）、`mediacapture-streams` 60（44）、`netinfo` 3（0）、`network-error-logging` 12（0）、`orientation-event` 29（18）、`payment-request` 33（13）、`permissions-request` 2（全过，`EXIT=0`）、`permissions-revoke` 2（全过，`EXIT=0`）、`pointerlock` 20（7）、`presentation-api` 13（0）、`push-api` 18（2）、`screen-capture` 15（10）、`speech-api` 18（5）、`uievents` 75（全过，`EXIT=0`）、`web-share` 15（8）、`webhid` 6（1）、`webmidi` 1（0）、`webnn` 610（93）、`webrtc-extensions` 14（0）、`webrtc-stats` 11（2）、`webtransport` 151（0）、`webusb` 49（2）、`mediasession` 9（8）、`permissions` 19（全过，`EXIT=0`）、`savedata` 2（0）、`serial` 9（0）、`server-timing` 10（1）、`trust-tokens` 3（0）、`ua-client-hints` 4（0）、`urlpattern` 30（全过，`EXIT=0`）、`vibration` 4（1）、`viewport` 1（0）、`virtual-keyboard` 3（0）、`visual-viewport` 21（全过，`EXIT=0`）、`window-management` 5（4）、`xml` 33（18）；**WPT 累计 71598 测试、60071 as expected（83.9%）**；batch6 全部 23 个目录、batch7 全部 43 个目录、batch8 全部 61 个目录、batch9 全部 94 个目录跑完（batch9 新增 80 个目录 1787 测试 / 781 as expected，另 14 个 js-misc/dom 合集目录单独复跑 3836 / 3794；batch9 合计 5623 / 4575，81.4%）。`gate3/wpt-run.sh`、`gate3/wpt-results.md` 已落盘，日志镜像到 `D:/capy-build/wpt-logs/` |
| §2 工程化 | 完成 | 三仓 `cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets -- -D warnings` 0 警告、CI 加对应步骤；GitHub 标准文件（CONTRIBUTING/SECURITY/ISSUE+PR 模板）+ 四仓 `docs/ARCHITECTURE.md` + 标准 README/CHANGELOG/LICENSE/NOTICE 完成；Windows 原生复跑 `servo-core` 33 / `human-shell` 34 / `browse-graph` 21 passed；四仓转公开后（2026-12-30）手动触发 CI 全部 success（servo-core linux-tests + b14-macos-servo-bridge、human-shell linux-tests + macos-tests、browse-graph linux-tests + macos-tests） |
| §3 质量与性能 | 完成 | `browse-graph` `rebuild()` 批处理写 watermark/ledger_seq：同负载 2960.5ms → 2399.7ms（约 -19%），空闲复测 1921.1ms；`bg-cli bench` 加 `near_duplicates` 计时（10k 节点 9.4ms，暂不分桶）；`servo-core` `mask_secrets` 扩展 +10 组用例、`zenith-arbiter` +5 测试（34 passed Linux / 33 passed Windows）；`human-shell` `shell-tiling`/`shell-ime` +6、`shell-hud` +2（34 passed）；三仓 fmt/clippy/test 全绿 |
| §4 端到端复跑 | 完成 | WSL2：`e2e_drive.py`（单进程 19→21 / 多进程 17→19）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py`、`login_flow.py`、`login_flow_negative.py`、`logout_flow.py`、`login_flow_site2.py`、`captcha_handoff.py` 全部 `EXIT=0`；`winit-smoke` 回归（纯键位 + MCP）`REGRESSION_EXIT=0`；`shell-servo-smoke` 重编后 `frames=5060 gl_fences_ok=5060 composite_red=119377` `EXIT=0`；Windows 原生：4 个 e2e + `winit-smoke.exe`（MCP + Handoff Dock，`frames=523674`）+ `shell-servo-smoke.exe`（WGL 4 窗格，`frames=4700 gl_fences_ok=4701`）全部 `EXIT=0`；站点基线 6/8 站正常（`wikipedia.org`/`news.ycombinator.com` 本机网络不可达），`perf_baseline` `navigate p50=444.0ms / p95=1622.9ms` |
| §5 收尾 | 进行中 | 文档随结果滚动更新；四仓 `main` 与 `origin/main` 同步；WPT/端到端日志镜像 `D:/capy-build/wpt-logs/` |
| §6 任务池 | 完成 P1/P2/P3 可做项 | `wpt-results.md` 失败归因（媒体栈/WebGL/Gamepad/Storage Buckets/Reporting API/Service Worker/Cache Storage/SharedArrayBuffer/window.open 等）；`shell-hud` 新增命令面板过滤与多条目 Handoff Dock 快照测试；四仓 README 加「参考与致谢」与 `docs/ARCHITECTURE.md` 链接；`servo-bridge/README.md` 补 `wpt-run.sh`/`wpt-results.md` 链接与 `request_id` 幂等说明 |

### 关键数据

- 单元/集成测试：`servo-core` 34 passed（Linux）/ 33 passed（Windows）、`human-shell` 34 passed、`browse-graph` 21 passed。
- WPT（真实 `servoshell`，`--processes 4 --timeout-multiplier 4`）：`dom/` 865、`html/` 子集 1821、`html/semantics` 3208、`html/canvas` 4099、`html/browsers` 841、`html/` 小目录 614、`css/css-color` 396、`css/css-variables` 252、`css/css-cascade` 162、`css/selectors` 842、`js-misc` 4995（4647 as expected）、`css/` 其余 72 目录 20910（16765 as expected）已完成；`css/` 全量 86 目录合计 35148 测试、30925 as expected（88%）；**batch5/batch6 顶层目录（`/root/g3/wpt-top-*.log`、`/root/g3/wpt-top2-*.log`）**：`referrer-policy` 1483（1483 as expected，`EXIT=0`）、`svg` 1594（1593）、`content-security-policy` 958（923）、`mathml` 630（628）、`webvtt/parsing+api` 75（73）、`navigation-api` 534（10，Navigation API 未实现）、`service-workers` 336（67，Service Worker 未实现）、`shadow-dom` 390（389；fork 0004+0005 后 390/390）；`webvtt/rendering` 视频用例过慢已取消、`mixed-content` 388（366）、`scroll-animations` 288（25）、`speculation-rules` 551（30）、`wasm` 626（全过，`EXIT=0`）、`webaudio` 358（350）、`wai-aria` 35（3）、`trusted-types` 250（248）、`web-animations` 208（97）、`webrtc` 271（16）、`upgrade-insecure-requests` 194（188）、`custom-elements` 227（225）、`html-ruby-extensions` 84（4）、`resource-timing` 176（174）、`core-aam` 1（0）、`accname` 22（14）、`webxr` 182（68）、`permissions-policy` 125（26）、`client-hints` 132（47）、`websockets` 800（全过，`EXIT=0`）、`xhr` 442（全过，`EXIT=0`）、`webidl` 63（全过，`EXIT=0`）、`infrastructure` 192（167）、`editing` 891（全过，`EXIT=0`）、`domparsing` 100（全过，`EXIT=0`）、`domxpath` 37（全过，`EXIT=0`）、`webstorage` 54（53）、`webmessaging` 167（166）、`eventsource` 109（全过，`EXIT=0`）、`cookies` 89（72）、`encoding-detection` 75（全过，`EXIT=0`）、`mimesniff` 7（6）、`x-frame-options` 6（全过，`EXIT=0`）、`secure-contexts` 13（全过，`EXIT=0`）、`subresource-integrity` 39（38）、`preload` 90（87）、`performance-timeline` 76（全过，`EXIT=0`）、`user-timing` 61（全过，`EXIT=0`）、`element-timing` 53（0）、`event-timing` 77（64）、`navigation-timing` 62（61）、`paint-timing` 59（57）、`largest-contentful-paint` 75（71）、`layout-instability` 83（6）、`longtask-timing` 22（0）、`scheduler` 118（0）、`requestidlecallback` 21（0）、`page-visibility` 11（全过，`EXIT=0`）、`page-lifecycle` 6（1）、`compat` 41（全过，`EXIT=0`）、`quirks` 55（全过，`EXIT=0`）、`imagebitmap-renderingcontext` 14（全过，`EXIT=0`）、`fullscreen` 102（全过，`EXIT=0`）、`picture-in-picture` 18（2）、`clipboard-apis` 62（全过，`EXIT=0`）、`notifications` 31（全过，`EXIT=0`）、`web-locks` 91（5）、`animation-worklet` 39（0）、`font-access` 12（4）、`screen-orientation` 15（13）、`screen-wake-lock` 19（全过，`EXIT=0`）、`credential-management` 16（全过，`EXIT=0`）、`webdriver` 699（251）、`webgl` 29（2）、`webcodecs` 364（5）、`webauthn` 56（47）、`battery-status` 17（1）、`beacon` 17（16）、`compression` 78（42）、`contenteditable` 6（全过，`EXIT=0`）、`document-policy` 10（0）、`encrypted-media` 100（0）、`fedcm` 82（79）、`file-system-access` 10（0）、`forced-colors-mode` 64（15）、`geolocation` 24（全过，`EXIT=0`）、`html-aam` 36（13）、`html-media-capture` 2（0）、`https-upgrades` 6（1）、`import-maps` 59（全过，`EXIT=0`）、`inert` 29（全过，`EXIT=0`）、`input-events` 35（13）、`keyboard-lock` 7（0）、`loading` 53（18）、`media-capabilities` 12（0）、`media-source` 99（1）、`mediacapture-streams` 60（44）、`netinfo` 3（0）、`network-error-logging` 12（0）、`orientation-event` 29（18）、`payment-request` 33（13）、`permissions-request` 2（全过，`EXIT=0`）、`permissions-revoke` 2（全过，`EXIT=0`）、`pointerlock` 20（7）、`presentation-api` 13（0）、`push-api` 18（2）、`screen-capture` 15（10）、`speech-api` 18（5）、`uievents` 75（全过，`EXIT=0`）、`web-share` 15（8）、`webhid` 6（1）、`webmidi` 1（0）、`webnn` 610（93）、`webrtc-extensions` 14（0）、`webrtc-stats` 11（2）、`webtransport` 151（0）、`webusb` 49（2）、`mediasession` 9（8）、`permissions` 19（全过，`EXIT=0`）、`savedata` 2（0）、`serial` 9（0）、`server-timing` 10（1）、`trust-tokens` 3（0）、`ua-client-hints` 4（0）、`urlpattern` 30（全过，`EXIT=0`）、`vibration` 4（1）、`viewport` 1（0）、`virtual-keyboard` 3（0）、`visual-viewport` 21（全过，`EXIT=0`）、`window-management` 5（4）、`xml` 33（18）；**WPT 累计 71598 测试、60071 as expected（83.9%）**；batch6 全部 23 个目录、batch7 全部 43 个目录、batch8 全部 61 个目录、batch9 全部 94 个目录跑完（batch9 新增 80 个目录 1787 测试 / 781 as expected，另 14 个 js-misc/dom 合集目录单独复跑 3836 / 3794；batch9 合计 5623 / 4575，81.4%）。
- `browse-graph`：`bg-cli bench` 查询 `p50=8.908ms / p95=10.317ms` PASS；重建 1921.1ms（空闲）；`near_duplicates` 9.4ms。
- 端到端：WSL2 与 Windows 原生两侧全部通过（见 §4 与 `servo-core/gate3/探针清单.md` §3、`human-shell/docs/gate3-探针清单.md`）。

### 未完成 / 外部阻塞（如实标注）

- **GitHub Actions 计费阻塞已解除**：四仓转公开（2026-12-30）后 CI 全部 success（`servo-core` linux-tests 52681125910 + b14-macos-servo-bridge 52681259183、`human-shell` linux-tests 52681130786 + macos-tests 52681134725、`browse-graph` linux-tests 52681139016 + macos-tests 52681143241）。公开前扫描确认工作区与历史无真实密钥/凭据（仅合成测试夹具），清理了 `fork/*.patch` 头部邮箱与 `gate0a` 文档里的本机路径/机型名；提交历史里的个人邮箱元数据保留（同一邮箱已存在于其他公开仓库），如需改写历史可再做。
- **WPT 未全量**：已跑 `dom/`（全量 865）、`html/` 主要目录（`rendering`/`syntax`/`webappapis`/`interaction`/`editing`/`semantics`/`canvas`/`browsers` + 10 个小目录，约 1.06 万测试）、`css/` 全量 86 目录（35148 测试、30925 as expected，88%）与 `js-misc` 12 个 JS API 目录（4995 测试、4647 as expected）；`html/` 少数未跑目录、`/storage/`、`infrastructure/` 以外其余顶层目录（如 `WebGL`、`WebGPU`、`svg`、`mathml`、`websockets`、`webrtc`、`service-workers` 等）未跑；`css/` 低通过率目录（`css-view-transitions`、`css-typed-om`、`css-highlight-api`、`css-anchor-position`、`css-contain`、`css-layout-api`、`motion`、`css-multicol` 等）为 Servo 未实现对应规范。
- **外网不可达站点**：`wikipedia.org`、`news.ycombinator.com` 本机网络 curl 15s 超时（记录为网络原因，非引擎问题）。
- 长期不做项：macOS 适配（2026-12-31 决定暂不适配）、验证码自动求解（按人机共驾协议转人工接管）、Storage Buckets API（Servo 上游未实现）。

### 复跑命令（摘要）

```bash
# 三仓单测（WSL2）
cd /root/g3/servo-core && cargo test --offline --workspace -j 4
cd /root/g3/human-shell && cargo test --offline --workspace -j 4
cd /root/g3/browse-graph && cargo test --offline --workspace -j 4 && ./target/debug/bg-cli --root /tmp/bg-bench-root bench
# WPT
servo-core/gate3/wpt-run.sh <日志名> <路径...>
# 端到端（WSL2）
cd /root/g3/servo-core/gate3/servo-bridge && python3 e2e_drive.py && python3 e2e_drive.py --multiprocess
```
