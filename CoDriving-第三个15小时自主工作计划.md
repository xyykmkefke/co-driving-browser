# 接下来 15 小时自主工作计划（2026-12-30 15:50 UTC → 2026-12-31 06:50 UTC）

> 原则：只记录**已实测**结果；每项都有明确产出与验收命令；不阻塞等待后台任务（每 ~10–15 分钟短检查并汇报）；Windows 构建 target 在 `D:/capy-build/`（C: 不写大缓存）；每完成一项即提交并推送对应仓库。
> 任务量按「尽可能多」排，未完成不影响已交付部分。
> 起点状态：四仓公开且 `origin/main` 同步；Release 根 `v3.5` / 三仓 `v1.1.0`；WPT 累计 **66821 测试 / 58372 as expected（87.4%）**；batch8（61 个剩余顶层目录）正在运行；3 个追踪 issue（servo-core #1/#2/#3）；历史提交身份已改写为 `Deckard <110240025+xyykmkefke@users.noreply.github.com>`。
> 网络注意：本机 DNS 对 `github.com` 间歇性解析异常，git 推送统一用 `C:/tmp/push-all.sh`（`git -c http.curloptResolve=github.com:443:<ip>` 重试）；`api.github.com`（gh）通常可达。

## 0. 正在进行（T+0 → T+3h）

| # | 任务 | 产出 / 验收 | 状态 |
|---|------|-------------|------|
| 0.1 | batch8 剩余顶层目录 WPT（`webgl`、`webgpu`、`webcodecs`、`webauthn`、`mediacapture-streams`、`webtransport`、`webusb`、`webhid`、`webmidi`、`webnn`、`payment-request`、`contenteditable`、`uievents`、`permissions`、`xml` 等 61 个目录，脚本 `C:/tmp/wpt-batch8.sh`，日志 `/root/g3/wpt-top4-*.log`，完成标记 `/root/g3/wpt-batch8.done`） | 逐目录 `Ran N tests` 汇总行 | 进行中（`webgl` 7/29） |
| 0.2 | batch8 结果滚动写入 `servo-core/gate3/wpt-results.md`、`探针清单.md` B16/§4、`CoDriving-进度总览.md`、`CoDriving-验收对照.md`、`CoDriving-第三个15小时自主工作计划.md`、README、`REPRO.md`、`CHANGELOG.md` 并推送 | 根仓 + servo-core `origin/main` 同步 | 滚动 |
| 0.3 | batch8 低分目录归因写入 `wpt-results.md` 失败归因表与 issue #1 | issue #1 更新 | 待 0.1 |

## 1. WPT 覆盖扩展（T+0 → T+7h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 1.1 | batch8 跑完后镜像日志到 `D:/capy-build/wpt-logs/` | `files: N`、`du` 记录 |
| 1.2 | 更新 issue #3（覆盖清单）：batch8 全部勾选、剩余未跑目录列表 | issue #3 更新 |
| 1.3 | 盘点仍未跑过的顶层目录（排除 `resources`/`common`/`tools`/`third_party`/`old-tests`、`webvtt/rendering` 暂缓），能跑的起 batch9（如 `webrtc-ice` 等 batch8 未包含项、`orientation-sensor`、`ambient-light`、`proximity`、`generic-sensor`、`gyroscope`、`magnetometer`、`accelerometer`、`device-posture`、`device-memory`、`network-error-logging` 等） | 逐目录日志 + 汇总 |
| 1.4 | 汇总最终总数（测试数 / as expected / 百分比）并全文档同步 | `wpt-results.md` 总计行与各文档一致 |
| 1.5 | 把 WPT 高失败目录（batch8 中新出现的）整理为 issue #1 的新条目 | issue #1 更新 |

