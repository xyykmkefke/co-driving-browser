# 个人人机共驾浏览器集群 · 构建验收报告

> 视角：交付验收——交付了什么、怎么构建、怎么验、证据在哪、哪些没验。
> 详细判据映射见 [`CoDriving-验收对照.md`](CoDriving-验收对照.md)；状态总览见 [`CoDriving-进度总览.md`](CoDriving-进度总览.md)；总入口见 [`CoDriving-交接全案-v3.6.md`](CoDriving-交接全案-v3.6.md)。
> 规则：只记录**已实测**结果；未验证项明确标注「未验证 / 待对应平台」。
> 最近更新：2027-01-01（根 `v3.7.8` / `human-shell` `v1.3.8` / `servo-core` `2b3cf76` / `browse-graph` `196b268`）；第十一轮增量见 §8.5。

## 目录

- [1. 交付概览](#1-交付概览)
- [2. 仓库与版本](#2-仓库与版本)
- [3. 自动化验收结果](#3-自动化验收结果)
- [4. 逐条验收清单](#4-逐条验收清单)
- [5. 截图证据](#5-截图证据)
- [6. 已知取舍与边界](#6-已知取舍与边界)
- [7. 复现命令](#7-复现命令)
- [8. 每轮增量验收](#8-每轮增量验收)

---

## 1. 交付概览

| 项 | 内容 |
| --- | --- |
| 项目 | 个人人机共驾浏览器集群（Human-AI Co-Driving Browser） |
| 版本 | 根 `v3.7.8`；`human-shell` `v1.3.8`；`servo-core` `2b3cf76`（`v1.3.0` 之上 2 个修复/文档提交）；`browse-graph` `v1.3.0`（`196b268`）（2027-01-01） |
| 依据 | 立项总书 v3.4（个人非商业），[`00-总书/`](00-总书/) |
| 交付形态 | 四个公开 GitHub 仓库（根 + 三子仓）+ 总书 + 审校报告 + 验收对照 + 探针清单 + 复现命令 + Release |
| 验收结论 | Gate 0a/0b/0c、Gate 1、Gate 2 第 2 项、Gate 3 三侧（`servo-core` B1–B18、`human-shell` D1–D14、`browse-graph` T1–T8）**通过**；Gate 2 第 1 项（`human-shell`）**本机可验证部分通过**（S1–S7、S9、S8 Linux `fcitx5`/`ibus` 通过）；**macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**；验收口径内无缺口 |
| 验证环境 | Windows x86_64 原生 + WSL2 Ubuntu 24.04（Xvfb + llvmpipe 软件 GL）+ GitHub Actions（Linux / macOS runners） |
| 最小端到端 | 真实 Servo 语义树 → `servo-core/tools/emit_spool.py` → Spool → 真 `bg-cli ingest` → `ledger.jsonl` + CAS + FTS5 → `bg-cli search 语义树` 命中（2026-12-28 跑通，每轮端到端复跑再验） |

## 2. 仓库与版本

| 仓库 | 角色 | 版本 / tag | 最近 CI |
| --- | --- | --- | --- |
| [`co-driving-browser`](https://github.com/xyykmkefke/co-driving-browser) | 根：总书、进度、验收、计划/总结/交接/报告 | `v3.4` … `v3.7.1` / `v3.7.2`–`v3.7.7` / `v3.7.8` | 文档仓（无 CI） |
| [`servo-core`](https://github.com/xyykmkefke/servo-core) | 项目一：浏览器内核与控制总线（Servo v0.9.0 fork + 16 补丁） | `v1.0.0` / `v1.1.0` / `v1.2.0` / `v1.3.0`（`18a9d8b`）+ `main` `2b3cf76`（修复 `ec1e362`） | `linux-tests`/`windows-tests`/`audit`/`coverage` success；`release`（`v1.3.0`）三平台构建并上传 Release 资产；`wpt-smoke` / `b14-macos-servo-bridge` success |
| [`human-shell`](https://github.com/xyykmkefke/human-shell) | 项目二：零拷贝原生桌面工作台与宿主外壳 | `v1.0.0` … `v1.3.1`（`f70edca`）/ `v1.3.2`–`v1.3.7` / `v1.3.8`（`091e768`） | `linux-tests`/`windows-tests`/`audit`/`coverage` success；`release`（`v1.3.0`）Windows 构建 `winit-smoke.exe` 并上传 Release 资产；`release`（`v1.3.1`，run 52947979038）success 上传 `human-shell-x86_64-pc-windows-msvc.zip`，另上传 `shell-launch.exe`（188207616 B，下载 HTTP 206 `MZ` 验证） |
| [`browse-graph`](https://github.com/xyykmkefke/browse-graph) | 项目三：本地因果浏览图谱与记忆引擎 | `v1.0.0` / `v1.1.0` / `v1.2.0` / `v1.3.0`（`196b268`） | `linux-tests`/`windows-tests`/`audit`/`coverage` success；`release`（`v1.3.0`）三平台构建 `bg-cli`/`browse-graphd` 并上传 Release 资产 |

- 四仓均 **PUBLIC**、`main` 唯一分支、`main...origin/main` 同步；历史提交身份为 `Deckard <110240025+xyykmkefke@users.noreply.github.com>`。
- 标准文件（根仓 `co-driving-browser/`）：`README.md`、`CHANGELOG.md`、`LICENSE`（MIT；Servo 派生按 MPL-2.0）、`NOTICE`、`CONTRIBUTING.md`、`SECURITY.md`、`.github/ISSUE_TEMPLATE/`、`.github/PULL_REQUEST_TEMPLATE.md`、`docs/ARCHITECTURE.md`；工作区级文档 `CoDriving-*.md` 与 `screenshots/` 位于工作区根（见 [`CoDriving-交接全案-v3.6.md`](CoDriving-交接全案-v3.6.md) 附录 A）。
- Release notes 存档：`C:/tmp/rel-root-36.md`、`rel-servo-120.md`、`rel-hs-120.md`、`rel-bg-120.md`、`rel-root-37.md`、`rel-hs-130.md`、`rel-root-371.md`、`rel-hs-131.md`。

## 3. 自动化验收结果

### 3.1 单元 / 集成测试（2026-12-31 最终数字）

| 仓库 | Windows 原生 | Linux（WSL2，2027-01-01 复跑） | fmt / clippy |
| --- | --- | --- | --- |
| `servo-core` | 41 passed / 0 failed | **42 passed / 0 failed**（`zenith-shm` 1 项 `cfg(target_os = "linux")`；新增 `audit_replay_and_history_stay_bounded`） | `cargo fmt --all -- --check` 0 差异；`cargo clippy --workspace --all-targets -- -D warnings` 0 警告 |
| `human-shell` | 40 passed / 0 failed | **40 passed / 0 failed** | 同上 |
| `browse-graph` | 24 passed / 0 failed | **24 passed / 0 failed** | 同上 |
| `shell-launch`（独立 workspace，`tools/shell-launch`） | —（Windows 仅冒烟） | **8 passed / 0 failed**（`cargo test --bin shell-launch`，CI `shell-launch-ci` 亦跑） | `cargo fmt --manifest-path tools/shell-launch/Cargo.toml -- --check` 0 差异 |

覆盖：`servo-core`（`browserd-mcp` gate3 10、`chaos-suite` 1、`zenith-arbiter` 15、`zenith-ipc` gate1 6 + `mask_secrets` 矩阵、`zenith-pool` 6、`zenith-shm` 7）、`human-shell`（`shell-app` 6、`shell-compositor` 3、`shell-hud` 9、`shell-ime` 6、`shell-tiling` 9、`shell-widgets` 6）、`browse-graph`（`graph-cas` 3、`graph-dag` 3、`graph-index` 10、`graph-ingest` chaos 5、`graph-ledger` 1、`graph-mcp` 3、`bg-cli` 2）。

日志：`C:/tmp/tests3.log`、`C:/tmp/tests-hs-bg.log`、`C:/tmp/win-check3-*.log`。

### 3.2 WPT（真实 `servoshell`，`--processes 4 --timeout-multiplier 4`）

- **累计 71655 测试 / 60078 as expected（83.8%）**，所有顶层目录已跑完（batch11 收尾：剩余 16 个顶层目录 57 / 7，无 CRASH/TIMEOUT），逐目录表 + 失败归因：`servo-core/gate3/wpt-results.md`。专项复测：`WebCryptoAPI/` 全目录 **340/340 as expected**（226.4 s）、`trusted-types/` 250/249、`shadow-dom/` 390/390。
- batch8（61 个顶层目录）+ batch9（94 个目录：80 新 + 14 个 js-misc/dom 合集复跑，5623 / 4575，81.4%）+ batch10（21 个剩余顶层目录：15 个有测试 + 6 个无 WPT 测试，新增 485 / 161）全部跑完；batch6（23 目录）、batch7（43 目录）此前完成；`css/` 全量 86 目录 35148 / 30925（88%）。
- **Shadow DOM 深树崩溃修复**：fork `0004` + `0005` 后 `shadow-dom/` **390/390 as expected**（原 389/390 + 1 CRASH），单用例 `shadow-dom/build-deep-detached-shadow-then-append-text.html` `EXIT=0`（日志 `/root/g3/shadow-fix-single32.log`、`/root/g3/shadow-fix-dir32.log`）。
- 崩溃归因：212 条 CRASH 去重分类（媒体栈 181 + 其余 31），11 个单用例 harness 复现（§2.1 6 个 + §2.2 5 个）写入 `servo-core/gate3/wpt-crash-triage.md`；上游 servo/servo#43998 已 `CLOSED`（2026-04-08）。
- 日志镜像：`D:/capy-build/wpt-logs/`（381 文件 / 166MB）。
- batch10 结果：`cookiestore` 76/76、`accessibility` 60/59、`acid` 3/3、`cssom` 2/2、`print` 1/1 全过/近全过；`ai` 200（5，内置 AI API 未定义）、`connection-allowlist` 90（9，Service Worker/WebRTC 未实现）、`js-self-profiling` 28（0，`Profiler` 未定义）、`svg-aam` 7（2）、`content-dpr` 6（1）、`delegated-ink` 5（3）、`background-sync` 3（0）、`installedapp` 2（0）、`dpub-aam` 1（0）、`graphics-aria` 1（0）；6 个目录无 WPT 测试（`annotation-model`/`annotation-protocol`/`annotation-vocab`/`dpub-aria`/`graphics-aam`/`conformance-checkers`）。

### 3.3 端到端（2026-12-31 复跑，最终代码 + fork 0004/0005 重编译的 `servoshell`/`servo-bridge`）

| 侧 | 项目 | 结果 |
| --- | --- | --- |
| WSL2 | `e2e_drive.py`（单进程 + `--multiprocess`）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py` | 6 脚本全 `EXIT=0`（`/root/g3/e2e-sec41.log`） |
| WSL2 | 真实站点 `login_flow.py`、`login_flow_negative.py`、`logout_flow.py`、`login_flow_site2.py`、`captcha_handoff.py` | 5 脚本全 `EXIT=0`（`/root/g3/sec42.log`） |
| WSL2 | `perf_baseline.py` | `navigate` p50 **475.4ms** / p95 **1615.2ms**；`semantic.get_tree` p50 **6042.4ms** / p95 **8855.1ms**（5 站 × 3 次，`EXIT_PERF=0`） |
| WSL2 | `site_baseline.py` | 8 站 `EXIT=0`（docs.rs/baidu/bing/example/MDN/demo.guru99 真实内容；wikipedia/HN 因本机 DNS 污染 `Error loading page`） |
| WSL2 | `human-shell/tools/winit-smoke/regression.sh` | 纯键位 + MCP 均 `REGRESSION_EXIT=0`（`PASS: handoff.release released=true`） |
| WSL2 | `human-shell/tools/shell-servo-smoke`（Xvfb） | `gl_fences_ok=6300 composite_red=119377 EXIT=0`（`/root/g3/sec4b.log`） |
| Windows 原生 | `e2e_drive.py`（单/多进程）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`winit-smoke.exe`、`shell-servo-smoke.exe` | 7 项全 `EXIT=0`（`C:/tmp/win-e2e-sec45.log`，runner `C:/tmp/win-e2e-sec45.py`） |

### 3.4 混沌 / 性能 / 安全

- `chaos-suite` 5/5 PASS（SHM 违约、强杀轮换 + `GAP_MARKER`、高内存冷驱逐与背压、`lease.preempt` 幂等、Spool CRC 门控与 ack 水位）。
- `browse-graph`：`bg-cli bench` 查询 `p50 8.908ms / p95 10.317ms` PASS；`rebuild()` 批处理写后 2960.5ms → 2399.7ms（约 −19%，空闲复测 1921.1ms）；`near_duplicates` 9.4ms。
- 脱敏：`mask_secrets` Cookie 头脱敏 + 8 组矩阵用例；端到端 Spool 明文密码 0 命中。

### 3.5 CI

最近一次全 success：`servo-core` `linux-tests`@`5014e89`、`human-shell` `macos-tests`/`linux-tests`@`5760a6a`、`browse-graph` `macos-tests`/`linux-tests`@`044424a`；三仓 Linux CI 含 `cargo fmt --check` 与 `cargo clippy -- -D warnings`。

2026-12-31 补齐：三仓 `windows-tests.yml`（Windows `cargo test --workspace --locked`）与 `audit.yml`（`cargo audit`，push/PR 依赖变更 + 每日 cron）首次运行均 success；`servo-core` 新增 `wpt-smoke.yml`（每日 18:00 UTC：克隆 v0.9.0 + fork 补丁 → 构建 `servoshell`（debuginfo off）→ 跑 `shadow-dom/` + `dom/collections/` + `dom/abort/` + `dom/traversal/`）首次运行 **success**（run 52893756222，17m13s，`Ran 434 tests … 434 ran as expected`）；`b14-macos-servo-bridge.yml` 补丁链加入 fork `0004`/`0005` 后 run 52893703794 **success**（11m29s）。

## 4. 逐条验收清单

| 门禁 | 判据范围 | 状态 | 证据位置 |
| --- | --- | --- | --- |
| Gate 0a | A0–A1、P1–P8（无窗口缓存驻留、WebRender 计数） | ✔ 通过 | `servo-core/gate0a/探针清单.md` |
| Gate 0b | B0–B4（0px 几何等价、DisplayList 截断归零、SHM 违约写槽 0 panic） | ✔ 通过 | `servo-core/gate0b/探针清单.md` |
| Gate 0c | C0–C4（Linux seccomp-bpf + userns、macOS Seatbelt、250ms 热轮换） | ✔ 通过 | `servo-core/gate0c/探针清单.md` |
| Gate 1 | G1–G5（ACL 矩阵、写三元组/幂等/lease、`SetTrustedInputValue`、脱敏、Spool） | ✔ 通过 | `servo-core/gate1/探针清单.md` |
| Gate 2 第 2 项 | H1–H6（双模分词、10k 节点 p50 9.184ms / p95 10.549ms、只读 MCP、域 ACL、防注入、删库重建 `missing_cas=0`） | ✔ 通过 | `browse-graph/docs/gate2-探针清单.md` |
| Gate 2 第 1 项 | S1–S9（三段式坐标、平铺、IME 状态机、页内查找、`<select>`、帧调度器、Keychain 绑定、输入法矩阵、`RenderingContext` 接线 + GL Fence + 4 窗格 GPU 合成） | ◑ 本机可验证部分通过（S1–S7、S9、S8 Linux `fcitx5`/`ibus`） | `human-shell/docs/gate2-探针清单.md` |
| Gate 3 `servo-core` | B1–B18（控制面 ACL/幂等/审计/脱敏/仲裁/SHM/池/混沌/真实 Servo 驱动/真实站点流程/WPT 子集/基线） | ✔ 通过 | `servo-core/gate3/探针清单.md` |
| Gate 3 `human-shell` | D1–D14（Handoff Dock、Split & Delegate、租约感知冷驱逐、命令面板、平铺键位、工作区持久化、合成面预算与 GPU Fence、真实窗口联调） | ☑ 通过（本机可验证部分） | `human-shell/docs/gate3-探针清单.md` |
| Gate 3 `browse-graph` | T1–T8（simhash 近重复、`browse-graphd`、Spool 混沌回归、`GAP_MARKER`、幂等重放、开放格式导出、完整性校验、只读聚合工具） | ✔ 通过 | `browse-graph/docs/gate3-探针清单.md` |

**未验证 / 不在范围**：macOS 原生拼音（macOS 已搁置）；验证码自动求解（不做，转人工接管）；Storage Buckets API（Servo 上游未实现）；WPT 剩余失败（上游未实现 API 与媒体栈；所有顶层目录已跑完，累计 71655 / 60078）；`webvtt/rendering` 暂缓；`shell-launch` 行覆盖仅单测口径（8.6%，505/5887）。

## 5. 截图证据

| 文件 | 内容 | 来源 |
| --- | --- | --- |
| [`screenshots/01-key-screenshot-e2e-real-page.png`](screenshots/01-key-screenshot-e2e-real-page.png) | 真实 Servo `WebView` 渲染的页面经 `session.screenshot` 回读（800×600 PNG base64，`non_blank_pixels=479481/480000`）：输入框 + `Go` 按钮 + `keydown:a+ctrl` 文本 | `servo-core/gate3/servo-bridge/key_screenshot_e2e.py`（日志 `/root/g3/key-e2e/screenshot.png`） |
| [`screenshots/02-gate0c-shm-double-buffer-out3.png`](screenshots/02-gate0c-shm-double-buffer-out3.png) | Gate 0c C1b 沙箱内容进程经 SHM 双缓冲槽输出的帧（`Hello C1b` / `hello sandbox`） | `servo-core/gate0c/c1b/out3.png` |

> 说明：本项目为无头/软件 GL 验证环境（WSL2 Xvfb + llvmpipe、Windows WGL 离屏），没有桌面 GUI 截图流水线；4 窗格 GPU 合成 pass 的证据是像素回读数值（`composite_red=119377 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`gl_fences_ok=6300`），不是图片。

## 6. 已知取舍与边界

- **不设预算、不设工期、不设人力**（总书 6.1）：只回答值不值得做、能不能证伪、失败怎么退；每轮按「尽可能多」排任务，未完成不影响已交付部分。
- **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**；已有 macOS CI workflow 保留但不再作为验收项。
- **验证码不自动求解**：按人机共驾协议挂起 `Handoff-Suspended`（`-32005`）→ 人类 `handoff.release` 接管。
- **WPT 失败属上游**：媒体栈、Navigation API、Service Worker、WebRTC、WebXR、Web Animations、WebGPU/WebGL、Worklets、Scheduler、WebMCP、OPFS 等为 Servo v0.9.0 未实现规范（`WebCryptoAPI` 已排除：当前构建 340/340）；fork 保留 16 个最小补丁（`servo-core/fork/README.md`）。
- **外网依赖**：`wikipedia.org`、`news.ycombinator.com` 本机 DNS 污染/网络不可达，`site_baseline.py` 如实记录 `Error loading page`。
- **无头环境**：Windows 原生 WGL 离屏与 WSL2 Xvfb 软件 GL 可验证合成/栅格/输入注入；真实物理显示器交互未在本机验证。

## 7. 复现命令

```bash
# ── 三仓单元/集成测试（WSL2）
export PATH="$HOME/.cargo/bin:$PATH"
cd /root/g3/servo-core  && cargo test --offline --workspace -j 4 && cargo fmt --all -- --check
cd /root/g3/human-shell && cargo test --offline --workspace -j 4
cd /root/g3/browse-graph && cargo test --offline --workspace -j 4
# Windows 原生：PYTHONUTF8=1；target 在 D:/capy-build/

# ── 真实 Servo 端到端（WSL2）
cd /root/g3/servo-core/gate3/servo-bridge
python3 e2e_drive.py && python3 e2e_drive.py --multiprocess
python3 key_screenshot_e2e.py && python3 interaction_e2e.py && python3 form_controls_e2e.py
python3 real_worker_e2e.py && python3 login_flow.py && python3 login_flow_negative.py
python3 logout_flow.py && python3 login_flow_site2.py && python3 captcha_handoff.py
python3 perf_baseline.py && python3 site_baseline.py

# ── human-shell 壳层
bash /root/g3/human-shell/tools/winit-smoke/regression.sh
/root/g3/human-shell/tools/shell-servo-smoke

# ── WPT（真实 servoshell）
cd /root/g0c/servo
./mach test-wpt --bin /root/g3/bin/servoshell --no-manifest-update \
  --processes 4 --timeout-multiplier 4 <dir>/
# 或：servo-core/gate3/wpt-run.sh <日志名> <路径...>

# ── 混沌
/root/g3/servo-core/target/debug/chaos-suite

# ── 推送（DNS 污染环境）
bash C:/tmp/push-all.sh
```

完整证据索引：`servo-core/gate3/REPRO.md`。

## 8. 每轮增量验收

### 8.1 第一个 15 小时（2026-12-29，根 `v3.4` / 三子仓 `v1.0.0`）

- 验收项：B18 真实站点 5 流程（登录/负向/登出/第二站点/验证码接管）全 `EXIT=0`；`key`/`press`/`screenshot`/`click_at`/`hover`/`wheel`/`back`/`forward`/`reload`/`type_keys`/`scroll_by`/`select` 三平台验证；`human-shell` S8 Linux `fcitx5` + `ibus` 通过；`winit-smoke/regression.sh` `REGRESSION_EXIT=0`；`chaos-suite` 5/5 PASS；三仓 CI（Linux + macOS）与 fmt/clippy 门禁。
- 测试数字：`servo-core` 33（Win）/ 34（Linux）、`human-shell` 32、`browse-graph` 21 passed。
- 详情：[`CoDriving-第一个15小时自主工作总结.md`](CoDriving-第一个15小时自主工作总结.md)。

### 8.2 第二个 15 小时（2026-12-30，根 `v3.5` / 三子仓 `v1.1.0`）

- 验收项：WPT `css/` 全量 86 目录（35148 / 30925，88%）+ `html/semantics`/`canvas`/`browsers`/小目录 + `js-misc` 12 目录 + batch5/batch6；`gate3/wpt-results.md` + `wpt-run.sh` 落盘；`browse-graph` `rebuild()` −19%；四仓转公开后 CI 全 success；四仓 `docs/ARCHITECTURE.md`。
- 测试数字：`servo-core` 34（Linux）/ 33（Win）、`human-shell` 34、`browse-graph` 21 passed。
- 详情：[`CoDriving-第二个15小时自主工作总结.md`](CoDriving-第二个15小时自主工作总结.md)。

### 8.3 第三个 15 小时（2026-12-31，根 `v3.6` / 三子仓 `v1.2.0`）

- 验收项：WPT batch8 + batch9 → 累计 71598 / 60071（83.9%）；212 条 CRASH 分类 + 11 个单用例 harness 复现；fork `0004` + `0005` 修复 Shadow DOM 深树崩溃（`shadow-dom/` 390/390）；三仓测试 41/39/24 passed；端到端 WSL2 6 脚本 + 真实站点 5 流程 + Windows 原生 7 项全 `EXIT=0`；`perf_baseline` / `site_baseline` 复跑；磁盘清理；macOS 搁置写入文档；工作区文档整理（PdfDecomp 习惯）。
- 详情：[`CoDriving-第三个15小时自主工作总结.md`](CoDriving-第三个15小时自主工作总结.md)。

### 8.4 第四个 15 小时（2026-12-31，完成）

- 验收项：CI 补链（`windows-tests`/`audit` 首次 success；`wpt-smoke` 434/434 as expected；`b14` success）；Agent 接入文档 + `agent_quickstart.py`（`AGENT_QUICKSTART_OK`）；真实 11 站 → `browse-graph`（ingest 15/15、verify OK、rebuild 512ms、export 19 files、真实语料 search p50 1.6ms / p95 1.7ms）；`human-shell/docs/DAILY_DRIVER.md` 设计稿。
- 日常入口 M1：`human-shell/tools/shell-launch` WSL2 Xvfb 实跑 `https://example.com/` → `frames=15620 fences_ok=15620 gl_fences_ok=15620 non_blank=479931 complete=true title="Example Domain" exit=0`；红色 data 页 `red=477555 exit=0`；`cargo fmt -- --check` 0 差异。
- `navigate` 等待策略：`servo-bridge` 等 `Complete` 或 25s 超时返回 `complete=false/timed_out=true`；`nav_gen` 语义树过滤；`browserd-mcp` 透传 `complete`/`timed_out`；`navigate_wait_e2e.py` `NAVWAIT_OK`、真实站点 `REALNAV_OK`、`AGENT_QUICKSTART_OK`、`cargo test --workspace --locked` 41 passed、fmt/clippy 0。
- 发布/覆盖率/长时稳定性：三仓 `release.yml` + `coverage.yml`（行覆盖 72.6% / 96.1% / 72.8%，门槛 70/90/70）；`soak.py` 基线 121.0s / 74 轮 0 错误（`mcp` RSS max 7544KB、`bridge` RSS 303436→328144KB）；RSS 归因：仅 semantic 0 增长、每轮 navigate ≈305KB/轮 → Servo `WebView::load()` 重载路径（上游）。
- 日常入口 M2–M4：`tools/shell-launch/regression.sh` `LAUNCH_REGRESSION_EXIT=0`（地址栏/查找/命令面板/平铺/工作区往返/Handoff Dock `released=true was_suspended=true restored=true`）。
- 日常入口追加（多窗格 + 查找滚动 + M5）：每窗格独立 Servo `WebView` + `HeadlessTileContext` 按 layout CPU 拼接合成；查找 `TreeWalker` + `scrollIntoView`（`count=3 index=0 scrollY=0` → Enter → `index=1 scrollY=949`）；`regression.sh` 普通/MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`（`view created pane=2/3`、`composite views=2 panes=2 composited=2 red=237428 blue=237286`、`workspace roundtrip (panes=2 focused=1)`）；Windows 原生 `shell-launch.exe`（`D:/capy-build/g0-fork/servo` v0.9.0 + 全套补丁 + `MOZJS_ARCHIVE` 构建）：`example.com` → `frames=4760 fences_ok=4761 gl_fences_ok=4761 panes=1 views=1 non_blank=479564 complete=true title="Example Domain" exit=0`，红色 data 页 → `red=476118 exit=0`，红/蓝两窗格恢复 → `views=2 composited=2 red=238400 blue=240000 panes=2 exit=0`；跨平台 DPI 修复（`PhysicalSize::new(800,600)` + 固定 800×600 离屏画布）。
- 日常入口续做（上屏 + 输入 + 文字 UI + Dock 自绘）：`WindowPresenter` widget surface 上屏与默认帧缓冲回读（WSL2 `present frames=1 … bright=466096 total=480000`、Windows `bright=466188`；红/蓝两窗格 Windows `present frames=4 … red=232800 blue=232800`、`present=276 exit=0`）；输入路由（`page title="Scroll:76"`、`mouse button=Primary action=Down pane=1 x=80 y=55`、`page title="Typed:abc"`）；`ab_glyph` 顶栏/HUD/面板文字；查找 DOM `<mark>` 高亮 `rect=(82,290,96,19)`；Dock 自绘 `dock present … highlight_pixels=2651 total_pixels=43200 bright=148`；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`；Windows 窗口实拍 `screenshots/03-shell-launch-windows-multipane.png`。
- 日常入口续做（动态画布 + 缩放重排 + 历史/状态栏）：WSL2 回归普通/MCP `LAUNCH_REGRESSION_EXIT=0`（`presenter resized physical=1000x700 canvas=1000x700`、`view resized pane=1 size=1000x700`、`present frames=215 size=1000x700 canvas=1000x700 bright=679545 total=700000`、`composite views=2 panes=2 composited=2 pixels=700000 red=337970 blue=339886`、`history back can=true`/`history forward can=true`/`reload pane=1`）；单页缩放重绘 `non_blank=699311 red=699109`；Windows 原生 `MoveWindow` 1478×994 两窗格 `presenter resized physical=1478x994 canvas=1478x994`、`view resized pane=1/2 size=739x994`、`frames=1520 … pixels=1469132 non_blank=1469132 red=734566 blue=734566 exit=0`、`example.com` `frames=3011 … exit=0`；`cargo fmt` 0 差异。
- 日常入口续做（事件驱动空闲循环 + Ctrl+Q）：`WinitWaker` + `ControlFlow::Wait` + `ui_dirty` 按需合成 + 空闲 4ms 休眠；WSL2 交互空闲主线程 CPU 3s 窗口 2.60s→0.18s，Windows 交互 8s 累计 CPU 9.39s→1.17s（`frames=22 … exit=0`）；`Ctrl+Q` 退出；`regression.sh` 交互阶段 PASS，普通/MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`；Windows auto-exit 复跑 `example.com` `frames=2250 … present=232 exit=0`、红/蓝两窗格 `red=240000 blue=240000 exit=0`、`MoveWindow` 1478×994 `red=734566 blue=734566 exit=0`；`cargo fmt` 0 差异。
- 日常入口续做（IME/右键菜单/剪贴板/拖选/链接 + Windows 自动化）：IME 预编辑状态机（`cargo test --offline --bin shell-launch` 2 passed：`ime_composition_state_machine`、`normalize_url_rules`）+ `ime control`/`ime cursor area`；ContextMenu 自绘 `context menu open pane=1 items=7 …` / `dismiss`；`arboard` 剪贴板 `clipboard set/get text_len=15`、`Typed:abclect-me-text mo`、`Red Pane`；Windows `win-input-test.ps1` 实跑 `clipboard set/get text_len=18`、`ime commit ui mode=address text="http://127.0.0.1:8789/red.html"` → `address submit` → `Red Page` → `history back can=true` → `exit=0`；WSL2 普通/MCP `LAUNCH_REGRESSION_EXIT=0`；`cargo fmt` 0 差异。
- 日常入口续做（多窗格 GPU 合成）：`SharedGl` + `GpuPaneContext` + `GpuPresenter`（`glBlitFramebuffer` + 透明 UI 着色器混合）；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`（`composite views=2 panes=2 composited=2 pixels=700000 red=337970 blue=339886`）；Windows `example.com` `frames=4210 … exit=0`、红/蓝两窗格 `red=229200 blue=229200 exit=0`、`MoveWindow` 1478×994 `red=714613 blue=714613 exit=0`、`win-input-test.ps1` `exit=0`、交互空闲 8s CPU 0.5s；`cargo test --offline --bin shell-launch` 2 passed；`cargo fmt` 0 差异、无 shell-launch 编译警告。
- 发布收口（`v1.3.1` / `v3.7.1`）：`human-shell` `release.yml run 52947979038 success，自动创建 Release 并上传 `human-shell-x86_64-pc-windows-msvc.zip`（489887 B）；随后经 API 上传 `shell-launch.exe`（188207616 B，Windows x86_64 单文件，仅依赖系统 DLL + VC++ 运行库 `MSVCP140`/`VCRUNTIME140`）并验证资产下载（HTTP 206，`MZ` 头）；Release notes 替换为策划文案（`C:/tmp/rel-hs-131.md`）；根仓 `v3.7.1`（`8ca53c7`）tag 与 Release 已创建（`C:/tmp/rel-root-371.md`）。
- 详情：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md)、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md)。

### 第五轮增量验收（2026-12-31，用户「自主一次性推进 遇到问题上网查」）

- **日常入口**：embedder controls 自绘叠加层（select/color/file/alert·confirm·prompt/tooltip）+ IME `[preedit]` 浮层 + overlay IME 处理；历史/书签/标签页面板与快捷键；`shell-launch` × `browse-graph` 联动；fork `0006`。
- **自动化**：WSL2 `tools/shell-launch/regression.sh` 普通 + MCP（含图谱）`LAUNCH_REGRESSION_EXIT=0`（`PASS: graph stats (nodes=17 edges=16 gaps=0 provenance=0 purged=0 ledger_seq=33)`、`PASS: graph search json`）；`cargo test --offline --bin shell-launch` 5 passed；`cargo fmt -- --check` 0 差异；Windows `win-input-test.ps1` 全流程 `exit=0`。
- **发布工程**：`release.yml` 新增 Linux `shell-launch` job（servo v0.9.0 + `servo-core` 补丁链）+ `SHA256SUMS.txt`；`tools/shell-launch/README.md`、`tools/shell-launch/build-windows.ps1` 入库；`servo-core/fork/README.md` 11 个补丁。
- **详情**：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md) §7、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §6。

发布：`human-shell` tag `v1.3.2`（重打到 `254f7d2`）`release.yml` run `52984885609` **success**（`build-linux-shell-launch` 15m11s：Linux `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50781483 B、Windows `human-shell-x86_64-pc-windows-msvc.zip` 489887 B、`SHA256SUMS.txt`）；经 API 上传 `shell-launch.exe`（188578304 B，SHA256 `C12C5B72…ACAB4`，asset id 978712937）并验证下载（exe HTTP 206 `MZ`、tar.gz SHA256 与 `SHA256SUMS.txt` 一致）；根仓 `v3.7.2`（`f6e16d7`）tag 与 Release 已建。首次 tag 触发 run `52982734327` 在 `cargo build` 失败——servo 克隆在 human-shell 工作区内被 cargo 当作本仓 workspace 成员、继承 `workspace.package` 缺 `rust-version`；改为克隆到 `$RUNNER_TEMP/servo-build`（`254f7d2`）后复跑成功。

### 第六轮增量验收（2026-12-31，用户「都做」：④ 长时稳定性 + ⑤ 收尾项）

- **④ 长时稳定性**：`rss_probe.py`（80/400/1500 次导航）+ `rss_smaps.py` + `SERVO_BRIDGE_HISTORY_MAX=2` 对照 + 临时插桩（已回滚）定位为 GC 触发过懒；fork `0007` 修复后 1500 次导航 RSS 平台期 322→325 MB（HWM 325.3 MB，耗时 30.5 s 不变）；`soak.py` 120 s：80 轮 0 错误、`servo-bridge` 301736→315120 KB（max 318904 KB，GC 回落），`browserd-mcp` 7364→7404 KB。
- **⑤ WPT / #2**：batch11 16 目录 57 测试 / 7 as expected / 2 ERROR / 48 unexpected subtest / 无 CRASH·TIMEOUT，累计 71655 / 60078（83.8%）；`triage2` 7 用例 6 as expected、仅 `dom/xpath-evaluation-detached-nodes.html` 为 `CRASH [expected TIMEOUT]`；`window-open-nourl.html` 3/3 `EXIT=0`。
- **发布**：`servo-core` `950f076`、`human-shell` `d2ffbaa`（tag `v1.3.3`）、根仓 tag `v3.7.3`；Windows `shell-launch.exe` 重建（188569600 B，SHA256 `16ab906ab1aedb2b50bcf50a2617a8ecf616902001ab0b731bfeec3896e09546`）。
- **详情**：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md) §8、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §7。

发布：`human-shell` tag `v1.3.3`（`d2ffbaa`）`release.yml` run `53027711815` **success**（`build-linux-shell-launch` 16m52s → `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50760786 B / SHA256 `4ad0f95a…7d25`；`build` → `human-shell-x86_64-pc-windows-msvc.zip` 489886 B；`release` job 生成并上传 `SHA256SUMS.txt` 215 B）；经 API 上传 `shell-launch.exe`（188569600 B，SHA256 `16ab906a…9546`，asset id `979976545`，Release id `505785186`，notes `C:/tmp/rel-hs-133.md`）；根仓 `v3.7.3`（`9034fcf`）tag 与 Release 已创建（Release id `505771913`，notes `C:/tmp/rel-root-373.md`）。

### 第七轮增量验收（2027-01-01，用户「自主完成全部」：1→2→3→4）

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

### 8.5 第五至第十一轮（2027-01-01，`human-shell` `v1.3.2`–`v1.3.8` / 根 `v3.7.2`–`v3.7.8`）

- **第五–七轮（`v1.3.2`–`v1.3.4`）**：`shell-launch` 日常入口 M1–M5（真实 winit 窗口 + 每窗格 Servo `WebView` + `WindowPresenter` 上屏 + 输入路由 + 自绘文字 UI + 历史/书签/标签页 + embedder controls + browse-graph Spool→ingest→search→open 闭环）、fork `0007`/`0008`（GC）、`0009`（window-management）、`0010`（beacon）、`0011`（installedapp）；`win-input-test.ps1` 干净 `ASSERT_OK checks=20`。
- **第八轮（`v1.3.5`）**：`trusted-types` P2 结案（`crypto.subtle` 已暴露）；`shell-launch` 缩放持久化、地址栏 `about:`/`file:`、另存页面绝对 URL、图谱 Spool 原子读取。
- **第九轮（`v1.3.6`）**：`WebCryptoAPI/` 全目录 340/340；`shell-launch` 下载（`<a download>`，`Content-Disposition: attachment` 不支持）、标签页持久化、历史删除、书签改名。
- **第十轮（`v1.3.7`）**：查找上一个（`Shift+Enter`）、`Ctrl+Shift+T` 重开标签页、`upload-release-exe.sh`（重试 4 次 + `422 already_exists` 处理）；1 小时 soak `seconds=3600.2 / cycles=2319 / errors=0`。
- **第十一轮（`v1.3.8`）**：`shell-launch-ci.yml`（fmt + 8 单测 + Xvfb `regression.sh` + `cargo llvm-cov` 行覆盖 8.6%（505/5887），门槛 8）run `53123481632`/`53126701103` success；Windows `shell-launch.exe` 改 `--release`（118259712 B，SHA256 `b64a24373b6f7862217ee3694709f6230601b2d934ac086b66ec91f124783555`，无输入注入冒烟 `frames=18980 … exit=0`）；`browserd-mcp` 内存上限修复（`ec1e362`）+ 40 分钟 soak（`seconds=2401.2 / cycles=1501 / errors=0`，`browserd-mcp` RSS 持平 9920 KB 达 690 s / 432 轮）；查找大小写不敏感、下载上限 16 MiB；`regression.sh` `--seconds 112`；文档刷新。
- 发布：`human-shell` `v1.3.8` Release id `506381629`（Linux tar.gz 50808675 B / `52bdec3f…`、zip 489947 B / `f2665635…`、`SHA256SUMS.txt` 215 B / `d8a1ecfd…`、`shell-launch.exe` 118259712 B / `b64a2437…` asset `983284751`，notes `C:/tmp/rel-hs-138.md`）；根 `v3.7.8` Release id `506389272`；`servo-core` `2b3cf76`；`browse-graph` 无改动（`196b268`）。
