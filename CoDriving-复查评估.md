# 个人人机共驾浏览器集群 · 复查评估

> 视角：独立复查——文档数字与实测是否一致、门禁证据是否站得住、还有哪些没验、能不能继续往下做。
> 相关文档：[`CoDriving-交接全案-v3.6.md`](CoDriving-交接全案-v3.6.md)、[`CoDriving-构建验收报告.md`](CoDriving-构建验收报告.md)、[`CoDriving-验收对照.md`](CoDriving-验收对照.md)、[`CoDriving-进度总览.md`](CoDriving-进度总览.md)。
> 最近复查：2026-12-31（根 `v3.7.1` / `human-shell` `v1.3.1` / `servo-core`、`browse-graph` `v1.3.0`）。

## 目录

- [1. 结论](#1-结论)
- [2. 复查清单](#2-复查清单)
- [3. 实测证据](#3-实测证据)
- [4. 就绪度](#4-就绪度)
- [5. 后续建议](#5-后续建议)
- [6. 每轮复查章节](#6-每轮复查章节)

---

## 1. 结论

**通过（可交付、可复现、可继续）。** 四个仓库均 PUBLIC、`main` 同步、CI 最近一次全 success、Release 与 tag 一一对应（根 `v3.4/v3.5/v3.6/v3.7` ↔ 三子仓 `v1.0.0/v1.1.0/v1.2.0/v1.3.0`），`v1.3.0` 三仓 Release 带预编译二进制资产（`servo-core` Linux/Windows/macOS tar.gz/zip、`browse-graph` 三平台、`human-shell` Windows `winit-smoke.exe`）。Gate 0/1/2 第 2 项/Gate 3 三侧有逐条证据；Gate 2 第 1 项为本机可验证部分通过（macOS 已搁置，不再作为缺口）。文档数字与实测一致（WPT 71598 / 60071 = 83.9%；测试 41/39/24；fmt 0 差异 / clippy 0 警告）。未验证项（`webvtt/rendering` 暂缓、外网不可达站点、无头环境下的物理显示交互）均已如实标注，没有把上游未实现规范算成本项目成果。「都做」收口后重打 `human-shell` `v1.3.1`（`f70edca`）与根 `v3.7.1`（`8ca53c7`），`v1.3.1` Release 含 `shell-launch.exe`（188207616 B，下载 HTTP 206 `MZ` 验证）+ `human-shell-x86_64-pc-windows-msvc.zip`（489887 B）。

**主要备注（不影响交付）**：

1. WPT batch10（21 个剩余顶层目录）已于 2026-12-31 03:04 UTC 完成（`/root/g3/wpt-batch10.done`）：15 个有测试目录 485 / 161，6 个目录无 WPT 测试；累计 71598 / 60071（83.9%），已汇总进 `servo-core/gate3/wpt-results.md`、根文档与 issue #1/#3。
2. fork `0004`/`0005` 是 `/root/g0c/servo` 的本地提交（未向上游 servo/servo 提 PR；上游 #43998 已 CLOSED）；补丁文件在 `servo-core/fork/` 已存档。
3. `/root/g0c/target-linux` 已删（省 89GB），重编 `servoshell` 需约 1 小时全量构建；`/root/g3/bin/*` 二进制保留。
4. 工作区刚按 PdfDecomp 习惯整理并迁移布局（2026-12-31）：文档改名/新增、布局变为 `Human-AI Co-Driving Browser 工作区/`（`CoDriving-*.md` + `screenshots/` 在工作区根，`co-driving-browser/`、`servo-core/`、`human-shell/`、`browse-graph/` 四个同级 git 仓）；本次复查已确认交叉引用与链接全部更新（§3.6）。

## 2. 复查清单

| # | 复查项 | 结论 | 依据 |
| --- | --- | --- | --- |
| R1 | 文档数字与实测一致（WPT / 测试 / 覆盖率） | ✔ 通过 | `wpt-results.md` 累计行（含 batch10 的 21 行 `top6-*`）、`CoDriving-进度总览`/`验收对照`/`README`/`CHANGELOG`/计划总结一致：71598 / 60071（83.9%）；41（Linux）/40（Win）、39、24 passed |
| R2 | 三仓 fmt / clippy / test（WSL2 + Windows 原生） | ✔ 通过 | `C:/tmp/tests3.log`、`C:/tmp/tests-hs-bg.log`、`C:/tmp/win-check3-*.log`：fmt 0 差异、clippy 0 警告、测试全过 |
| R3 | 门禁证据链（Gate 0–3 每条判据有测试名/日志/命令） | ✔ 通过 | `servo-core/gate{0a,0b,0c,1,3}/探针清单.md`、`human-shell/docs/gate{2,3}-探针清单.md`、`browse-graph/docs/gate{2,3}-探针清单.md` |
| R4 | fork 补丁清单与仓库状态一致 | ✔ 通过（有备注） | `servo-core/fork/README.md` 10 行 ↔ `fork/*.patch` 10 个；`0004`/`0005` 为 `/root/g0c/servo` 本地提交 `1973ee4eb`/`61bc13680`（author `ci <ci@local>`），未推上游 |
| R5 | 端到端复跑（WSL2 6 + 真实站点 5 + Windows 7） | ✔ 通过 | `/root/g3/e2e-sec41.log`、`/root/g3/sec42.log`、`C:/tmp/win-e2e-sec45.log` 全 `EXIT=0` |
| R6 | 性能/站点基线 | ✔ 通过（有备注） | `navigate` p50 475.4ms / p95 1615.2ms；`semantic.get_tree` p50 6042.4ms / p95 8855.1ms；8 站 `EXIT=0`，wikipedia/HN 因本机 DNS 污染 `Error loading page` |
| R7 | 脱敏与安全回归 | ✔ 通过 | `mask_secrets` Cookie 头 + 8 组矩阵；Spool 明文密码 0 命中；`no-archive` 域写 `redacted`；`graph-mcp` 防注入定界 + 域 ACL + 审计 |
| R8 | 崩溃归因完整性 | ✔ 通过 | `wpt-crash-triage.md` 212 条去重分类（媒体栈 181 / 其余 31）、11 个单用例 harness 复现、上游 #43998 结论、issue #2 同步 |
| R9 | 追踪 issue 状态 | ✔ 通过 | servo-core#1/#2/#3 均 OPEN，含 batch8/batch9 内容与未跑清单 |
| R10 | CI 与 Release 一致 | ✔ 通过 | 最近 CI 全 success（`servo-core`@`18a9d8b`、`human-shell`@`f70edca`、`browse-graph`@`196b268`、根 `8ca53c7`）；tag 与 Release 一致（根 `v3.4/v3.5/v3.6/v3.7/v3.7.1`；`human-shell` `v1.0.0/v1.1.0/v1.2.0/v1.3.0/v1.3.1`；`servo-core`/`browse-graph` `v1.0.0/v1.1.0/v1.2.0/v1.3.0`）；2026-12-31 新增 `windows-tests`/`audit` 首次 success，`b14`（含 `0004`/`0005`）与 `wpt-smoke`（434/434 as expected）均 success；三仓 `coverage.yml`（行覆盖 72.6% / 96.1% / 72.8%，门槛 70/90/70）与 `release.yml`（`v1.3.0` tag 构建并上传 7 个二进制资产）均 success；`human-shell` `v1.3.1` `release.yml`（run 52947979038）success 并上传 `human-shell-x86_64-pc-windows-msvc.zip`，`shell-launch.exe` 已上传（下载 HTTP 206 `MZ`）；根 `v3.7.1` Release 已创建 |
| R11 | 磁盘与构建环境 | ✔ 通过 | D: 153.6GB / C: 18.6GB 可用；`D:/capy-build` 3.46GB（含 `wpt-logs` 381 文件/166MB）；Windows target 均在 D: |
| R12 | 工作区结构与文档链接 | ✔ 通过 | `Human-AI Co-Driving Browser 工作区/`：`CoDriving-*.md` + `screenshots/` 平铺在工作区根（编辑位置），根仓内保留跟踪副本（GitHub 可见、有历史，`sync-docs.sh` 同步）；`co-driving-browser/`、`servo-core/`、`human-shell/`、`browse-graph/` 四个仓同级（PdfDecomp 式布局）；两份文档链接校验 0 失效（§3.6） |
| R13 | 平台范围口径 | ✔ 通过 | 「macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS）」已写入根 README/进度总览/验收对照/计划总结与三子仓 README；macOS CI workflow 保留但不再作为验收项 |
| R14 | 未验证项与风险披露 | ✔ 通过 | batch10 已完成（6 个目录无 WPT 测试已注明）；`webvtt/rendering` 暂缓；外网站点 DNS 污染；无头环境无物理显示交互——全部在文档中标注 |

## 3. 实测证据

### 3.1 测试与门禁

- `servo-core`：41 passed（Linux）/ 40 passed（Windows）；`human-shell`：39 passed；`browse-graph`：24 passed。
- `cargo fmt --all -- --check` 0 差异；`cargo clippy --workspace --all-targets -- -D warnings` 0 警告（WSL2 与 Windows 原生各一遍）。

### 3.2 WPT

- 累计 71598 测试 / 60071 as expected（83.9%）；batch8 61 目录 + batch9 94 目录；`shadow-dom/` 390/390；单用例 `shadow-dom/build-deep-detached-shadow-then-append-text.html` `EXIT=0`（`/root/g3/shadow-fix-single32.log`、`/root/g3/shadow-fix-dir32.log`）。
- batch10：21 个剩余顶层目录完成（`/root/g3/wpt-batch10.done`）；15 个有测试目录 485 / 161（`ai` 5/200、`connection-allowlist` 9/90、`js-self-profiling` 0/28、`cookiestore` 76/76、`accessibility` 59/60 等），6 个目录无 WPT 测试；累计 71598 / 60071（83.9%）。

### 3.3 端到端与基线

- WSL2：`e2e_drive.py`（单/多进程）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`、`real_worker_e2e.py` 全 `EXIT=0`；真实站点 5 流程全 `EXIT=0`；`winit-smoke` `REGRESSION_EXIT=0`；`shell-servo-smoke` `gl_fences_ok=6300 EXIT=0`。
- Windows 原生：7 项全 `EXIT=0`。
- 基线：`navigate` p50 475.4ms / p95 1615.2ms；`semantic.get_tree` p50 6042.4ms / p95 8855.1ms；8 站 `EXIT=0`（2 站 DNS 污染）。

### 3.4 版本与 CI

- 根 `v3.6`（`f1bd595`）↔ `servo-core` `v1.2.0`（`6adffca`）、`human-shell` `v1.2.0`（`fafe8f7`）、`browse-graph` `v1.2.0`（`fd18fec`）；Release notes 存档 `C:/tmp/rel-*.md`。
- 根 `v3.7` ↔ `servo-core` `v1.3.0`（`18a9d8b`）、`human-shell` `v1.3.0`（`ca3de0c`）、`browse-graph` `v1.3.0`（`196b268`）；`v1.3.0` 三仓 Release 已由 `release.yml` 上传预编译二进制资产；Release notes 存档 `C:/tmp/rel-root-37.md`、`rel-servo-130.md`、`rel-hs-130.md`、`rel-bg-130.md`。
- 根 `v3.7.1`（`8ca53c7`）↔ `human-shell` `v1.3.1`（`f70edca`）、`servo-core` `v1.3.0`（`18a9d8b`）、`browse-graph` `v1.3.0`（`196b268`）；`v1.3.1` Release 资产：`shell-launch.exe`（188207616 B）+ `human-shell-x86_64-pc-windows-msvc.zip`（489887 B）；Release notes 存档 `C:/tmp/rel-root-371.md`、`rel-hs-131.md`。
- 四仓 `main...origin/main` 同步干净；`gh run list` 最近一次 CI 全 success。

### 3.5 文档整理复查（2026-12-31）

- 改名：`PLAN-15H.md` → `CoDriving-第一个15小时自主工作计划.md`、`PLAN-15H-2.md` → `CoDriving-第二个15小时自主工作计划.md`、`PLAN-15H-3.md` → `CoDriving-第三个15小时自主工作计划.md`、`STATUS.md` → `CoDriving-进度总览.md`、`ACCEPTANCE.md` → `CoDriving-验收对照.md`（均 `git mv`，保留历史）。
- 新增：`CoDriving-第一个/第二个/第三个15小时自主工作总结.md`、`CoDriving-交接全案-v3.6.md`、`CoDriving-构建验收报告.md`、`CoDriving-复查评估.md`、`screenshots/`（2 张编号 PNG）。
- 交叉引用：`README.md`、`CHANGELOG.md`、计划/总结/报告/总览/对照中的旧文件名引用全部替换（`rg "PLAN-15H|STATUS\\.md|ACCEPTANCE\\.md"` 复查仅剩历史 CHANGELOG 的旧版本记录与说明性文字）。

### 3.6 工作区布局迁移复查（2026-12-31）

- 布局：`C:\Users\ASUS\Desktop\Human-AI Co-Driving Browser 工作区\` 为普通文件夹（不进 git）；`CoDriving-*.md`（11 份）+ `screenshots/`（2 张）在工作区根；`co-driving-browser/`、`servo-core/`、`human-shell/`、`browse-graph/` 四个 git 仓同级。
- 根仓：`co-driving-browser/` 保留仓库文件（README / CHANGELOG / CONTRIBUTING / SECURITY / LICENSE / 00-总书 / docs / .github / .gitignore / .gitattributes）+ `CoDriving-*.md` 与 `screenshots/` 的**跟踪副本**（由 `C:/tmp/sync-docs.sh` 从工作区根同步；副本内跨仓链接自动改写为 GitHub 绝对 URL）。
- 链接：工作区文档里 `co-driving-browser/00-总书/` 前缀已加，`servo-core/…`、`human-shell/…`、`browse-graph/…`、`screenshots/…` 相对工作区根解析；根仓 README 的工作区文档链接指向仓内跟踪副本（`CoDriving-*.md`，本地与 GitHub 均可点），子仓链接改为 GitHub 绝对 URL；两份文档各自链接校验 0 失效。
- 工具：`C:/tmp/push-all.sh` 的 `BASE` 改为新工作区路径，四仓列表改为 `co-driving-browser`、`servo-core`、`human-shell`、`browse-graph`。
- 迁移时 `.git` 与 `servo-core/` 曾被 `git fsmonitor--daemon` 与遗留的 `servo-bridge.exe --content-process` 占用导致 `mv` 报 `Permission denied`，结束这些进程后移动成功。


## 4. 就绪度

| 维度 | 评级 | 说明 |
| --- | --- | --- |
| 可交付 | ★★★★★ | 四仓 PUBLIC、Release/tag/CI 齐；总书 + 验收对照 + 探针清单 + 复现命令完整 |
| 可复现 | ★★★★☆ | 三仓测试与端到端双平台可复跑；重编 `servoshell` 需约 1 小时且依赖 `/root/g0c/servo` 检出与本地补丁提交（target 已删） |
| 可继续 | ★★★★★ | 追踪 issue #1/#2/#3 与 `wpt-results.md` 给出清晰的下一步；WSL/Windows 构建脚本齐备 |
| 证据强度 | ★★★★☆ | 每条判据有测试名/日志；WPT 失败归因区分上游与本项目；无头环境下物理显示交互未验（已披露） |

## 5. 后续建议

1. **batch10 已收尾**（2026-12-31 03:04 UTC，`/root/g3/wpt-batch10.done`）：`top6-*` 行、`wpt-results.md` 累计行（71598 / 60071，83.9%）与归因、根文档已同步；余下只需把 batch10 结果同步到 issue #3 的覆盖清单。
2. **WPT 剩余目录**：按 `wpt-results.md` 未跑清单继续；`webvtt/rendering` 视频用例建议单独用 `--timeout-multiplier 8` 或跳过媒体用例。
3. **测试继续加边界**：三仓各自挑 `zenith-arbiter`（驱逐边界）、`shell-compositor`（预算/栅栏）、`graph-index`（检索边界）加 1–2 个用例，保持 fmt/clippy/test 三绿。
4. **上游回馈（可选）**：把 fork `0004` 的 `ShadowRoot::bind_to_tree` 守卫整理成 servo/servo 的 PR 说明（上游 #43998 已 CLOSED，仅作记录）。
5. **文档维护**：每轮 15 小时工作按「计划（四段）→ 总结（五段）→ 交接全案增量章 → 构建验收报告/复查评估增量节 → CHANGELOG → tag/Release」闭环；根目录文档保持 `CoDriving-*` 前缀平铺，截图放 `screenshots/`。

## 6. 每轮复查章节

### 6.1 第一轮复查（2026-12-29，根 `v3.4` / 三子仓 `v1.0.0`）

- 通过项：Gate 3 B18 真实站点 5 流程全 `EXIT=0`；`key`/`press`/`screenshot` 与鼠标/滚轮/历史/表单控件动作三平台验证；S8 Linux `fcitx5` + `ibus` 通过；`chaos-suite` 5/5 PASS；三仓 CI 与 fmt/clippy 门禁落地。
- 备注：macOS 原生拼音待对应平台（后搁置）；WPT 仅 `dom/` 全量 + `html/` 子集；wikipedia/HN 渲染错误页（网络原因）。
- 证据：`CoDriving-第一个15小时自主工作计划.md` §8、`CoDriving-第一个15小时自主工作总结.md` §3。

### 6.2 第二轮复查（2026-12-30，根 `v3.5` / 三子仓 `v1.1.0`）

- 通过项：WPT `css/` 全量 86 目录 + batch5/batch6；`browse-graph` `rebuild()` −19%；四仓转公开后 CI 全 success；四仓 `docs/ARCHITECTURE.md` 与标准文件齐备。
- 备注：`css/` 低通过率目录为 Servo 未实现规范；`/storage/` 等顶层目录未跑（第三轮补）。
- 证据：`CoDriving-第二个15小时自主工作计划.md` §8、`CoDriving-第二个15小时自主工作总结.md` §3。

### 6.3 第三轮复查（2026-12-31，根 `v3.6` / 三子仓 `v1.2.0`）

- 通过项：WPT 累计 71598 / 60071（83.9%，含 batch10）；Shadow DOM 深树崩溃修复（fork `0004` + `0005`，`shadow-dom/` 390/390）；三仓测试 41/39/24 passed；端到端 WSL2 6 + 真实站点 5 + Windows 7 全 `EXIT=0`；磁盘清理（D: 153.6GB / C: 18.6GB）；macOS 搁置口径统一；工作区文档整理完成。
- 备注：batch10 已完成；`0004`/`0005` 未推上游；`target-linux` 已删需重编才能再跑 WPT。
- 证据：`CoDriving-第三个15小时自主工作计划.md` §7/§8、`CoDriving-第三个15小时自主工作总结.md` §3、`servo-core/gate3/wpt-results.md`。

### 6.4 第四轮复查（2026-12-31，完成）

- 通过项：三仓 `windows-tests` + `audit` 首次 success；`b14-macos-servo-bridge`（run 52893703794，11m29s）与 `wpt-smoke`（run 52893756222，17m13s，`Ran 434 tests … 434 ran as expected`）均 **success**，补丁链含 `0004`/`0005`；`docs/AGENT_INTEGRATION.md` + `agent_quickstart.py` 实跑 `AGENT_QUICKSTART_OK`；真实 11 站数据进 `browse-graph`（ingest 15/15、verify OK、rebuild 512ms、export 19 files、search p50 1.6ms / p95 1.7ms）。
- 日常入口 M1：`human-shell/tools/shell-launch` WSL2 Xvfb 实跑 `example.com` → `frames=15620 non_blank=479931 complete=true title="Example Domain" exit=0`；红色 data 页 `red=477555 exit=0`。
- `navigate` 修复：`navigate_wait_e2e.py` `NAVWAIT_OK`；真实站点 `REALNAV_OK`（4 站 Complete + servo.org 可重试超时且下一站不回填）；`AGENT_QUICKSTART_OK`；fmt 0 差异 / clippy 0 警告 / 41 passed。
- 发布与长时稳定性：三仓 `release.yml` + `coverage.yml`（行覆盖 72.6% / 96.1% / 72.8%，门槛 70/90/70）；`soak.py` 基线 121.0s / 74 轮 0 错误（`mcp` RSS max 7544KB、`bridge` RSS 303436→328144KB）；RSS 归因：仅 semantic 0 增长、每轮 navigate ≈305KB/轮 → Servo `WebView::load()` 重载路径（上游）。
- 日常入口 M2–M4：`tools/shell-launch/regression.sh` `LAUNCH_REGRESSION_EXIT=0`（地址栏/查找/命令面板/平铺/工作区往返/Handoff Dock `released=true was_suspended=true restored=true`）。
- 追加（第二次「都做」）：多窗格渲染（每窗格独立 `WebView` + CPU 拼接，红/蓝分屏 `red=237428 blue=237286`）、查找滚动高亮（`count=3 index=0 scrollY=0` → `index=1 scrollY=949`）、`regression.sh` 普通/MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`（`workspace roundtrip (panes=2 focused=1)`）；M5 Windows 原生 `shell-launch.exe` 实跑 `example.com`（`non_blank=479564 complete=true title="Example Domain" exit=0`）、红色 data 页（`red=476118 exit=0`）、红/蓝两窗格恢复（`red=238400 blue=240000 panes=2 exit=0`）；修复 Windows 1.5× 缩放下半屏合成问题（`PhysicalSize::new(800,600)` + 固定离屏画布）。
- 追加（第三次「都做」：思考 + 先进经验 + 继续推进）：窗口真正上屏（`WindowPresenter` widget surface + `glBlitFramebuffer` + swap + 默认帧缓冲回读统计，WSL2 `bright=466096`、Windows `bright=466188`、红/蓝两窗格 `red=232800 blue=232800`）、输入路由（滚轮 `Scroll:76`、点击输入框 + 键入 `Typed:abc`）、`ab_glyph` 顶栏/HUD/面板文字、查找 DOM `<mark>` 高亮 `rect=(82,290,96,19)`、Handoff Dock 自绘 `highlight_pixels=2651 total_pixels=43200 bright=148`；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`；Windows 窗口实拍 `screenshots/03-shell-launch-windows-multipane.png`。
- 追加（自主推进）：动态画布 + 窗口缩放重排（`HeadlessTileContext::resize` 改为重建 `Generic` surface，`webview.resize` 触发重绘；WSL 1000×700 `present … total=700000`，Windows `MoveWindow` 1478×994 两窗格 `red=734566 blue=734566 exit=0`）、历史 `Alt+Left`/`Alt+Right`/`Ctrl+R` + `cmd:back`/`cmd:forward`（10 命令，`history back/forward can=true`、`reload pane=1`、`page url=…`）、悬停状态栏；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`。
- 追加（自主推进续）：事件驱动空闲循环（`WinitWaker` + `ControlFlow::Wait` + `ui_dirty` 按需合成 + 空闲 4ms 休眠；WSL2 交互空闲 CPU 2.60s→0.18s/3s、Windows 交互 8s CPU 9.39s→1.17s）、`Ctrl+Q` 退出、回归新增交互模式阶段（`LAUNCH_REGRESSION_EXIT=0` 普通/MCP）。
- 追加（「都做」批次）：IME 预编辑/候选框定位（`ime_composition` 状态机 + `set_ime_cursor_area`，Windows 真实 IME 事件验证）、Servo ContextMenu 自绘右键菜单、`arboard` 剪贴板/拖选/链接点击、`win-input-test.ps1` Windows 原生输入自动化；`cargo test --bin shell-launch` 2 passed；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`。
- 追加（「都做」续）：多窗格 GPU 合成（单一共享 GL 上下文 + 每窗格 FBO 纹理 `glBlitFramebuffer` + 透明 UI 叠加层着色器混合），WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`，Windows `example.com`/红蓝两窗格/1478×994 缩放/`win-input-test.ps1` 全部 `exit=0`，交互空闲 8s CPU 0.5s。
- 备注：仍保留的限制：无标签页/书签/历史 UI（只有键盘/命令面板后退前进）、WebGL external image 不可用（`connection()/adapter()` 返回 `None`）、窗口缩放后首帧统计可能为过渡帧、`<select>`/`<input type=file|color>`/`alert()`/权限条/tooltip 等其它 embedder control 未接、IME 候选窗未自绘（仅 `set_ime_cursor_area`，真实中文 IME 需人工验证）；RSS 增长已归因到 Servo `WebView::load()` 重载路径（上游，约 250–305KB/次）未做上游修复（观察项保持）；dependabot 试开 6 个 PR 后关闭并移除配置；已重打 tag：`human-shell` `v1.3.1`（`f70edca`）与根仓 `v3.7.1`（`8ca53c7`），Release 资产含 `shell-launch.exe`。
- 证据：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md) §5、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md)。

### 6.5 第五轮复查（2026-12-31，`human-shell` `v1.3.2`（`3eab9ca`）/ `servo-core` `ac59fd1`）

- 通过项：embedder controls（7 种）自绘叠加层 + Windows 输入法修正 + fork `0006`（`<select>` 只在 `blur` 时隐藏，CI 补丁链与 `fork/README.md` 同步）；历史/书签/标签页面板与快捷键 + `pending_nav` 守卫；`shell-launch` × `browse-graph` Spool→ingest→search 闭环（回归 `nodes=17 edges=16 ledger_seq=33`）；Linux `shell-launch` CI 构建 job + `SHA256SUMS.txt` + `tools/shell-launch/README.md`/`build-windows.ps1`；Windows `shell-launch.exe` 重建后 `win-input-test.ps1` 全流程 `exit=0`、`example.com`/红蓝两窗格/空闲 CPU 0.33s 复测通过。
- 备注：`WebView::load()` RSS 增长仍为上游观察项（未修）；`servo-core` #2 非媒体 CRASH 与 WPT 剩余子目录未继续；macOS 搁置口径不变。
- 证据：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md) §7、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §6、`human-shell/docs/DAILY_DRIVER.md` §4.9、`human-shell/tools/shell-launch/README.md`。

发布：`human-shell` tag `v1.3.2`（重打到 `254f7d2`）`release.yml` run `52984885609` **success**（`build-linux-shell-launch` 15m11s：Linux `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50781483 B、Windows `human-shell-x86_64-pc-windows-msvc.zip` 489887 B、`SHA256SUMS.txt`）；经 API 上传 `shell-launch.exe`（188578304 B，SHA256 `C12C5B72…ACAB4`，asset id 978712937）并验证下载（exe HTTP 206 `MZ`、tar.gz SHA256 与 `SHA256SUMS.txt` 一致）；根仓 `v3.7.2`（`f6e16d7`）tag 与 Release 已建。首次 tag 触发 run `52982734327` 在 `cargo build` 失败——servo 克隆在 human-shell 工作区内被 cargo 当作本仓 workspace 成员、继承 `workspace.package` 缺 `rust-version`；改为克隆到 `$RUNNER_TEMP/servo-build`（`254f7d2`）后复跑成功。

### 6.6 第六轮复查（2026-12-31，`human-shell` `v1.3.3` / 根仓 `v3.7.3`）

- 通过项：RSS 增长定位（非泄漏、GC 触发过懒）+ fork `0007` 修复（`handle_exit_pipeline_msg` 按 `JSGC_BYTES > 8 MiB` 触发 `JS_GC`），WSL/Windows fork 与 `servo-core`/`human-shell` CI 补丁链同步；`rss_probe.py PROBE_N=1500` 平台期 322→325 MB（修复前 331↔383 MB 锯齿、HWM 385 MB）；`soak.py` 120 s 80 轮 0 错误且 GC 回落；`servo-core` #2 复核（7 用例 6 as expected，仅 expected-TIMEOUT 归类差异；`window-open-nourl` 3/3 通过）；WPT batch11 57 测试 / 7 as expected，累计 71655 / 60078（83.8%）。
- 备注：`0007` 只在管线退出时主动 GC；macOS 仍搁置；未实现 API（batch11 各目录）属 Servo 上游范围。
- 证据：`servo-core/gate3/探针清单.md`（RSS 定位与修复段）、`servo-core/gate3/wpt-results.md`（batch11 / triage2 / nourl 行）、`servo-core/gate3/wpt-crash-triage.md`（非媒体 CRASH 复核）、`servo-core/fork/README.md`（12 个补丁）、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §7。

发布：`human-shell` tag `v1.3.3`（`d2ffbaa`）`release.yml` run `53027711815` **success**（`build-linux-shell-launch` 16m52s → `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50760786 B / SHA256 `4ad0f95a…7d25`；`build` → `human-shell-x86_64-pc-windows-msvc.zip` 489886 B；`release` job 生成并上传 `SHA256SUMS.txt` 215 B）；经 API 上传 `shell-launch.exe`（188569600 B，SHA256 `16ab906a…9546`，asset id `979976545`，Release id `505785186`，notes `C:/tmp/rel-hs-133.md`）；根仓 `v3.7.3`（`9034fcf`）tag 与 Release 已创建（Release id `505771913`，notes `C:/tmp/rel-root-373.md`）。

### 6.7 第七轮复查（2027-01-01，`human-shell` `v1.3.4` / 根仓 `v3.7.4`）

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