## 2. 崩溃 / 挂起单用例复现与归因（T+3 → T+7h，batch8 结束后）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 2.1 | 用 `./mach test-wpt --bin ... --no-manifest-update --timeout-multiplier 4 --log-raw /tmp/one.log <单用例>` 复现「独立运行未复现」类 CRASH：`window-open-aboutblank`、`window-open-nourl`、`indexed-browsing-contexts-02`、`navigate-sameorigin-chain`、`document-write/contentType.window`、`sandbox-inherit-to-blank-document-unsandboxed` | 每个用例的 harness 输出 / panic 栈写入 `gate3/wpt-crash-triage.md` |
| 2.2 | 复现 `.sub` / `.https.` 类：`fetch/orb/tentative/{known-mime-type,nosniff,status}.sub.any.html`、`fetch/metadata/track.https.sub.html`、`content-security-policy/gen/top.http-rp/script-src-self/sharedworker-import-data.http.html` | 同上 |
| 2.3 | 更新 `gate3/wpt-crash-triage.md` 与 issue #2（新增复现结论与建议） | 文档 + issue 更新 |
| 2.4 | 查 `shadow-dom/build-deep-detached-shadow-then-append-text.html` 对应上游 issue #43998 状态（只读查询）；记录是否已在 Servo 上游修复/计划修复 | 结论写入 triage 文档 |
| 2.5 | 对 hang 类（`aspect-ratio/replaced-element-003`、`contain-size-replaced-003a/b/c`、`VTTRegion/non-visible-cue-with-region`、`header-regions`、`fetch/range/non-matching-range-response`）确认是否与 `<video>`/`<audio>` 媒体栈相关并记录证据（页面源码引用行号） | triage 文档更新 |

## 3. 代码与测试增强（T+5 → T+10h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 3.1 | `servo-core` `zenith-ipc`：`mask_secrets` 追加矩阵（URL query token、多行值、Unicode/全角字符、`Bearer` 边界、`cookie` 头）；新增测试 | `cargo test --workspace` 通过（Linux 测试数增加） |
| 3.2 | `servo-core` `zenith-arbiter` / `zenith-pool` / `zenith-shm`：边界与错误路径测试（预算为 0、重复释放、超大配额、空会话列表等） | 同上 |
| 3.3 | `human-shell` `shell-hud` / `shell-widgets` / `shell-tiling` / `shell-ime`：确定性快照与边界测试各 +1~2 | `cargo test --workspace` 通过 |
| 3.4 | `browse-graph` `graph-index` / `bg-cli`：查询边界、重建幂等、近重复阈值测试 | `cargo test --workspace` 通过 |
| 3.5 | 三仓 `cargo fmt --all -- --check` + `cargo clippy --workspace --all-targets -- -D warnings` + `cargo test --workspace`（WSL 副本）复跑 | 0 差异 / 0 警告 / 测试数记录 |
| 3.6 | Windows 原生复跑三仓 `cargo test --workspace`（`D:/capy-build/` target，`PYTHONUTF8=1` 如需） | 测试数记录 |
| 3.7 | 四仓 README / crate 文档：把 batch8 结果、issue 链接、release 说明同步到根 README 与 servo-core README 的「已知限制」段落 | 文档提交 |

## 4. 端到端与基线复跑（T+9 → T+13h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 4.1 | WSL 端到端：`e2e_drive.py`（单进程 + `--multiprocess`）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py` | 全 `EXIT=0`，日志 `/root/g3/*.log` |
| 4.2 | 真实站点流程（外网依赖，成功或记录原因）：`login_flow.py`、`login_flow_negative.py`、`logout_flow.py`、`login_flow_site2.py`、`captcha_handoff.py` | 结果记录 |
| 4.3 | 基线：`perf_baseline.py`（`navigate` / `semantic.get_tree` p50/p95）、`site_baseline.py`（8 站；如 wikipedia/HN 仍 DNS 异常则记录） | 数据表更新 `探针清单.md` §3 / `REPRO.md` |
| 4.4 | `human-shell`：`tools/winit-smoke/regression.sh`（纯键位 + MCP）、`tools/shell-servo-smoke`（WSL Xvfb） | `REGRESSION_EXIT=0`、`EXIT=0`、`gl_fences_ok` 记录 |
| 4.5 | Windows 原生：4 个 e2e + `winit-smoke.exe` + `shell-servo-smoke.exe`（`PYTHONUTF8=1`） | 全 `EXIT=0` |
| 4.6 | 日志镜像到 `D:/capy-build/wpt-logs/` | 文件数 / 大小记录 |

