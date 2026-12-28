# 个人人机共驾浏览器集群 · 工作目录

**版本**：v3.4（个人非商业立项定稿）· 2026-12-26
**状态**：已立项 ✔　｜　**Gate 0a 通过 ✔**（详 [`servo-core/gate0a/探针清单.md`](servo-core/gate0a/探针清单.md) §9/§10）　｜　**Gate 0b 通过 ✔**（B0–B4，详 [`servo-core/gate0b/探针清单.md`](servo-core/gate0b/探针清单.md) §7）　｜　**Gate 0c 通过 ✔**（C0–C4 全过，含 macOS C2 via CI：详 [`servo-core/gate0c/探针清单.md`](servo-core/gate0c/探针清单.md) §8/§9/§10）→ **Gate 0 全通**

个人非商业项目 —— 不设预算、不设工期、不设人力；只回答三件事：值不值得做、能不能证伪、失败怎么退（总书 6.1）。

## 目录

| 路径 | 是什么 | 先读 |
| --- | --- | --- |
| `00-总书/` | 集群立项总书 v3.4（全文） + v3.2→v3.3 审校报告 | 总书 → 附录 → 报告 |
| [`servo-core`](https://github.com/xyykmkefke/servo-core) | 项目一 · 引擎内核与控制总线（L0/L1） | [立项说明书.md](https://github.com/xyykmkefke/servo-core/blob/main/立项说明书.md) |
| [`human-shell`](https://github.com/xyykmkefke/human-shell) | 项目二 · 零拷贝原生桌面工作台与宿主外壳（L2） | [立项说明书.md](https://github.com/xyykmkefke/human-shell/blob/main/立项说明书.md) |
| [`browse-graph`](https://github.com/xyykmkefke/browse-graph) | 项目三 · 本地因果浏览图谱与开放记忆引擎（L3） | [立项说明书.md](https://github.com/xyykmkefke/browse-graph/blob/main/立项说明书.md) |

## 文件

- [`STATUS.md`](STATUS.md) —— 项目进度总览：各门禁状态、测试规模、未做项与下一步建议
- [`ACCEPTANCE.md`](ACCEPTANCE.md) —— Gate 0–3 验收对照报告：判据 → 证据映射，区分本机已验证与外部环境待验
- `00-总书/个人人机共驾浏览器集群-立项总书-v3.4.md` —— 完整总书：三仓库边界、五项冻结契约、三个立项说明书、四道门禁、个人非商业立项定稿（第六部分）、已核实主张（附录）
- `00-总书/审校报告-v3.2→v3.3.md` —— 47 条修订（原文 → 依据 → 修正），21 条已核实、5 条建议
- `servo-core/立项说明书.md`、`human-shell/立项说明书.md`、`browse-graph/立项说明书.md` —— 各项目分册（总书对应部分 + 契约/门禁索引 + 第一件事）

## 远端（GitHub · 私有）

四个仓库，四个 git 根：根目录本身是 `co-driving-browser`，三个项目目录各自独立成仓（根仓 `.gitignore` 忽略它们）。

| 仓库 | 本地位置 | 内容 |
| --- | --- | --- |
| `xyykmkefke/co-driving-browser` | 根目录 | README + `00-总书/` |
| `xyykmkefke/servo-core` | `./servo-core` | 项目一分册 + README |
| `xyykmkefke/human-shell` | `./human-shell` | 项目二分册 + README |
| `xyykmkefke/browse-graph` | `./browse-graph` | 项目三分册 + README |

先均建为 **private**；按立项书定位它们是三块独立开源仓，待 Gate 0a 通过后再转 public（转公开时先补 LICENSE / MPL-2.0 头注，见总书 6.5）。

## 现在的状态

| 项 | 状态 |
| --- | --- |
| 立项 | 通过（个人非商业，v3.4） |
| 第一件事 | **Gate 0a 通过**（2026-12-27）——无窗口缓存驻留全通（[`gate0a/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate0a/探针清单.md) §7/§9/§10）；**Gate 0b 通过**（2026-12-27）——B0/B1 0px 几何等价、B2 DisplayList 截断绘制归零、B3/B4 令牌双缓冲 SHM + 违约写槽 0 panic（[`gate0b/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate0b/探针清单.md) §7）；**Gate 0c ✔ 通过**：C1b ✔、C3 ✔（fork 版）、C4 ✔（fork 版，p95 80 ms）、**C2 macOS Seatbelt ✔（CI，GitHub Actions macOS 26 arm64）** → **Gate 0 全通** |
| 第二件事 | **Gate 1 ✔ 通过**（2026-12-28）：G1（ACL 矩阵）、G2（写三元组/幂等/lease 抢占）、G3a（SessionPolicy/TrustedInputValue）、G3b（fork 原生 `SetTrustedInputValue` 入口，提交 `21bcc1547`）、G4（入口脱敏）、G5（Rust SpoolWriter → 真 `bg-cli` 闭环）全过，详 [`servo-core/gate1/探针清单.md`](servo-core/gate1/探针清单.md) |
| 第三件事 | **Gate 2 第 2 项 ✔ 通过**（2026-12-28，`browse-graph`）：`jieba-rs` 双模分词 + FTS5 三级检索，10,000 节点混合数据集 `p50=9.184ms` / `p95=10.549ms`（目标 `<15ms` / `<30ms`）；只读 MCP `browse-graph-mcp`（令牌认证 + 域级 ACL + 审计 + 防注入定界/截断）；删库后全量灾备重建 `missing_cas=0`，详 [`browse-graph/docs/gate2-探针清单.md`](browse-graph/docs/gate2-探针清单.md)。**Gate 3（`browse-graph` 侧）✔ 通过**（2026-12-28）：`text_simhash` 近重复聚类、`browse-graphd` 守护进程、Spool 混沌回归（截断/坏行/CRC 不越过 ack、`GAP_MARKER`、`producer_epoch` 回退、幂等重放）、开放格式导出 `bg-cli export`、完整性校验 `bg-cli verify`、MCP 只读聚合工具 `list_gaps`/`graph_stats`，详 [`browse-graph/docs/gate3-探针清单.md`](browse-graph/docs/gate3-探针清单.md)。**Gate 2 第 1 项（`human-shell`）◑ 进行中**：三段式坐标 / 平铺 / IME 状态机 / 页内查找 / `<select>` 浮层 / 逐 WebView 帧调度器 / Keychain 来源绑定已落盘并通过 10 个单元测试；S9 直接 `RenderingContext` 接线已由独立 workspace `tools/shell-servo-smoke` 在 WSL2 Xvfb 与 Windows 原生（surfman WGL）实跑通过（winit 0.30 事件循环 + `shell-compositor` 合成面/GPU Fence + 真实 Servo `WebView`，WSL2 `frames=9700 fences_ok=9700`、回读 `red=477474`、`APP_EXIT=0`；Windows `frames=7300 fences_ok=7301`、回读 `red=478239`、`APP_EXIT=0`；WSL2 追加真实 GL Fence 与 4 窗格 GPU 合成 pass `gl_fences_ok=3540`、`composite_red=119377 composite_green=120000 composite_blue=120000 composite_yellow=120000`、`panes=5 active_surfaces=4`、`APP_EXIT=0`），详 [`human-shell/docs/gate2-探针清单.md`](human-shell/docs/gate2-探针清单.md)；S8 Linux `fcitx5` 部分已通过（WSL2 Xvfb + fcitx5 5.1.7 + pinyin + winit XIM：`ime commit="你好"`、候选窗 `367x58+100+110` 与 `set_ime_cursor_area((100,100),(2,20))` 一致）；macOS 原生拼音与真实 GPU 硬件上的合成验证待对应平台。**Gate 3（`human-shell` 侧）☑ 通过（本机可验证部分）**（2026-12-28）：`Handoff Dock` 接管/外部逃生舱、`Split & Delegate`、租约感知 `Cold-Evicted` 内存仲裁与背压、命令面板模糊检索活跃/冷驱逐会话、`ShellSession` 无头壳层接线与合成面 attach/detach/GPU Fence、`shell-compositor` 显存预算/HeadlessNoOp 回退/GPU Fence、Stylo 规则切换器与遥测 HUD、工作区保存/恢复（平铺树 + 窗格元数据）（`shell-hud` 5 + `shell-app` 6 + `shell-compositor` 3 + `shell-tiling` 4 等共 24 个单元测试）；`tools/winit-smoke` 在 WSL2 Xvfb X11 与 Windows 原生窗口创建真实 winit 0.30 窗口、经 xdotool 注入键事件驱动分割/关闭/命令面板并完成合成面 `present`/`wait_fence`（WSL2 `frames=3113051 fences_ok=3113051`、Windows `frames=347168 fences_ok=347168`，exit 0），经 `browserd-mcp` 控制面 `session.create` → `navigate` → `semantic.get_tree` 驱动真实 Servo `WebView`（`load_status=Complete`、13 节点、`password=[REDACTED]`、`leaked=false`），并完成 Agent 越域 `-32007` → `Handoff Dock` 真实 winit 浮窗（X11 窗口树可观测）→ 人类释放 → `handoff.release`（`released=true, was_suspended=true`）→ 恢复 `Human-Owned` 闭环，详 [`human-shell/docs/gate3-探针清单.md`](human-shell/docs/gate3-探针清单.md)；浮窗用 surfman widget surface + GL 自绘内容（清屏 + 顶部/左侧高亮条，`gl.read_pixels` 回读校验：WSL2 Xvfb `highlight_pixels=4920 total_pixels=43200`、Windows 原生 `highlight_pixels=7440 total_pixels=97200`，`APP_EXIT=0`）、真实 GPU 合成未验证。**Gate 3（`servo-core` 侧）✔ 通过**（2026-12-28）：`browserd-mcp` 完整控制面适配器（契约二 ACL 矩阵全方法域、写三元组/幂等/抢占/失败重试、出口 PEP + `Handoff-Suspended` + `handoff.release`、出口脱敏 Spool → 真 `bg-cli` 闭环、审计日志）+ `zenith-arbiter`（租约感知 `Cold-Evicted` 内存仲裁与 `-32008` 背压）+ `zenith-shm`（违约写槽丢帧/安全事件/强杀信号；Linux 真实 `memfd` 双映射 + `rkyv` 归档校验）+ `zenith-pool`（真实子进程强杀轮换 + `producer_epoch`/`GAP_MARKER`）+ `bin/chaos-suite`（5 场景系统级混沌套件，实跑 `5/5 PASS`）+ 适配器 ↔ 子进程池联动（`session.create` 取 Worker、`lease.preempt` 强杀轮换）+ MCP 协议兼容 + SHM 帧校验与强杀轮换联动 + `gate3/servo-bridge` 在 WSL2 与 Windows 上驱动真实 Servo `WebView`（`navigate` 回填真实标题/正文、`step_action` 在真实 WebView 执行 JS 并触发 DOM 变更、`semantic.get_tree` 返回真实无障碍节点并脱敏、多进程内容子进程、Spool → 真 `bg-cli` 闭环）+ `RealContentPool`/`pool-ctl` 管理真实 Servo Content Worker（Linux/WSL2 与 Windows 强杀轮换 + 新进程拉起）+ WPT 核心子集 19 测试全过（全目录：`dom/nodes` 453 测试 450 通过 + 3 个 `NodeList` debug 超时，`--timeout-multiplier 4` 重跑 3 个全部通过；`dom/events` 218 测试 217 通过 + 1 个 GamepadEvent 未实现；`html/dom` 391 测试全过、`dom/collections` + `dom/abort` + `dom/traversal` + `dom/ranges` 118 测试全过、`dom/lists` + `dom/observable` + 6 个顶层 dom 测试 62 个中 61 通过 + 1 个预期 TIMEOUT 被记为 CRASH）+ 常访问站点公开页基线（docs.rs / baidu.com / bing.com / example.com 均 `Complete`），详 [`servo-core/gate3/探针清单.md`](servo-core/gate3/探针清单.md) |
| 代码 | `servo-core/gate0a/`、`gate0b/`、`gate0c/`、`gate1/` 已有探针清单与实测记录；`servo-core/crates/zenith-ipc` + `bin/browserd-mcp-test` 已落盘；fork 版 0a/0b 探针与补丁在工作区外 `C:/tmp/g0-fork/`（分支 `gate0a-p6p7`，最新 `a0d9025ef`）；0c/G3b 的 Linux 构建在 WSL2 ext4 `/root/g0c/servo`（同分支，最新 `21bcc1547`）；`browse-graph` 最小端到端已跑通（`c9d073f`） |
| 并行/依赖 | `browse-graph` 可并行开工；`human-shell` 的启动条件是 Gate 0 通过（已满足）；下一步 Gate 2 |

## 最小端到端（别忘）

非商业项目最贵的是动机：先打通「打开一页 → 语义树 → Spool → `ledger.jsonl` → `bg-cli` 能查」，可以丑（总书 6.4）。**2026-12-28 已用真实 Servo 语义树跑通**（`servo-core/tools/emit_spool.py` → `browse-graph` 真 `bg-cli.exe`；ingest 3 事件 / 2 VisitNode / 1 因果边，`search 语义树` 命中，幂等与 rebuild 通过）；此前 `browse-graph` 的合成样本闭环见 `browse-graph/README.md`。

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
