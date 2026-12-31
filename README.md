# 个人人机共驾浏览器集群（Human-AI Co-Driving Browser）

> 一个人 + 一群 Agent 共用同一个浏览器集群：控制面 ACL 与租约、零拷贝原生壳层、本地因果浏览图谱
> 立项总书 v3.4 · 个人非商业 · Gate 0–3 全部通过（本机可验证部分）

## 目录

- [立项信息](#立项信息)
- [仓库结构](#仓库结构)
- [文档导航](#文档导航)
- [交付物](#交付物)
- [快速开始](#快速开始)
- [验收记录](#验收记录)
- [未做与边界](#未做与边界)
- [更新日志](#更新日志)
- [许可证](#许可证)

## 立项信息

| 项目 | 内容 |
| --- | --- |
| 项目名 | 个人人机共驾浏览器集群 |
| 版本 | v3.7（2026-12-31；立项总书 v3.4，个人非商业；三子仓 v1.3.0） |
| 仓库位置 | 工作区 `Human-AI Co-Driving Browser 工作区/` 下的 `co-driving-browser/`（本文件所在目录即根仓）；工作区根同级还有 `servo-core/`、`human-shell/`、`browse-graph/` 三个独立仓库，以及工作区级文档 `CoDriving-*.md` 与 `screenshots/` |
| 状态 | Gate 0（0a/0b/0c）、Gate 1、Gate 2 第 2 项、Gate 3（三仓）通过；Gate 2 第 1 项本机可验证部分通过（**macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**） |
| 交付形态 | 四个公开 GitHub 仓库 + 总书 / 审校报告 / 验收对照 / 复现命令 |
| 原则 | 不设预算、不设工期、不设人力；只回答三件事：值不值得做、能不能证伪、失败怎么退（总书 6.1） |

## 仓库结构

```text
Human-AI Co-Driving Browser 工作区/        ← 普通文件夹（不进 git）
├── CoDriving-交接全案-v3.6.md              # 总入口：铁律 / 架构 / 契约 / 验证 / 发布 / 验收清单 / 附录 / 每轮增量
├── CoDriving-进度总览.md                    # 项目进度总览（各门禁状态、测试规模、未做项）
├── CoDriving-验收对照.md                    # Gate 0–3 验收对照报告（判据 → 证据映射）
├── CoDriving-构建验收报告.md                # 交付概览 / 自动化验收 / 逐条清单 / 截图 / 复现命令
├── CoDriving-复查评估.md                    # 复查结论 / 复查清单 / 实测证据 / 就绪度 / 后续建议
├── CoDriving-第N个15小时自主工作计划.md      # 四个 15 小时轮次的计划（N = 一 / 二 / 三 / 四）
├── CoDriving-第N个15小时自主工作总结.md      # 四个 15 小时轮次的总结
├── screenshots/                            # 编号截图证据
├── co-driving-browser/                     ← 本仓（根仓：git）
│   ├── 00-总书/                            #   立项总书 v3.4 全文 + v3.2→v3.3 审校报告
│   ├── docs/ARCHITECTURE.md                #   集群架构总图与数据流
│   ├── README.md / CHANGELOG.md / LICENSE / CONTRIBUTING.md / SECURITY.md
│   ├── .github/                            #   ISSUE / PR 模板
│   └── .gitignore / .gitattributes
├── servo-core/                             # 项目一：浏览器内核与控制总线（独立仓库）
├── human-shell/                            # 项目二：原生桌面工作台与宿主外壳（独立仓库）
└── browse-graph/                           # 项目三：本地因果浏览图谱与记忆引擎（独立仓库）
```

> 工作区级文档 `CoDriving-*.md` 与 `screenshots/` 的编辑位置在工作区根（与 PdfDecomp 工作区一致）；本仓保留它们的**跟踪副本**（由 `C:/tmp/sync-docs.sh` 从工作区根同步，副本里的跨仓链接改写为 GitHub 绝对 URL），所以 GitHub 上也能读、也有历史。README 里工作区文档链接指向本仓副本，子仓链接指向对应 GitHub 仓库。四个仓库各自有 `README.md` / `CHANGELOG.md` 与探针清单。

## 文档导航

| 想知道什么 | 读这份 |
| --- | --- |
| 新接手，想一口气接管 | [`CoDriving-交接全案-v3.6.md`](CoDriving-交接全案-v3.6.md)（含一键接管 Master Prompt、铁律、架构、契约、附录） |
| 现在做到哪了 | [`CoDriving-进度总览.md`](CoDriving-进度总览.md) |
| 每条门禁判据的证据在哪 | [`CoDriving-验收对照.md`](CoDriving-验收对照.md) |
| 交付了什么、怎么构建、怎么验 | [`CoDriving-构建验收报告.md`](CoDriving-构建验收报告.md) |
| 独立复查结论与后续建议 | [`CoDriving-复查评估.md`](CoDriving-复查评估.md) |
| 每轮 15 小时的计划与结果 | `CoDriving-第一个/第二个/第三个15小时自主工作计划.md` 与 `-工作总结.md` |
| 立项依据与审校 | [`00-总书/`](00-总书/)、[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) |
| 版本变化 | [`CHANGELOG.md`](CHANGELOG.md) |

## 交付物

| 仓库 | 是什么 | 门禁状态 | 证据 |
| --- | --- | --- | --- |
| [`co-driving-browser`](https://github.com/xyykmkefke/co-driving-browser) | 立项总书 + 进度总览 + 验收对照 + 交接全案 | — | `00-总书/`、[`CoDriving-进度总览.md`](CoDriving-进度总览.md)、[`CoDriving-验收对照.md`](CoDriving-验收对照.md) |
| [`servo-core`](https://github.com/xyykmkefke/servo-core) | 项目一 · 多进程浏览器内核与控制总线（Servo v0.9.0 fork） | Gate 0a/0b/0c、Gate 1、Gate 3（B1–B18）✔ | [`servo-core/gate3/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate3/探针清单.md) |
| [`human-shell`](https://github.com/xyykmkefke/human-shell) | 项目二 · 零拷贝原生桌面工作台与宿主外壳 | Gate 2 第 1 项 ◑（本机可验证部分）、Gate 3 D1–D14 ✔ | [`human-shell/docs/gate3-探针清单.md`](https://github.com/xyykmkefke/human-shell/blob/main/docs/gate3-探针清单.md) |
| [`browse-graph`](https://github.com/xyykmkefke/browse-graph) | 项目三 · 本地优先因果浏览图谱与开放格式记忆引擎 | Gate 2 第 2 项 ✔、Gate 3 T1–T8 ✔ | [`browse-graph/docs/gate3-探针清单.md`](https://github.com/xyykmkefke/browse-graph/blob/main/docs/gate3-探针清单.md) |

**最小端到端**（总书 6.4）：真实 Servo 语义树 → `servo-core/tools/emit_spool.py` → Spool → 真 `bg-cli ingest` → `ledger.jsonl` + CAS + FTS5 → `bg-cli search 语义树` 命中（2026-12-28 跑通）。

## 快速开始

以下命令在**工作区根目录**（`Human-AI Co-Driving Browser 工作区/`，即四个仓库的上一级）执行；WSL2 与 Windows 双平台，Windows 构建脚本在 `C:\tmp\*.bat`，target 在 D 盘：

```bash
# 单元/集成测试（WSL2）
cd servo-core   && cargo test --offline --workspace -j 4
cd human-shell  && cargo test --offline --workspace -j 4
cd browse-graph && cargo test --offline --workspace -j 4

# 真实 Servo 端到端（WSL2；详见 servo-core/gate3/REPRO.md）
cd servo-core/gate3/servo-bridge && python3 e2e_drive.py
```

复现命令与预期输出：[`servo-core/gate3/REPRO.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate3/REPRO.md)；各仓 README 的「快速开始」小节。

## 验收记录

| 门禁 | 状态 | 证据 |
| --- | --- | --- |
| Gate 0a / 0b / 0c | ✔ 通过（含 macOS C2 via CI） | `servo-core/gate0a/探针清单.md`、`gate0b/探针清单.md`、`gate0c/探针清单.md` |
| Gate 1 | ✔ 通过（G1–G5，含 fork 原生 `SetTrustedInputValue`） | `servo-core/gate1/探针清单.md` |
| Gate 2 第 2 项（`browse-graph`） | ✔ 通过（双模检索 p50 9.18ms / p95 10.55ms、域 ACL + 防注入 MCP、删库重建 `missing_cas=0`） | `browse-graph/docs/gate2-探针清单.md` |
| Gate 2 第 1 项（`human-shell`） | ◑ 本机可验证部分通过（S1–S7、S9、S8 Linux fcitx5/ibus；**macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**） | `human-shell/docs/gate2-探针清单.md` |
| Gate 3（`servo-core` 侧） | ✔ 通过（B1–B18） | `servo-core/gate3/探针清单.md` |
| Gate 3（`human-shell` 侧） | ☑ 通过（D1–D14，本机可验证部分） | `human-shell/docs/gate3-探针清单.md` |
| Gate 3（`browse-graph` 侧） | ✔ 通过（T1–T8） | `browse-graph/docs/gate3-探针清单.md` |

测试规模（2026-12-31）：`servo-core` 41 passed（Linux）/ 40 passed（Windows，`zenith-shm` 1 项 `cfg(target_os = "linux")`）、`human-shell` 39 passed、`browse-graph` 24 passed；三仓 `cargo fmt --check` 0 差异 / `cargo clippy -D warnings` 0 警告（WSL2 与 Windows 原生各复跑一遍）；CI 最近一次全 success（三仓 `linux-tests`/`windows-tests`/`audit`/`coverage`；`servo-core` `wpt-smoke`/`b14-macos-servo-bridge`；`coverage` 行覆盖 72.6% / 96.1% / 72.8%，门槛 70/90/70；三仓 `release.yml` 已接入 tag `v*` 与 dispatch）。端到端（WSL2 6 脚本 + 真实站点 5 流程 + Windows 原生 7 项）全 `EXIT=0`；第四轮新增：`human-shell/tools/shell-launch` M1–M5（M1 `example.com` → `frames=15620 non_blank=479931 complete=true title="Example Domain" exit=0`；M2–M4 含每窗格独立 WebView 多窗格合成与查找滚动高亮 `regression.sh` `LAUNCH_REGRESSION_EXIT=0`：查找 `count=3 index=0` → `index=1 scrollY=949`、红/蓝分屏 `red=237428 blue=237286`、工作区往返 `panes=2 focused=1`、Handoff Dock `released=true restored=true`；M5 Windows 原生 `shell-launch.exe` `example.com` → `non_blank=479564 complete=true title="Example Domain" exit=0`、红色 data 页 `red=476118 exit=0`、红/蓝两窗格 `red=238400 blue=240000 panes=2 exit=0`；续做：`WindowPresenter` 窗口真正上屏（`present frames=… size=800x600 bright=… total=480000`）、鼠标滚轮/点击/键盘输入路由（`Scroll:76`/`Typed:abc`）、`ab_glyph` 顶栏/HUD/面板文字、DOM `<mark>` 查找高亮 `rect=(82,290,96,19)`、Dock 自绘 `highlight_pixels=2651 total_pixels=43200`，Windows 窗口实拍 `screenshots/03-shell-launch-windows-multipane.png`）、`servo-bridge` `navigate` 等待策略修复（`NAVWAIT_OK` / `REALNAV_OK` / `AGENT_QUICKSTART_OK`）、`soak.py` 长时基线（121s / 74 轮 0 错误；RSS 归因：仅 semantic 0 增长、每轮 navigate ≈305KB/轮 → Servo `WebView::load()` 重载路径）。完整明细见 [`CoDriving-进度总览.md`](CoDriving-进度总览.md)、[`CoDriving-验收对照.md`](CoDriving-验收对照.md) 与 [`CoDriving-构建验收报告.md`](CoDriving-构建验收报告.md)。

## 未做与边界

- **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**：原生拼音、Seatbelt 沙箱等 macOS 项不再跟进（Linux `fcitx5` / `ibus` 已在 WSL2 Xvfb 通过，Windows 原生已通过）。
- 验证码自动求解（不做；按人机共驾协议转人工接管 `Handoff-Suspended` → `handoff.release`）。
- 全量 WPT：已跑全量 `dom/`（865 测试）、`html/` 子集（1821 测试）、`html/semantics`（3208）、`html/canvas`（4099）、`html/browsers`（841）与 `html/` 小目录（614）；`js-misc` 合集（`fetch`/`workers`/`encoding`/`streams`/`FileAPI`/`IndexedDB`/`WebCryptoAPI`/`pointerevents`/`resize-observer`/`intersection-observer`/`selection`/`focus`）4995 测试（4647 as expected）；`css/` 14 个代表目录全过/近全过（`css-color`/`css-variables`/`css-cascade`/`selectors`/`css-grid`/`css-backgrounds`/`css-writing-modes`/`css-ui`/`css-transforms` `EXIT=0`）；`css/` 其余 72 个目录（batch4）20910 测试（16765 as expected，40 个目录 `EXIT=0`），`css/` 全量 86 目录合计 35148 测试、30925 as expected（88%）；另跑 `referrer-policy` 1483（全过）、`svg` 1594、`content-security-policy` 958、`mathml` 630、`navigation-api` 534、`service-workers` 336、`shadow-dom` 390（fork 0004+0005 后 390/390，见 `servo-core/gate3/wpt-crash-triage.md`）、`mixed-content` 388（366）、`scroll-animations` 288（25）、`speculation-rules` 551（30）、`wasm` 626（全过）、`webaudio` 358（350）等；batch5–8 再跑完其余顶层目录（`wpt-results.md` 逐目录表，含 `webgl` 29（2）、`webcodecs` 364（5）、`webnn` 610（93）、`webtransport` 151（0）、`encrypted-media` 100（0）、`media-source` 99（1）、`webauthn` 56（47）、`fedcm` 82（79）、`contenteditable`/`geolocation`/`import-maps`/`inert`/`permissions`/`uievents`/`urlpattern`/`visual-viewport` 等 10 个目录 `EXIT=0`），**累计 71655 测试、60078 as expected（83.8%）**；batch10（21 个剩余顶层目录，15 个有测试 + 6 个无 WPT 测试）新增 485 测试 / 161 as expected（`cookiestore` 76/76、`accessibility` 60/59、`acid` 3/3、`cssom` 2/2、`print` 1/1；低分集中在 `ai` 5/200、`connection-allowlist` 9/90、`js-self-profiling` 0/28）；batch11（剩余 16 个顶层目录，`web-extensions/` 无测试）新增 57 测试 / 7 as expected（`deprecation-reporting`、`intervention-reporting`、`timing-entrytypes-registry` 全过；`background-fetch`、`content-index`、`payment-method-manifest`、`periodic-background-sync`、`screen-details` 等未实现 API 为主），无 CRASH·TIMEOUT；`servo-core` #2 非媒体 CRASH 复核 7 用例 6 as expected（仅 `dom/xpath-evaluation-detached-nodes.html` 为 expected-TIMEOUT 归类差异，`window-open-nourl.html` 3/3 `EXIT=0`）；失败归因见 `servo-core/gate3/wpt-results.md` 与追踪 issue [servo-core#1](https://github.com/xyykmkefke/servo-core/issues/1)（未实现 API）、[#2](https://github.com/xyykmkefke/servo-core/issues/2)（CRASH/挂起，含上游 servo/servo#43998 根因与 fork 补丁 `0004`）、[#3](https://github.com/xyykmkefke/servo-core/issues/3)（覆盖扩展）。
- Storage Buckets API：Servo 上游未实现（`navigator.storageBuckets is undefined`），非本项目回归。
- `cargo fmt --check` / `cargo clippy`：三仓已全部 0 差异 / 0 警告，CI 已加 `cargo fmt --check` 门禁。

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

## 参考与致谢

- 架构总图与数据流：[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)；子仓架构：[`servo-core/docs/ARCHITECTURE.md`](https://github.com/xyykmkefke/servo-core/blob/main/docs/ARCHITECTURE.md)、[`human-shell/docs/ARCHITECTURE.md`](https://github.com/xyykmkefke/human-shell/blob/main/docs/ARCHITECTURE.md)、[`browse-graph/docs/ARCHITECTURE.md`](https://github.com/xyykmkefke/browse-graph/blob/main/docs/ARCHITECTURE.md)。
- 致谢：[Servo](https://servo.org/)（浏览器引擎，`servo-core` 派生补丁按 MPL-2.0）、[Web Platform Tests](https://github.com/web-platform-tests/wpt)（兼容性测试集）、[winit](https://github.com/rust-windowing/winit)、[surfman](https://github.com/servo/surfman)、[SQLite FTS5](https://www.sqlite.org/fts5.html)、[jieba-rs](https://github.com/messense/jieba-rs)。

## 许可证

[MIT](LICENSE) © 2026 Human-AI Co-Driving Browser。
`servo-core/gate*/` 与 `servo-core/fork/` 中派生自 Servo 的补丁按 MPL-2.0 处理，见 [`servo-core/NOTICE`](https://github.com/xyykmkefke/servo-core/blob/main/NOTICE)。

内容由AI生成

---
AIGC:
  Label: "1"
  ContentProducer: 001191340100MA8QP9WJ5400000
  ProduceID: cca8523b-7473-4501-a25b-4e8e18ed81ff:f0c7afec-9ba5-424a-abf0-bb1c994a6763
  ReservedCode1: ""
  ContentPropagator: 001191340100MA8QP9WJ5400000
  PropagateID: cca8523b-7473-4501-a25b-4e8e18ed81ff:f0c7afec-9ba5-424a-abf0-bb1c994a6763
  ReservedCode2: ""
---