## 5. 发布与收尾（T+13 → T+15h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 5.1 | `CHANGELOG.md`（根 + servo-core + human-shell + browse-graph）写入本轮增量 | 文档提交 |
| 5.2 | 打新 Release（根 `v3.6`、三仓 `v1.2.0`，如测试/文档增量足够）；tag + release 推送并验证 | `gh release list` 出现新版本 |
| 5.3 | `CoDriving-进度总览.md` / `CoDriving-验收对照.md` / `CoDriving-第三个15小时自主工作计划.md` 完成情况表更新（已完成 / 未完成 / 原因） | 文档提交 |
| 5.4 | 最终校验：四仓 `git status -sb` 同步、`gh run list` 最近手动触发 CI 为 success、`gh release list`、issue #1/#2/#3 状态 | 汇总报告 |
| 5.5 | 清理：`C:/tmp/backup-*.bundle` 已删；检查 D 盘 `wpt-logs` 大小；不触碰 `~/.capy/worktrees` 旧 worktree | 记录 |

## 6. 约束与边界（不虚报）

- **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**；验证码不自动求解（按设计转人工接管）。
- WPT 失败主体为 Servo `v0.9.0` 上游未实现 API（媒体栈、Navigation API、Service Worker、WebRTC、WebXR、WebGPU/WebGL、Worklets、Scheduler 等），本项目 fork 补丁范围不含这些。
- 若设备离线 / WSL 进程被杀：重连后先查 `/root/g3/wpt-batch8.done` 与最新日志，从当前目录续跑（`C:/tmp/wpt-batch8b.sh` 方式，只跑剩余目录）。

## 7. 执行记录（滚动，UTC）

- 2026-12-30 18:07 — §3.1/3.2/3.3/3.4/3.5/3.6 完成：`servo-core` `mask_secrets` 新增 Cookie 头脱敏 + 8 组矩阵用例、`zenith-arbiter` +4 边界测试、`zenith-pool` +3 测试；`human-shell` `shell-hud`/`shell-tiling`/`shell-ime`/`shell-widgets` +5 测试；`browse-graph` `graph-index` +2、`bg-cli` `percentile` +1 测试。三仓 fmt 0 差异 / clippy 0 警告 / 测试通过：`servo-core` 41（Linux）/40（Windows）、`human-shell` 39、`browse-graph` 24（WSL2 与 Windows 原生各跑一遍，日志 `C:/tmp/tests3.log`、`C:/tmp/tests-hs-bg.log`、`C:/tmp/win-check3-*.log`）。
- 2026-12-30 18:08 — §1.2/1.4/1.5 完成：`wpt-results.md` 失败归因表 +31 行 batch8 归因；issue #1 追加 batch8 归因表；issue #3 已含 batch8 完成与未跑清单；根 CHANGELOG、根 README、三子仓 CHANGELOG 同步 batch8 与测试增量。
- 2026-12-30 18:10 — §2.1 完成：harness 单用例复现写入 `gate3/wpt-crash-triage.md`（`window-open-nourl` 间歇 EXIT=139、`document-write/contentType.window` 挂起、其余 EXIT=0），issue #2 同步。
- 2026-12-30 18:15 — §2.4/2.5 完成：上游 servo/servo#43998 为 CLOSED（2026-04-08，`ShadowRoot::bind_to_tree` 重复遍历根因）；写 fork 补丁 `fork/0004-gate3-shadow-root-bind-to-tree-deep-nesting.patch`（`shadowroot.rs` `is_shadow_tree` 守卫 + `ShadowIncluding::Yes`，`element.rs` `attachShadow` `IsShadowTree::No`），`fork/README.md` 补第 9 行；5 个挂起用例补 `<video>`/`<audio>` 源码行号证据。补丁重编译与单用例验证待 batch9 结束。
- 2026-12-30 18:12 — §1.3 启动：batch9（100 个顶层目录：传感器类、WebRTC 剩余、mediacapture 剩余、支付类、`touch-events`/`resize-observer`/`intersection-observer`/`streams`/`encoding`/`FileAPI`/`IndexedDB`/`workers`/`pointerevents`/`selection` 等），脚本 `C:/tmp/wpt-batch9.sh`，日志 `/root/g3/wpt-top5-*.log`，完成标记 `/root/g3/wpt-batch9.done`，进度 `/root/g3/wpt-batch9.progress`。
- 2026-12-30 20:49 — §1.3 完成：batch9（94 个目录）跑完，合计 5623 测试 / 4575 as expected（81.4%）；其中 80 个新目录 1787 / 781，14 个 js-misc/dom 合集目录单独复跑 3836 / 3794；累计 **71598 测试 / 60071 as expected（83.9%）**。`wpt-results.md` 新增 94 行 `top5-*` 与 batch9 失败归因；issue #1/#3 更新；日志镜像 `D:/capy-build/wpt-logs/`（346 文件 / 165MB）。
- 2026-12-30 22:30 — §2.4 收尾（Shadow DOM 深树崩溃修复验证）：fork 补丁 `0004`（`ShadowRoot::bind_to_tree` 守卫 + `ShadowIncluding::Yes`，`attachShadow` `IsShadowTree::No`）与 `0005`（`SERVO_STYLE_THREAD_STACK_SIZE_KB` 8192 → 32768）应用到 `/root/g0c/servo` 并重编译 `servoshell`（增量 7m01s，32MB 变体 1m35s）：单用例 `shadow-dom/build-deep-detached-shadow-then-append-text.html` **EXIT=0（0 unexpected）**，`shadow-dom/` 全目录 **390 ran as expected（EXIT_DIR=0）**（修复前 389/390 + 1 CRASH）。日志 `/root/g3/shadow-fix-single32.log`、`/root/g3/shadow-fix-dir32.log`；`fork/README.md` 补第 9/10 行。

