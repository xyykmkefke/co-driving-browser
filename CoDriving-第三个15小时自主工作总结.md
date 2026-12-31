# 第三个 15 小时自主工作总结（2026-12-30 15:50 UTC → 2026-12-31 06:50 UTC）

> 对应计划：[`CoDriving-第三个15小时自主工作计划.md`](CoDriving-第三个15小时自主工作计划.md)
> 起点：根 `v3.5` / 三子仓 `v1.1.0`；WPT 累计 66821 测试 / 58372 as expected（87.4%）；batch8（61 个剩余顶层目录）正在运行。
> 版本：根 `v3.6` / 三子仓 `v1.2.0`（2026-12-31）。

## 1. 完成情况

| 计划项 | 状态 | 产出 |
| --- | --- | --- |
| §0 batch8 滚动文档（0.2 / 0.3） | 完成 | `wpt-results.md` 61 行 + batch8 归因 31 行；issue #1/#3；CHANGELOG/README/STATUS/ACCEPTANCE/第二个 15 小时/REPRO |
| §1.1 日志镜像 | 完成 | `D:/capy-build/wpt-logs/` 381 文件 / 166MB |
| §1.2 issue #3 | 完成 | batch8 + batch9 勾选与未跑清单 |
| §1.3 batch9 | 完成 | 94 目录（80 新 + 14 个 js-misc/dom 合集复跑），5623 / 4575（81.4%）；`/root/g3/wpt-batch9.done` |
| §1.4 总数同步 | 完成 | 累计 **71598 / 60071（83.9%）**，全文档一致 |
| §1.5 issue #1 | 完成 | batch8 + batch9 归因表 |
| §2.1 harness 单用例复现 | 完成 | 6 用例结果入 `wpt-crash-triage.md`（`window-open-nourl` 间歇 EXIT=139、`document-write/contentType.window` 挂起、其余 EXIT=0） |
| §2.2 `.sub`/`.https.` 复现 | 完成（2026-12-31 补跑） | 5 个用例单用例 harness 全部 `EXIT=0`（0 unexpected）；`fetch/metadata/track.https.sub.html` 伴随一次 `Caught signal 11`（子进程 SIGSEGV，间歇性）；见 triage 第 7 条 |
| §2.3 triage + issue #2 | 完成 | triage 文档更新 3 次，issue #2 更新 3 次 |
| §2.4 上游 #43998 + fork 规避 | 完成并超出 | 上游 `CLOSED`（2026-04-08）；写出并验证 fork `0004` + `0005`：单用例 `EXIT=0`、`shadow-dom/` **390/390** |
| §2.5 挂起类媒体证据 | 完成 | 5 个用例 `<video>`/`<audio>` 源码行号入 triage |
| §3.1 `mask_secrets` | 完成 | Cookie 头脱敏 + 8 组矩阵用例 |
| §3.2 arbiter/pool/shm | 完成 | `zenith-arbiter` +4、`zenith-pool` +3；`zenith-shm` 既有 7 项（含 Linux-only 1 项） |
| §3.3 `human-shell` | 完成 | +5 测试（39 passed） |
| §3.4 `browse-graph` | 完成 | +3 测试（24 passed） |
| §3.5 WSL 复跑 | 完成 | fmt 0 差异 / clippy 0 警告 / 41+39+24 passed |
| §3.6 Windows 复跑 | 完成 | fmt OK / clippy 0 / 40+39+24 passed |
| §3.7 README 同步 | 完成 | 根 README + `servo-core` README + 三子仓 CHANGELOG |
| §4.1 WSL e2e | 完成 | 6 脚本全 `EXIT=0`（`/root/g3/e2e-sec41.log`） |
| §4.2 真实站点流程 | 完成 | 5 脚本全 `EXIT=0`（`/root/g3/sec42.log`） |
| §4.3 基线 | 完成 | `navigate` p50 475.4 / p95 1615.2；`semantic.get_tree` p50 6042.4 / p95 8855.1；8 站 `EXIT=0`（wikipedia/HN DNS 污染） |
| §4.4 `human-shell` smoke | 完成 | `winit-smoke` 键位 + MCP `REGRESSION_EXIT=0`；`shell-servo-smoke` `gl_fences_ok=6300 EXIT=0` |
| §4.5 Windows e2e | 完成 | 7 项全 `EXIT=0`（`C:/tmp/win-e2e-sec45.log`） |
| §4.6 日志镜像 | 完成 | 381 文件 / 166MB；收尾清理见 §2 关键改动 |
| §5.1 四仓 CHANGELOG | 完成 | 根 + 三子仓 Unreleased 更新 |
| §5.2 Release | 完成 | 根 `v3.6`、三子仓 `v1.2.0` |
| §5.3 STATUS/ACCEPTANCE/PLAN | 完成 | 本轮增量段 + 完成情况表 |
| §5.4 最终校验 | 完成 | 四仓 `main...origin/main`、CI success、Release、issue 状态 |
| §5.5 清理 | 完成 | 无 `C:/tmp/backup-*.bundle`；旧 worktree 未触碰 |