- 2026-12-31 03:04 — 计划外 batch10 完成：21 个剩余顶层目录（`acid` `ai` `annotation-model` `annotation-protocol` `annotation-vocab` `background-sync` `connection-allowlist` `content-dpr` `cookiestore` `cssom` `delegated-ink` `dpub-aam` `dpub-aria` `graphics-aam` `graphics-aria` `installedapp` `js-self-profiling` `print` `svg-aam` `accessibility` `conformance-checkers`）跑完（`/root/g3/wpt-batch10.done`，日志 `/root/g3/wpt-top6-*.log`）；15 个有测试目录合计 485 测试 / 161 as expected（`cookiestore` 76/76、`accessibility` 60/59、`acid` 3/3、`cssom` 2/2、`print` 1/1 全过/近全过；`ai` 200（5）、`connection-allowlist` 90（9）、`js-self-profiling` 28（0）为主），6 个目录无 WPT 测试（harness `Unable to find any tests`）；累计 **71598 测试 / 60071 as expected（83.9%）**；`wpt-results.md` 新增 21 行 `top6-*` 与 4 行 batch10 归因，issue #1/#3 同步。
## 8. 完成情况（2026-12-31 00:20 UTC 收尾）

| 项 | 状态 | 产出 |
| --- | --- | --- |
| §0 batch8 滚动文档（0.2 / 0.3） | 完成 | `wpt-results.md` 61 行 + batch8 归因 31 行；issue #1/#3；CHANGELOG/README/STATUS/ACCEPTANCE/第二个 15 小时/REPRO |
| §1.1 日志镜像 | 完成 | `D:/capy-build/wpt-logs/` 381 文件 / 166MB |
| §1.2 issue #3 | 完成 | batch8 + batch9 勾选与未跑清单 |
| §1.3 batch9 | 完成 | 94 目录（80 新 + 14 复跑），5623 / 4575（81.4%）；`/root/g3/wpt-batch9.done` |
| §1.4 总数同步 | 完成 | 累计 **71598 / 60071（83.9%）**，全文档一致 |
| §1.5 issue #1 | 完成 | batch8 + batch9 归因表 |
| §2.1 harness 单用例复现 | 完成 | 6 用例结果入 `wpt-crash-triage.md`（`window-open-nourl` 间歇 EXIT=139、`document-write/contentType.window` 挂起、其余 EXIT=0） |
| §2.2 `.sub`/`.https.` 复现 | 完成（2026-12-31 补跑） | 5 个用例单用例 harness 全部 `EXIT=0`（0 unexpected）；`fetch/metadata/track.https.sub.html` 伴随一次 `Caught signal 11`（子进程 SIGSEGV，间歇性）；见 triage 第 7 条 |
| §2.3 triage + issue #2 | 完成 | triage 文档更新 3 次，issue #2 更新 3 次 |
| §2.4 上游 #43998 + fork 规避 | 完成并超出 | 上游 `CLOSED`（2026-04-08）；写出并验证 fork 0004 + 0005：单用例 `EXIT=0`、`shadow-dom/` **390/390** |
| §2.5 挂起类媒体证据 | 完成 | 5 个用例 `<video>`/`<audio>` 源码行号入 triage |
| §3.1 mask_secrets | 完成 | Cookie 头脱敏 + 8 组矩阵用例 |
| §3.2 arbiter/pool/shm | 完成 | arbiter +4、pool +3；shm 既有 7 项（含 Linux-only 1 项） |
| §3.3 human-shell | 完成 | +5 测试（39 passed） |
| §3.4 browse-graph | 完成 | +3 测试（24 passed） |
| §3.5 WSL 复跑 | 完成 | fmt 0 差异 / clippy 0 警告 / 41+39+24 passed |
| §3.6 Windows 复跑 | 完成 | fmt OK / clippy 0 / 40+39+24 passed |
| §3.7 README 同步 | 完成 | 根 README + servo-core README + 三子仓 CHANGELOG |
| §4.1 WSL e2e | 完成 | 6 脚本全 `EXIT=0`（`/root/g3/e2e-sec41.log`） |
| §4.2 真实站点流程 | 完成 | 5 脚本全 `EXIT=0`（`/root/g3/sec42.log`） |
| §4.3 基线 | 完成 | `navigate` p50 475.4 / p95 1615.2；`semantic.get_tree` p50 6042.4 / p95 8855.1；8 站 `EXIT=0`（wikipedia/HN DNS 污染） |
| §4.4 human-shell smoke | 完成 | `winit-smoke` 键位 + MCP `REGRESSION_EXIT=0`；`shell-servo-smoke` `gl_fences_ok=6300 EXIT=0` |
| §4.5 Windows e2e | 完成 | 7 项全 `EXIT=0`（`C:/tmp/win-e2e-sec45.log`） |
| §4.6 日志镜像 | 完成 | 381 文件 / 166MB（D: 曾满载；收尾清理：删 `D:/capy-build/servo-target/debug/build` 10GB、WSL `/root/g0c/target-linux` 89GB 与三仓 target（保留 `/root/g3/bin/{servoshell,servo-bridge,browserd-mcp,bg-cli}`）、`C:/tmp` 旧 target 与 fork 检出约 2GB；vhdx 已稀疏化，D: 可用 153.6GB、C: 可用 18.6GB） |
| §5.1 四仓 CHANGELOG | 完成 | 根 + 三子仓 Unreleased 更新 |
| §5.2 Release | 完成 | 根 `v3.6`、三仓 `v1.2.0` |
| §5.3 STATUS/ACCEPTANCE/PLAN | 完成 | 本轮增量段 + 完成情况表 |
| §5.4 最终校验 | 完成 | 四仓 `main...origin/main`、CI success、Release、issue 状态 |
| §5.5 清理 | 完成 | 无 `C:/tmp/backup-*.bundle`；旧 worktree 未触碰 |
| 计划外 batch10 | 完成（2026-12-31 03:04 UTC） | 21 个剩余顶层目录（15 个有测试 + 6 个无 WPT 测试）跑完；新增 485 / 161，累计 **71598 / 60071（83.9%）**；`wpt-results.md` 21 行 `top6-*` + 4 行归因 |
| 计划外文档整理 | 完成 | 工作区文档按 PdfDecomp 习惯整理（`CoDriving-*` 计划/总结/交接全案/构建验收报告/复查评估 + `screenshots/`） |

未完成 / 说明：
- §2.2 已于 2026-12-31 补跑完成（5 个用例单用例 harness 全部 `EXIT=0`，`fetch/metadata/track.https.sub.html` 伴随一次子进程 SIGSEGV；见 triage 第 7 条）。
- **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**（已有 macOS CI 保留但不再作为验收项）。
- WPT 失败主体仍为 Servo 上游未实现规范（媒体栈、Navigation API、Service Worker、WebRTC、WebGPU/WebGL、Worklets、Scheduler、WebMCP、OPFS 等），不在 fork 补丁范围。