计划外的收尾（2026-12-31 02:00–03:30 UTC）：WPT batch10（21 个剩余顶层目录）跑完（`/root/g3/wpt-batch10.done`）：15 个有测试目录合计 **485 测试 / 161 as expected**（`cookiestore` 76/76、`accessibility` 60/59、`acid` 3/3、`cssom` 2/2、`print` 1/1；`ai` 200（5，内置 AI API 未定义）、`connection-allowlist` 90（9，Service Worker/WebRTC 未实现）、`js-self-profiling` 28（0，`Profiler` 未定义）），6 个目录无 WPT 测试（`annotation-model`/`annotation-protocol`/`annotation-vocab`/`dpub-aria`/`graphics-aam`/`conformance-checkers`）；累计 **71598 测试 / 60071 as expected（83.9%）**；`wpt-results.md` 新增 21 行 `top6-*` 与 4 行 batch10 归因。工作区文档按 PdfDecomp 习惯整理（见 [`CoDriving-交接全案-v3.6.md`](CoDriving-交接全案-v3.6.md) 附录 A 文档地图）。

## 2. 关键改动

### `servo-core`

- **fork 补丁 `0004`/`0005`（唯一确定性 WPT 崩溃修复）**：`0004-gate3-shadow-root-bind-to-tree-deep-nesting.patch`——`ShadowRoot::bind_to_tree` 只在 `context.is_shadow_tree == IsShadowTree::No` 时做 `ShadowIncluding::Yes` 遍历，`attachShadow` 以 `IsShadowTree::No` 新建上下文（上游 servo/servo#43998 根因与修复思路）；`0005-gate3-style-thread-stack-32mb.patch`——`.cargo/config.toml` `SERVO_STYLE_THREAD_STACK_SIZE_KB` 8192 → 32768（只打 `0004` 时崩溃点移到 `StyleThread#1`）。重编译后单用例 `shadow-dom/build-deep-detached-shadow-then-append-text.html` `EXIT=0`、`shadow-dom/` **390/390 as expected**（原 389/390 + 1 CRASH）。
- `zenith-ipc` `mask_secrets` 新增 **Cookie 头脱敏**正则（`Cookie: ...` → `Cookie: [REDACTED]`）并追加 8 组矩阵用例（URL query `access_token`、多行 `password=hunter2\nnext line stays`、小写 `bearer`、Unicode 前后缀、`refresh_token`/`client_secret`、`Cookie` 头）+ 多行保留断言；`zenith-arbiter` +4 边界测试（0 预算、超大请求背压不提交驱逐、`evict_cold`/`restore` 往返与重复错误、`restore` 冲突保留归档记录）；`zenith-pool` +3 测试（注册表发现去重与坏行、`kill_and_rotate` 递增 epoch 与 `GAP_MARKER`、spawn 失败与空池）。
- 文档：`gate3/wpt-results.md`（batch8/batch9 `top4-*`/`top5-*` 行 + 归因表 + 累计行）、`gate3/wpt-crash-triage.md`（§2.1/§2.2 单用例复现、§2.5 媒体证据）、`fork/README.md`（补丁清单 10 个）、`gate3/探针清单.md`（B16/B17/§3/§4）、`gate3/REPRO.md`、`CHANGELOG.md`、`README.md`。

### `human-shell`

- `shell-hud`（命令面板空查询/状态/样式覆盖）、`shell-tiling`（`Rect` 边界与零尺寸布局）、`shell-ime`（`Dismissed` 保留 dead key 与空/多字符提交）、`shell-widgets`（`find_all` 不重叠与空查询、`<select>` 空/全禁用选项、`ColorPicker` 十六进制规范化）共 +5 测试（39 passed）；README 标注 macOS 搁置。

### `browse-graph`

- `graph-index`（tokenizer/域名/检索空查询与通配符转义）+2、`bg-cli` `percentile` 边界 +1（24 passed）；README 标注 macOS 搁置。

### 根仓与仓库治理

- 四仓 CHANGELOG / README / STATUS / ACCEPTANCE / PLAN 同步 batch8/batch9、shadow 修复、测试增量、e2e 复跑；根 README / STATUS / ACCEPTANCE / 计划文档写入 **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS）**。
- 磁盘清理：删 WSL `/root/g0c/target-linux`（89GB）与三仓 target，保留二进制 `/root/g3/bin/{servoshell,servo-bridge,browserd-mcp,bg-cli}`；vhdx 稀疏化；D: 可用 153.6GB、C: 可用 18.6GB；删 `C:/tmp/{g0-fork,g0-g1-target,winit-smoke-win-target,mozjs-prebuilt,bg-gate2-bench}`；保留 `D:/capy-build`（3.46GB）。
- 工作区文档整理（2026-12-31）：计划文件改名 `CoDriving-第N个15小时自主工作计划.md`、新增本轮/前两轮总结、`CoDriving-交接全案-v3.6.md`、`CoDriving-构建验收报告.md`、`CoDriving-复查评估.md`、`screenshots/`；`STATUS.md` → `CoDriving-进度总览.md`、`ACCEPTANCE.md` → `CoDriving-验收对照.md`。
- 工作区布局迁移（2026-12-31，照 PdfDecomp）：新建 `Human-AI Co-Driving Browser 工作区/`，根仓移为 `co-driving-browser/`，`servo-core/`、`human-shell/`、`browse-graph/` 提到工作区根同级，`CoDriving-*.md` 与 `screenshots/` 平铺在工作区根（编辑位置），根仓内保留跟踪副本（GitHub 可见、有历史，`C:/tmp/sync-docs.sh` 同步并把副本里的跨仓链接改写为 GitHub 绝对 URL）；`C:/tmp/push-all.sh` 指向新路径；四仓链接与文档引用同步更新。

## 3. 验证记录

### 本地

- 三仓单元/集成测试：`servo-core` **41 passed（Linux）/ 40 passed（Windows）**（`zenith-shm` 1 项 `cfg(target_os = "linux")`）、`human-shell` **39 passed**、`browse-graph` **24 passed**；三仓 `cargo fmt --all -- --check` 0 差异、`cargo clippy --workspace --all-targets -- -D warnings` 0 警告（WSL2 与 Windows 原生各跑一遍，日志 `C:/tmp/tests3.log`、`C:/tmp/tests-hs-bg.log`、`C:/tmp/win-check3-*.log`）。
- WPT：batch8 61 目录 + batch9 94 目录 + batch10 21 目录（15 个有测试 + 6 个无 WPT 测试，新增 485 / 161）；累计 **71598 测试 / 60071 as expected（83.9%）**；`shadow-dom/` 390/390；单用例 harness 复现 11 个用例（§2.1 6 个 + §2.2 5 个）。
- 端到端（最终代码 + fork 0004/0005 重编译的 `servoshell`/`servo-bridge`）：WSL2 6 脚本全 `EXIT=0`（`/root/g3/e2e-sec41.log`）；真实站点 5 流程全 `EXIT=0`（`/root/g3/sec42.log`）；`perf_baseline.py` `navigate` p50 475.4ms / p95 1615.2ms、`semantic.get_tree` p50 6042.4ms / p95 8855.1ms；`site_baseline.py` 8 站 `EXIT=0`；`winit-smoke` 键位 + MCP `REGRESSION_EXIT=0`；`shell-servo-smoke` `gl_fences_ok=6300 composite_red=119377 EXIT=0`；Windows 原生 7 项全 `EXIT=0`（`C:/tmp/win-e2e-sec45.log`）。
- 清理后磁盘：D: 可用 153.6GB、C: 可用 18.6GB。

### GitHub Release

- 根仓 `v3.6`（标题「v3.6 — WPT 全量扩展（batch7/8/9，71598 测试）+ Shadow DOM 深树崩溃修复 + 测试与端到端复跑」）；三子仓 `v1.2.0`。

### CI

- `servo-core` `linux-tests`（`5014e89`）、`human-shell` `macos-tests`/`linux-tests`（`5760a6a`）、`browse-graph` `macos-tests`/`linux-tests`（`044424a`）全部 success。

## 4. 未完成与风险

- **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**；已有 macOS CI workflow 保留但不再作为验收项。
- WPT 失败主体仍为 Servo 上游未实现规范（媒体栈、Navigation API、Service Worker、WebRTC、WebGPU/WebGL、Worklets、Scheduler、WebMCP、OPFS 等），不在 fork 补丁范围；只在 `wpt-results.md` 与 issue #1/#2 记录，不虚报。
- batch10 已在本轮结束前跑完（`/root/g3/wpt-batch10.done`）；其中 6 个目录无 WPT 测试（harness `Unable to find any tests`），`conformance-checkers` 目录内为非 testharness html，不计入累计。
- 设备 LAPTOP-VRFR4Q81 间歇离线会杀掉 WSL 后台进程；重连后先查 `/root/g3/wpt-batch10.done` 与 `/root/g3/wpt-batch10.progress`，从剩余目录续跑。

## 5. 结论

本轮把 WPT 覆盖推到累计 71598 测试 / 60071 as expected（83.9%，含 batch10），定位并修复了唯一确定性真实崩溃（Shadow DOM 999 层深树栈溢出，fork `0004` + `0005`，`shadow-dom/` 390/390），三仓测试增至 41/39/24 并全部通过 fmt/clippy 门禁，端到端与基线在 WSL2 与 Windows 原生两侧复跑全过；发布根 `v3.6` / 三子仓 `v1.2.0`。
