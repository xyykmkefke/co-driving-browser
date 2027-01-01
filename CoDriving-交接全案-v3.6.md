# 个人人机共驾浏览器集群 · 交接全案 v3.6

> **这是什么**：把「个人人机共驾浏览器集群（Human-AI Co-Driving Browser）」从零到当前状态的全部事实压在一份文档里——定位、铁律、架构、契约、验证、发布、验收清单、附录，外加三个 15 小时轮次的增量章。新接手的人或 Agent 只读这一份就能接管。
> **对应版本**：根仓 `v3.7.1`、`human-shell` `v1.3.1`、`servo-core` / `browse-graph` `v1.3.0`（2026-12-31）。
> **规则**：只写**已实测**的结果；未验证项明确标注；细节证据以各仓 `gate*/探针清单.md`、`gate3/wpt-results.md`、`gate3/REPRO.md` 为准。
> **维护**：每完成一轮 15 小时自主工作，追加一章「增量」并同步版本号与验收清单。

## 目录

- [1. 一键接管 Master Prompt](#1-一键接管-master-prompt)
- [2. 设计铁律（不可违反）](#2-设计铁律不可违反)
- [3. 架构地图](#3-架构地图)
- [4. 契约（控制面 / 数据面 / 格式）](#4-契约控制面--数据面--格式)
- [5. 验证与复现](#5-验证与复现)
- [6. 发布与版本](#6-发布与版本)
- [7. 验收清单](#7-验收清单)
- [8. 附录](#8-附录)
- [9. 增量章 · 第一个 15 小时](#9-增量章--第一个-15-小时)
- [10. 增量章 · 第二个 15 小时](#10-增量章--第二个-15-小时)
- [11. 增量章 · 第三个 15 小时](#11-增量章--第三个-15-小时)

---

## 1. 一键接管 Master Prompt

> 把下面整段贴给新接手的 Agent（或人），它即可在不知道任何历史的情况下继续工作。

```text
你在接手「个人人机共驾浏览器集群（Human-AI Co-Driving Browser）」项目，工作区在
`C:\Users\ASUS\Desktop\Human-AI Co-Driving Browser 工作区`（普通文件夹，本身不进 git）：
  - 工作区根：`CoDriving-*.md`（交接全案 / 进度总览 / 验收对照 / 构建验收报告 / 复查评估 / 三份计划+总结）与 `screenshots/`
  - 四个独立 git 仓（同级子目录，均 main 唯一分支、同步 origin/main、PUBLIC）：
    `co-driving-browser/`（根仓：README / CHANGELOG / 00-总书 / docs / .github）、`servo-core/`、`human-shell/`、`browse-graph/`

第一步，按顺序读这几份（1–4 在工作区根，5 在 servo-core/）：
  1) CoDriving-交接全案-v3.6.md（本文件，全部事实）
  2) CoDriving-进度总览.md（门禁状态 / 测试规模 / 未做项）
  3) CoDriving-验收对照.md（Gate 0–3 判据 → 证据映射）
  4) CoDriving-第三个15小时自主工作计划.md 与 -工作总结.md（最近一轮的做法与结果）
  5) servo-core/gate3/wpt-results.md、servo-core/gate3/REPRO.md、servo-core/fork/README.md

工作纪律（不可违反）：
  - 只记录**已实测**结果，不虚报；没跑的写「未验证」并说明原因。
  - 每完成一项就更新文档 → 提交 → 推送；推送统一用 `bash C:/tmp/push-all.sh`
    （本机 DNS 对 github.com 间歇污染，直连 git push 常失败；脚本带 curloptResolve 重试）。
  - WSL 发行版 `Ubuntu2Test`：/root/g3/{servo-core,human-shell,browse-graph} 是工作副本，
    /root/g3/bin/{servoshell,servo-bridge,browserd-mcp,bg-cli} 是保留的二进制；
    /root/g0c/servo 是 Servo 检出（已打 fork 0004/0005 两个提交，编译很贵，别轻易删）。
    WSL 命令写成脚本放 C:/tmp/ 再 `wsl -d Ubuntu2Test -- bash /mnt/c/tmp/<file>`，避免管道乱码。
  - Windows 构建 target 在 D:/capy-build/（C: 不写大缓存）；跑 python 加 PYTHONUTF8=1。
  - 不要用 git -c user.name/--author；不要 git reset --hard / checkout -- / clean；
    不要 amend 已推送提交；不要 kill 用户自己的 pdfdecomp / lineagefs cargo 进程。
  - 不要动 `C:/Users/ASUS/.capy/work`（多线程共享 scratch）。

当前状态（2026-12-31）：根 v3.7.1 / human-shell v1.3.1 / servo-core、browse-graph v1.3.0；Gate 0/1/2 第 2 项/Gate 3 三侧通过，
Gate 2 第 1 项为本机可验证部分通过；**macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS）**；
WPT 累计 71598 测试 / 60071 as expected（83.9%）；三仓测试 41/39/24 passed；
servo-core 三个追踪 issue：#1 未实现 API、#2 CRASH/挂起、#3 覆盖扩展。

下一步候选（按优先级）：继续 WPT 剩余顶层目录（batch10 已跑完，21 个目录中 15 个有测试、6 个无 WPT 测试，累计 71598 / 60071 = 83.9%）；
三仓测试继续加边界用例；如需重编 servoshell 见 §5。
```

---

## 2. 设计铁律（不可违反）

1. **只记录已实测**：文档里每个结论都要有命令 / 日志 / 测试名 / CI run 号 / commit 支撑；失败与未验证如实写。
2. **人机共驾**：验证码/人机挑战**不自动求解**——Agent-Owned 会话遇到挑战标记自动挂起为 `Handoff-Suspended`（`-32005`），由人类 `handoff.release` 接管后手动完成。
3. **Agent 最小权限**：Agent 只能操作白名单会话的 `session.create/navigate/step_action/lease.acquire/lease.renew` 与只读 `semantic.get_tree/session.list`；越域导航 → `-32007` + 挂起；Graph 角色一律拒绝；无令牌/伪造令牌 `-32001`。
4. **出口脱敏**：`mask_secrets`（密码 / Token / Bearer / `sk-` / 卡号 / Cookie 头）用于语义树与 `session.list`；Spool 写入前经 `filter_page`（`password=` 掩码、`utm_*`/敏感 query 去除、`no-archive` 域只写 `redacted`）；受信任输入的值在语义树里为 `[TRUSTED_INPUT]`。明文密码 0 命中是硬验收。
5. **写操作三要素**：`(session_id, lease_epoch, request_id)` 幂等；缺 `request_id` 或 epoch 过期 → `-32003`；`lease.preempt` 递增 epoch 并清空待执行动作队列；失败写操作撤销幂等占位以便重试。
6. **租约感知内存仲裁**：超预算只按 LRU 驱逐 `Detached-Semantic` / `Frozen-Suspended` 且 `Unowned` 的会话；**严禁**驱逐 `Attached-Visible` / `Handoff-Suspended` / 活跃 `Agent-Owned`；全为活跃任务时返回 `-32008 ResourceExhausted` 且不提交驱逐。
7. **SHM 帧校验**：双缓冲槽 `SlotReady`/`SlotRelease`，主进程只从私有副本校验长度上限 / CRC32 / `schema_hash`；违约丢帧 + 安全事件 + **不 panic**；连续 N 次违约触发强杀轮换（`producer_epoch` 递增、写 `GAP_MARKER`）。
8. **上游补丁最小化**：fork 只保留 10 个补丁（见 §4.5），不修 Servo 上游未实现的规范；WPT 失败主体属上游，只在 `wpt-results.md` 与 issue 记录。
9. **磁盘纪律**：C: 不写大缓存（Windows target 在 `D:/capy-build/`）；构建前跑 `C:\tmp\disk-guard.ps1`；WSL 编译 target 用完可删（保留 `/root/g3/bin/*`）。
10. **平台范围**：**macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**；已有 macOS CI workflow 保留但不作为验收项。验证码自动求解不做。Storage Buckets API 属 Servo 上游未实现。
11. **文档同步闭环**：结果 → 对应 `探针清单.md` / `wpt-results.md` / `REPRO.md` → 工作区文档（进度总览 / 验收对照 / 计划与总结）→ 跑 `bash C:/tmp/sync-docs.sh`（把工作区根 `CoDriving-*.md` + `screenshots/` 同步进根仓跟踪副本、改写跨仓链接、提交并推送）→ 根仓 CHANGELOG。

---

## 3. 架构地图

```mermaid
flowchart LR
  subgraph human["人类（Human-Owned）"]
    H[human-shell<br/>winit 窗口 / 平铺 / Handoff Dock / 命令面板 / IME]
  end
  subgraph agent["Agent（Agent-Owned）"]
    A[MCP 客户端<br/>browserd-mcp 控制面]
  end
  subgraph core["servo-core"]
    M[browserd-mcp<br/>ACL / 幂等 / 审计 / 出口 PEP]
    AR[zenith-arbiter<br/>租约感知冷驱逐]
    SH[zenith-shm<br/>双缓冲 + CRC32 校验]
    PO[zenith-pool<br/>RealContentPool / 强杀轮换]
    BR[gate3/servo-bridge<br/>真实 Servo WebView 驱动]
    SV[Servo v0.9.0 fork<br/>+10 补丁]
  end
  subgraph graph["browse-graph"]
    SP[Spool 事件<br/>脱敏 / CRC32]
    ING[graph-ingest → ledger.jsonl + CAS]
    IDX[graph-index<br/>FTS5 三级检索]
    GM[graph-mcp<br/>只读 / 域 ACL / 防注入]
  end
  H -->|控制面 JSON-RPC / MCP| M
  A -->|MCP tools/call| M
  M --> AR
  M --> PO
  M --> SH
  M --> BR
  BR --> SV
  M -->|脱敏 Spool| SP
  SP --> ING --> IDX
  GM --> IDX
  H -.handoff.release / lease.preempt.-> M
```

| 仓库 | 角色 | 主要 crate / 二进制 | 探针证据 |
| --- | --- | --- | --- |
| `co-driving-browser`（根仓，`co-driving-browser/`） | 总书 + README/CHANGELOG + 架构图（工作区级文档在工作区根） | — | `co-driving-browser/00-总书/`、[`CoDriving-进度总览.md`](CoDriving-进度总览.md)、[`CoDriving-验收对照.md`](CoDriving-验收对照.md) |
| `servo-core` | 项目一：浏览器内核与控制总线 | `browserd-mcp`、`chaos-suite`、`zenith-ipc`、`zenith-arbiter`、`zenith-pool`、`zenith-shm`、`gate3/servo-bridge`、`fork/` | [`servo-core/gate3/探针清单.md`](https://github.com/xyykmkefke/servo-core/blob/main/gate3/探针清单.md)（B1–B18）、`gate0a/0b/0c/1/` |
| `human-shell` | 项目二：原生桌面工作台与宿主外壳 | `shell-app`、`shell-compositor`、`shell-hud`、`shell-ime`、`shell-tiling`、`shell-widgets`、`tools/winit-smoke`、`tools/shell-servo-smoke` | [`human-shell/docs/gate2-探针清单.md`](https://github.com/xyykmkefke/human-shell/blob/main/docs/gate2-探针清单.md)（S1–S9）、[`human-shell/docs/gate3-探针清单.md`](https://github.com/xyykmkefke/human-shell/blob/main/docs/gate3-探针清单.md)（D1–D14） |
| `browse-graph` | 项目三：本地因果浏览图谱与记忆引擎 | `graph-cas`、`graph-dag`、`graph-index`、`graph-ingest`、`graph-ledger`、`graph-mcp`、`bg-cli`、`browse-graphd` | [`browse-graph/docs/gate2-探针清单.md`](https://github.com/xyykmkefke/browse-graph/blob/main/docs/gate2-探针清单.md)（H1–H6）、[`browse-graph/docs/gate3-探针清单.md`](https://github.com/xyykmkefke/browse-graph/blob/main/docs/gate3-探针清单.md)（T1–T8） |

**最小端到端**（总书 6.4）：真实 Servo 语义树 → `servo-core/tools/emit_spool.py` → Spool → 真 `bg-cli ingest` → `ledger.jsonl` + CAS + FTS5 → `bg-cli search 语义树` 命中（2026-12-28 跑通；每次端到端复跑都会再验证）。

---

## 4. 契约（控制面 / 数据面 / 格式）

### 4.1 角色与方法域（B1）

| 角色 | 允许 | 其余 |
| --- | --- | --- |
| Human | `presentation.attach/detach`、`lease.preempt/handoff.release`、`lease.acquire/renew`、`session.evict_cold/policy.override`、`policy.set_session`、`session.create/close/list`、`navigate`、`step_action`、`semantic.get_tree`、`audit.tail`、`spool.status`、`session.screenshot` | — |
| Agent | 白名单会话的 `session.create/navigate/step_action/lease.acquire/lease.renew`，只读 `semantic.get_tree/session.list` | `-32003` |
| Graph | — | 一律拒绝 |

无令牌 / 伪造令牌 `-32001`；未知方法 `-32602`。

### 4.2 错误码

| 码 | 含义 |
| --- | --- |
| `-32001` | 认证失败（无令牌 / 伪造令牌） |
| `-32003` | 越权 / 租约不匹配 / epoch 过期 / 缺少 `request_id` |
| `-32005` | 会话处于 `Handoff-Suspended`，Agent 动作被拒 |
| `-32007` | 出口 PEP：Agent-Owned 会话导航到非 `SessionPolicy` 白名单域（同时挂起为 `Handoff-Suspended`） |
| `-32008` | `ResourceExhausted`：内存预算不足且无会话可冷驱逐 |
| `-32602` | 未知方法 |

### 4.3 `step_action` 动作集合（真实 Servo 驱动，B14）

`click`、`type`、`scroll`、`evaluate`、`wait`（请求间隙 spin 事件循环）、`key` / `press`（`InputEvent::Keyboard` 真实键盘按下/抬起，支持修饰键）、`click_at` / `hover` / `wheel`（真实鼠标/滚轮事件）、`back` / `forward` / `reload`（`WebView::go_back/go_forward/reload`）、`type_keys`（逐字符真实键盘输入）、`scroll_by`（`Scroll::Delta`）、`select`（`<select>` `EmbedderControl`）。

### 4.4 数据面（Spool → 图谱）

- 事件 Envelope 带 CRC32；`ingest` 遇 CRC 失败**立即停止该 stream 消费，不越过坏事件写 ack**；截断/坏 JSON 行计入 `bad_lines`。
- `producer_epoch` 递增 + `GAP_MARKER` 记录强杀区间；迟到的旧 epoch 事件按水位幂等跳过。
- 幂等重放：`events=0`、`acked_skipped=N`；ack 文件丢失时以索引内 `stream_watermarks` 兜底。
- `redacted` / `purged` 节点不落正文；`bg-cli verify` 检测缺失 CAS / 悬空边 / 载荷泄漏 / `ledger_seq` 不一致；`bg-cli export` 写 `nodes/<id>.md`、`edges.jsonl`、`gaps.jsonl`、`provenance.jsonl`、`manifest.json`（`format=browse-graph-export-v1`）。
- 检索：`jieba-rs` + 驼峰/符号拆分双模分词，`unicode61` 预分词 + `trigram` 子串兜底 + `LIKE` 兜底；10k 节点 260 查询 `p50 9.184ms / p95 10.549ms`。
- `graph-mcp` 只读工具：`search_graph`、`get_causal_branch`、`read_snapshot`、`list_gaps`、`graph_stats`；令牌绑定允许域名集合；返回内容剥离角色格式、截断并包 `<untrusted_web_content source="..." trust="untrusted">` 定界标签。

### 4.5 fork 补丁清单（`servo-core/fork/README.md`，10 个）

| # | 提交 | 内容 |
| --- | --- | --- |
| 1 | `de76d9c73` | gate0a P6/P7：WebRender 计数 + `WebView::set_rendering_context` |
| 2 | `dee1016a3` | gate0a P5：`PainterSurfmanDetailsMap` 就地替换 surfman details |
| 3 | `a0d9025ef` | gate0b B2：`WebView::set_detached_semantic(bool)` |
| 4 | `af4407b4b` | gate0c C1b：`gate0c_sandbox.rs`（userns + seccomp-bpf） |
| 5 | `32a09231c` | gate0c C3：content 进程死后忘掉死 `EventLoop` |
| 6 | `e87edf145` | gate0c C4：预热备用池 `standby_event_loops` |
| 7 | `2dc06be78` | gate0c C2：macOS Seatbelt |
| 8 | `21bcc1547` | gate1 G3b：原生 `SetTrustedInputValue` |
| 9 | `1973ee4eb`（WSL 本地） | gate3 shadow：`ShadowRoot::bind_to_tree` `is_shadow_tree` 守卫 + `ShadowIncluding::Yes`，`attachShadow` `IsShadowTree::No`（上游 servo/servo#43998） |
| 10 | `61bc13680`（WSL 本地） | gate3 shadow：`SERVO_STYLE_THREAD_STACK_SIZE_KB` 8192 → 32768 |

---

## 5. 验证与复现

### 5.1 三仓单元/集成测试

```bash
# WSL2（/root/g3/{servo-core,human-shell,browse-graph}）
export PATH="$HOME/.cargo/bin:$PATH"
cd /root/g3/servo-core  && cargo test --offline --workspace -j 4
cd /root/g3/human-shell && cargo test --offline --workspace -j 4
cd /root/g3/browse-graph && cargo test --offline --workspace -j 4
cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings
# Windows 原生：PYTHONUTF8=1；target 在 D:/capy-build/
```

当前数字（2026-12-31）：`servo-core` **41 passed（Linux）/ 40 passed（Windows）**（`zenith-shm` 1 项 `cfg(target_os = "linux")`）、`human-shell` **39 passed**、`browse-graph` **24 passed**；fmt 0 差异 / clippy 0 警告。

### 5.2 端到端（WSL2；Windows 原生同脚本，`PYTHONUTF8=1`）

```bash
cd /root/g3/servo-core/gate3/servo-bridge
python3 e2e_drive.py && python3 e2e_drive.py --multiprocess
python3 key_screenshot_e2e.py && python3 interaction_e2e.py && python3 form_controls_e2e.py
python3 real_worker_e2e.py
python3 login_flow.py && python3 login_flow_negative.py && python3 logout_flow.py
python3 login_flow_site2.py && python3 captcha_handoff.py
python3 perf_baseline.py && python3 site_baseline.py
# human-shell
bash /root/g3/human-shell/tools/winit-smoke/regression.sh        # 纯键位 + MCP
/root/g3/human-shell/tools/shell-servo-smoke                      # Xvfb
```

最近一次结果（2026-12-31）：WSL2 6 脚本全 `EXIT=0`（`/root/g3/e2e-sec41.log`）；真实站点 5 流程全 `EXIT=0`（`/root/g3/sec42.log`）；`perf_baseline.py` `navigate` p50 475.4ms / p95 1615.2ms、`semantic.get_tree` p50 6042.4ms / p95 8855.1ms；`site_baseline.py` 8 站 `EXIT=0`（wikipedia/HN 因本机 DNS 污染 `Error loading page`）；`winit-smoke` `REGRESSION_EXIT=0`；`shell-servo-smoke` `gl_fences_ok=6300 composite_red=119377 EXIT=0`；Windows 原生 7 项全 `EXIT=0`（`C:/tmp/win-e2e-sec45.log`）。

### 5.3 WPT（真实 `servoshell`）

```bash
cd /root/g0c/servo
./mach test-wpt --bin /root/g3/bin/servoshell --no-manifest-update \
  --processes 4 --timeout-multiplier 4 <dir>/
# 或：servo-core/gate3/wpt-run.sh <日志名> <路径...>
```

当前累计：**71598 测试 / 60071 as expected（83.9%）**，逐目录见 `servo-core/gate3/wpt-results.md`（含 batch10 的 21 行 `top6-*`）；崩溃归因见 `servo-core/gate3/wpt-crash-triage.md`；日志镜像 `D:/capy-build/wpt-logs/`（381 文件 / 166MB）。batch10（21 个剩余顶层目录：15 个有测试 + 6 个无 WPT 测试）已完成（`/root/g3/wpt-batch10.done`），新增 485 / 161。

### 5.4 重编 `servoshell`（贵，约 1 小时）

```bash
export PATH="$HOME/.cargo/bin:$PATH"
export RUSTUP_TOOLCHAIN=1.99.1-x86_64-unknown-linux-gnu
cd /root/g0c/servo && CARGO_TARGET_DIR=/root/g0c/target-linux \
  cargo build --offline -j 2 --bin servoshell --features "bundled,harfrust,js_jit,multiprocess,gamepad"
cp /root/g0c/target-linux/debug/servoshell /root/g3/bin/servoshell
```

（`/root/g0c/target-linux` 已删以省空间，重编会全量构建；`/root/g0c/servo` 已含 fork 0004/0005 两个本地提交。）

---

## 6. 发布与版本

| 版本 | 日期 | 根仓 | `servo-core` | `human-shell` | `browse-graph` |
| --- | --- | --- | --- | --- | --- |
| 第一个 15 小时 | 2026-12-29 | `v3.4`（`d9e5a51`） | `v1.0.0`（`3a8e2fe`） | `v1.0.0`（`79ad637`） | `v1.0.0`（`c05d8b3`） |
| 第二个 15 小时 | 2026-12-30 | `v3.5`（`4d4cb16`） | `v1.1.0`（`77d2035`） | `v1.1.0`（`5547a6f`） | `v1.1.0`（`24107d2`） |
| 第三个 15 小时 | 2026-12-31 | `v3.6`（`f1bd595`） | `v1.2.0`（`6adffca`） | `v1.2.0`（`fafe8f7`） | `v1.2.0`（`fd18fec`） |
| 第四个 15 小时 | 2026-12-31 | `v3.7`（`880b0ae`） | `v1.3.0`（`18a9d8b`） | `v1.3.0`（`ca3de0c`） | `v1.3.0`（`196b268`） |
| 第四个 15 小时（续，「都做」收口） | 2026-12-31 | `v3.7.1`（`8ca53c7`） | `v1.3.0`（`18a9d8b`） | `v1.3.1`（`f70edca`） | `v1.3.0`（`196b268`） |

- Release notes 存档：`C:/tmp/rel-root-36.md`、`rel-servo-120.md`、`rel-hs-120.md`、`rel-bg-120.md`、`rel-root-37.md`、`rel-hs-130.md`、`rel-root-371.md`、`rel-hs-131.md`；查看 `gh release list -R xyykmkefke/<repo>`。
- 四仓 **PUBLIC**（2026-12-30 转公开，公开前已扫描确认工作区与历史无真实密钥/凭据）；历史提交身份改写为 `Deckard <110240025+xyykmkefke@users.noreply.github.com>`。
- CI workflow：`servo-core`（`linux-tests.yml`、`b14-macos-servo-bridge.yml`、`c2-macos-servo.yml`）、`human-shell`（`linux-tests.yml`、`macos-tests.yml`）、`browse-graph`（`linux-tests.yml`、`macos-tests.yml`）；Linux 三仓含 `cargo fmt --check` + `cargo clippy -D warnings`。最近一次全 success（`servo-core` `linux-tests`@`5014e89`、`human-shell`@`5760a6a`、`browse-graph`@`044424a`）。
- 推送：`bash C:/tmp/push-all.sh`（带 `http.curloptResolve` 重试，应对本机 DNS 污染）。

---

## 7. 验收清单

| 门禁 | 状态 | 证据 |
| --- | --- | --- |
| Gate 0a（无窗口缓存驻留） | ✔ 通过 | `servo-core/gate0a/探针清单.md` |
| Gate 0b（0px 几何等价 / 绘制归零 / SHM 违约） | ✔ 通过 | `servo-core/gate0b/探针清单.md` |
| Gate 0c（沙箱与 250ms 热轮换） | ✔ 通过（含 macOS C2 via CI） | `servo-core/gate0c/探针清单.md` |
| Gate 1（ACL / 写三元组 / SessionPolicy / 脱敏 / Spool） | ✔ 通过（G1–G5，含 fork 原生 `SetTrustedInputValue`） | `servo-core/gate1/探针清单.md` |
| Gate 2 第 2 项（`browse-graph` 检索与 MCP） | ✔ 通过（H1–H6） | `browse-graph/docs/gate2-探针清单.md` |
| Gate 2 第 1 项（`human-shell` OSR 壳层与输入法） | ◑ 本机可验证部分通过（S1–S7、S9、S8 Linux `fcitx5`/`ibus`；**macOS 已搁置**） | `human-shell/docs/gate2-探针清单.md` |
| Gate 3 `servo-core` 侧 | ✔ 通过（B1–B18） | `servo-core/gate3/探针清单.md` |
| Gate 3 `human-shell` 侧 | ☑ 通过（D1–D14，本机可验证部分） | `human-shell/docs/gate3-探针清单.md` |
| Gate 3 `browse-graph` 侧 | ✔ 通过（T1–T8） | `browse-graph/docs/gate3-探针清单.md` |

逐条判据对照见 [`CoDriving-验收对照.md`](CoDriving-验收对照.md)；构建与交付视角见 [`CoDriving-构建验收报告.md`](CoDriving-构建验收报告.md)；复查与就绪度见 [`CoDriving-复查评估.md`](CoDriving-复查评估.md)。

---

## 8. 附录

### 附录 A · 文档地图与工作区布局

工作区 `C:\Users\ASUS\Desktop\Human-AI Co-Driving Browser 工作区\` 是**普通文件夹**（本身不进 git），布局照 PdfDecomp 习惯：文档平铺在工作区根，仓库是同级子目录。

```text
Human-AI Co-Driving Browser 工作区/        ← 普通文件夹（不进 git）
├── CoDriving-交接全案-v3.6.md              # 总入口
├── CoDriving-进度总览.md                    # 各门禁状态、测试规模、未做项、下一步建议
├── CoDriving-验收对照.md                    # Gate 0–3 判据 → 证据逐条映射
├── CoDriving-构建验收报告.md                # 交付概览 / 自动化验收 / 逐条清单 / 截图 / 复现命令
├── CoDriving-复查评估.md                    # 复查结论 / 复查清单 / 实测证据 / 就绪度 / 后续建议
├── CoDriving-第一个/第二个/第三个15小时自主工作计划.md
├── CoDriving-第一个/第二个/第三个15小时自主工作总结.md
├── screenshots/                            # 编号截图证据
├── co-driving-browser/                     ← 根仓（git）：README / CHANGELOG / CONTRIBUTING / SECURITY / LICENSE
│   ├── CoDriving-*.md、screenshots/         #   工作区文档的跟踪副本（sync-docs.sh 同步，跨仓链接为 GitHub 绝对 URL）
│   ├── 00-总书/                            #   立项总书 v3.4 全文 + v3.2→v3.3 审校报告
│   ├── docs/ARCHITECTURE.md                #   集群架构总图与数据流
│   ├── .github/                            #   ISSUE / PR 模板
│   └── README.md、CHANGELOG.md、LICENSE、CONTRIBUTING.md、SECURITY.md
├── servo-core/                             ← 项目一：浏览器内核与控制总线（git）
├── human-shell/                            ← 项目二：原生桌面工作台与宿主外壳（git）
└── browse-graph/                           ← 项目三：本地因果浏览图谱与记忆引擎（git）
```

| 文件 | 位置 | 作用 |
| --- | --- | --- |
| `CoDriving-交接全案-v3.6.md` | 工作区根 | 本文件：总入口 |
| `CoDriving-进度总览.md`（原 `STATUS.md`） | 工作区根 | 各门禁状态、测试规模、未做项、下一步建议 |
| `CoDriving-验收对照.md`（原 `ACCEPTANCE.md`） | 工作区根 | Gate 0–3 判据 → 证据逐条映射 |
| `CoDriving-第一个/第二个/第三个15小时自主工作计划.md` | 工作区根 | 三轮计划（原 `PLAN-15H.md` / `-2` / `-3`） |
| `CoDriving-第一个/第二个/第三个15小时自主工作总结.md` | 工作区根 | 三轮总结 |
| `CoDriving-构建验收报告.md` | 工作区根 | 交付概览、自动化验收、逐条清单、截图、复现命令、每轮增量 |
| `CoDriving-复查评估.md` | 工作区根 | 复查结论、复查清单、实测证据、就绪度、后续建议 |
| `screenshots/` | 工作区根 | 编号截图证据 |
| `CoDriving-第四个15小时自主工作计划.md` | 工作区根 | 第四轮（2026-12-31）计划：CI 补链 / Agent 接入 / 真实数据 / 日常入口（进行中） |
| `co-driving-browser/README.md` | 根仓 | 仓库门面：立项信息、仓库结构、交付物、快速开始、验收记录、未做与边界 |
| `co-driving-browser/CHANGELOG.md` | 根仓 | 更新日志（根仓） |
| `co-driving-browser/00-总书/` | 根仓 | 立项总书 v3.4 全文 + v3.2→v3.3 审校报告 |
| `co-driving-browser/docs/ARCHITECTURE.md` | 根仓 | 集群架构总图与数据流 |
| `servo-core/docs/AGENT_INTEGRATION.md` | servo-core | Agent 接入指南（stdio JSON-RPC / MCP、方法域、错误码、实跑输出） |
| `servo-core/gate3/servo-bridge/agent_quickstart.py` | servo-core | Agent 接入可运行示例 |
| `servo-core/fork/build-servoshell-linux.sh` | servo-core | v0.9.0 + 补丁的一键 `servoshell` 构建脚本 |
| `human-shell/docs/DAILY_DRIVER.md` | human-shell | 日常入口 `tools/shell-launch` 设计稿（M1–M5） |
| `servo-core/`、`human-shell/`、`browse-graph/` | 工作区根 | 三个独立代码仓（各自 README / CHANGELOG / docs / gate*） |

> 说明：`CoDriving-*.md` 与 `screenshots/` 的**编辑位置在工作区根**（本地链接 `servo-core/…`、`human-shell/…`、`browse-graph/…`、`screenshots/…` 相对工作区根解析，根仓文件加 `co-driving-browser/` 前缀）。同一份内容在根仓 `co-driving-browser/` 里保留**跟踪副本**（随提交推送、GitHub 可见、有历史）；同步由 `bash C:/tmp/sync-docs.sh` 完成：复制 → 把副本里的跨仓链接（`servo-core/`、`human-shell/`、`browse-graph/`）改写为 GitHub 绝对 URL、`co-driving-browser/00-总书/` 改写为 `00-总书/` → `git add/commit/push`。改完工作区文档务必跑一次，避免两份漂移。

### 附录 B · 追踪 issue（`xyykmkefke/servo-core`）

| Issue | 主题 | 内容 |
| --- | --- | --- |
| [#1](https://github.com/xyykmkefke/servo-core/issues/1) | 未实现 API 归因 | WPT 低分目录归因表（batch8/batch9 已追加） |
| [#2](https://github.com/xyykmkefke/servo-core/issues/2) | CRASH / 挂起追踪 | 212 条 CRASH 去重分类、单用例 harness 复现、上游 servo/servo#43998、fork `0004` |
| [#3](https://github.com/xyykmkefke/servo-core/issues/3) | 覆盖扩展 | batch8/batch9 勾选与剩余未跑目录清单 |

### 附录 C · 已知限制与不做项

- **macOS 已搁置（2026-12-31 决定：本项目暂不适配 macOS，相关项不再作为验收/后续任务）**。
- 验证码自动求解：不做（按人机共驾协议转人工接管）。
- Storage Buckets API：Servo 上游未实现（`navigator.storageBuckets is undefined`），非本项目回归。
- WPT 失败主体：媒体栈、Navigation API、Service Worker/Cache Storage、WebRTC、WebGPU/WebGL、Worklets、Scheduler、WebMCP、OPFS、WebCryptoAPI `crypto.subtle`、View Transitions/Typed OM/Highlight API/Anchor Positioning/Container Queries/Layout API 等 Servo 上游未实现规范。
- `wikipedia.org`、`news.ycombinator.com`：本机 DNS 污染/网络不可达，渲染 Servo `Error loading page`（记录为网络原因）。
- 未跑 WPT 目录：`resources`/`common`/`tools`/`third_party`/`old-tests` 排除；`webvtt/rendering` 视频用例过慢暂缓；batch10 的 21 个目录已跑完（6 个无 WPT 测试：`annotation-*`、`dpub-aria`、`graphics-aam`、`conformance-checkers`）。

### 附录 D · 环境与磁盘

- 工作区：`C:\Users\ASUS\Desktop\Human-AI Co-Driving Browser 工作区\`（`CoDriving-*.md` + `screenshots/` + `co-driving-browser/`、`servo-core/`、`human-shell/`、`browse-graph/` 四个同级 git 仓；2026-12-31 从单层目录迁入，PdfDecomp 式布局）。
- 本机：Windows x86_64（LAPTOP-VRFR4Q81）+ WSL2 Ubuntu 24.04（`Ubuntu2Test`，Xvfb + llvmpipe 软件 GL）。
- Windows 构建 target：`D:/capy-build/{servo-target,g0-g1-target,winit-smoke-target,human-shell-target,browse-graph-target}`；日志镜像 `D:/capy-build/wpt-logs/`（381 文件 / 166MB，总计约 3.46GB）。
- WSL 保留：`/root/g3/bin/{servoshell,servo-bridge,browserd-mcp,bg-cli}`（servoshell 2.1GB、servo-bridge 1.6GB）、`/root/g3/{servo-core,human-shell,browse-graph}` 源码副本、`/root/g0c/servo` 检出（含 fork 0004/0005）。
- 清理后可用空间：D: 153.6GB、C: 18.6GB（vhdx 已稀疏化）。
- 常用脚本：`C:/tmp/push-all.sh`、`wpt-batch10.sh`、`b9stat.sh`/`b10stat.sh`、`e2e-sec41.sh`、`sec42.sh`、`sec4b.sh`、`win-e2e-sec45.py`、`run-tests3.sh`、`run-tests-hs-bg.sh`、`rebuild-servoshell.sh`、`rebuild-bridge.sh`、`dusage*.ps1`、`junk-scan*.ps1`。

---

## 9. 增量章 · 第一个 15 小时

- **时间**：2026-12-28 23:45 → 2026-12-29 14:45；**版本**：根 `v3.4`（`d9e5a51`）/ 三子仓 `v1.0.0`（`3a8e2fe`、`79ad637`、`c05d8b3`）。
- **做了什么**：Gate 3 真实站点流程 B18（登录/负向/登出/第二站点/验证码接管）；`servo-bridge` 与 `browserd-mcp` 补 `wait`/`key`/`press`/`screenshot`/`click_at`/`hover`/`wheel`/`back`/`forward`/`reload`/`type_keys`/`scroll_by`/`select`；WPT `dom/` 全量 865 + `html/` 子集 1821；`GamepadEvent` 根因（`gamepad` feature）并重编复测通过；`human-shell` S8 Linux `fcitx5` + `ibus` 通过、`winit-smoke/regression.sh` 两种模式 `REGRESSION_EXIT=0`；`chaos-suite` 5/5 PASS；三仓 CI（Linux + macOS）落地与 fmt/clippy 清理。
- **数字**：`servo-core` 33（Win）/ 34（Linux）、`human-shell` 32、`browse-graph` 21 passed；`v3.4` Release。
- **详情**：[`CoDriving-第一个15小时自主工作计划.md`](CoDriving-第一个15小时自主工作计划.md) §8、[`CoDriving-第一个15小时自主工作总结.md`](CoDriving-第一个15小时自主工作总结.md)。

## 10. 增量章 · 第二个 15 小时

- **时间**：2026-12-29 16:50 UTC → 2026-12-30 07:50 UTC；**版本**：根 `v3.5`（`4d4cb16`）/ 三子仓 `v1.1.0`（`77d2035`、`5547a6f`、`24107d2`）。
- **做了什么**：WPT 扩到 `css/` 全量 86 目录（35148 测试 / 30925 as expected，88%）+ `html/semantics`/`canvas`/`browsers`/小目录 + `js-misc` 12 目录 + batch5/batch6 其余顶层目录；新建 `gate3/wpt-results.md`（逐目录 + 失败归因）与 `gate3/wpt-run.sh`；`browse-graph` `rebuild()` 批处理写 watermark/ledger_seq（2960.5ms → 2399.7ms，约 −19%）、`bg-cli bench` 加 `near_duplicates` 计时（9.4ms）；三仓 fmt/clippy 门禁进 CI、GitHub 标准文件、四仓 `docs/ARCHITECTURE.md`；四仓转公开（2026-12-30）解除 Actions 计费阻塞，CI 全 success。
- **数字**：`servo-core` 34（Linux）/ 33（Win）、`human-shell` 34、`browse-graph` 21 passed；`v3.5` Release。
- **详情**：[`CoDriving-第二个15小时自主工作计划.md`](CoDriving-第二个15小时自主工作计划.md) §8、[`CoDriving-第二个15小时自主工作总结.md`](CoDriving-第二个15小时自主工作总结.md)。

## 11. 增量章 · 第三个 15 小时

- **时间**：2026-12-30 15:50 UTC → 2026-12-31 06:50 UTC；**版本**：根 `v3.6`（`f1bd595`）/ 三子仓 `v1.2.0`（`6adffca`、`fafe8f7`、`fd18fec`）。
- **做了什么**：WPT batch8（61 目录）+ batch9（94 目录：80 新 + 14 复跑）+ batch10（21 目录：15 有测试 + 6 无 WPT 测试，新增 485 / 161）→ 累计 **71598 测试 / 60071 as expected（83.9%）**；212 条 CRASH 去重分类 + 11 个单用例 harness 复现入 `wpt-crash-triage.md`；**修复唯一确定性真实崩溃**（Shadow DOM 999 层深树栈溢出）：fork `0004` + `0005`，单用例 `EXIT=0`、`shadow-dom/` 390/390；三仓测试 41/39/24 passed（`mask_secrets` Cookie 头脱敏 + 8 组矩阵、`zenith-arbiter` +4、`zenith-pool` +3、`shell-*` +5、`graph-index` +2、`bg-cli` +1）；端到端/基线/Windows 原生全复跑通过；磁盘清理（删 WSL target 89GB、vhdx 稀疏化）；**macOS 搁置**写入全部文档；工作区文档按 PdfDecomp 习惯整理（本轮）。
- **详情**：[`CoDriving-第三个15小时自主工作计划.md`](CoDriving-第三个15小时自主工作计划.md) §7/§8、[`CoDriving-第三个15小时自主工作总结.md`](CoDriving-第三个15小时自主工作总结.md)。

## 12. 增量章 · 第四个 15 小时（2026-12-31，完成）

- **时间**：2026-12-31 03:10 UTC 起；**版本**：根 `v3.7`（`880b0ae`）/ 三子仓 `v1.3.0`（2026-12-31）；「都做」收口后重打 `human-shell` `v1.3.1`（`f70edca`）与根 `v3.7.1`（`8ca53c7`），`v1.3.1` Release 资产含 `shell-launch.exe` + `human-shell-x86_64-pc-windows-msvc.zip`。
- **做了什么**：
  - CI：`b14-macos-servo-bridge.yml` 与 `wpt-smoke.yml` 补丁链加入 fork `0004`/`0005`；新增三仓 `windows-tests.yml` + `audit.yml`（首次运行均 success）；`wpt-smoke.yml`（run 52893756222，17m13s）**success**——ubuntu-24.04 构建带补丁 `servoshell` 后 `Ran 434 tests … 434 ran as expected`（`shadow-dom/` + `dom/collections/` + `dom/abort/` + `dom/traversal/`）；`b14`（run 52893703794，11m29s）**success**；`fork/build-servoshell-linux.sh`；dependabot 试开 6 个 PR 后关闭并移除。
  - Agent 接入：`docs/AGENT_INTEGRATION.md` + `gate3/servo-bridge/agent_quickstart.py`（WSL2 实跑 `AGENT_QUICKSTART_OK`）。
  - 真实数据：真实 11 站 → Spool 15 事件 → `bg-cli ingest/verify/rebuild/export/search`（p50 1.6ms / p95 1.7ms），写入 `gate3/探针清单.md` §5 与 `browse-graph/docs/gate3-探针清单.md`；记录 `navigate` 慢站提前返回 `HeadParsed` / 标题滞后现象。
  - `fork/README.md` 补上游参考（servo/servo#44016、#44052、#43888）；`human-shell/docs/DAILY_DRIVER.md` 日常入口设计稿。
  - 日常入口 M1：`human-shell/tools/shell-launch`（`shell-launch [url] [--frames N] [--seconds S] [--title TEXT]`：真实 winit 窗口 + `ShellSession` 单窗格 + 进程内 Servo `RenderingContext`）；WSL2 Xvfb 实跑 `example.com` → `frames=15620 non_blank=479931 complete=true title="Example Domain" exit=0`，红色 data 页 `red=477555 exit=0`。
  - `navigate` 等待策略修复：`servo-bridge` 等 `Complete`（进度事件 + `load_status()==Complete` + 新帧 + URL 变化），超时 `complete=false/timed_out=true`；`nav_gen` 语义树过滤 + 未完成返回空节点；`browserd-mcp` 透传字段；`navigate_wait_e2e.py` `NAVWAIT_OK`、真实站点 `REALNAV_OK`、`AGENT_QUICKSTART_OK`；fmt/clippy/41 passed。
  - 发布与长时稳定性：三仓 `release.yml` + `coverage.yml`；`soak.py` 基线（新桥 121s / 74 轮 0 错误，`bridge` RSS 303436→328144KB）；RSS 归因：仅 semantic 0 增长、每轮 navigate ≈305KB/轮（跳过 JS 回读仍 ≈306KB/轮）→ Servo `WebView::load()` 重载路径（上游）。
  - 日常入口 M2–M4：`shell-launch` 输入模式（`Ctrl+L`/`Ctrl+F`/`Ctrl+Shift+P` 8 命令）+ 4px 模式色条顶栏 + 平铺键位 + `--workspace` 工作区往返 + `--mcp/--bridge/--spool` Handoff Dock 闭环（`-32007` → 浮窗 → `handoff.release released=true` → `restored=true`）；`tools/shell-launch/regression.sh` `LAUNCH_REGRESSION_EXIT=0`。
  - 日常入口追加（第二次「都做」）：每窗格独立 WebView 多窗格合成（红/蓝两页分屏 `composite views=2 panes=2 composited=2 red=237428 blue=237286`）、查找滚动高亮（`count=3 index=0 scrollY=0` → Enter → `index=1 scrollY=949`）、跨平台 DPI 修复（`PhysicalSize::new(800,600)` + 固定离屏画布）；`regression.sh` 升级后普通/MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`（`workspace roundtrip (panes=2 focused=1)`）；M5 Windows 原生 `shell-launch.exe` 实跑 `example.com`（`non_blank=479564 complete=true title="Example Domain" exit=0`）、红色 data 页（`red=476118 exit=0`）、红/蓝两窗格恢复（`red=238400 blue=240000 panes=2 exit=0`）。
  - 日常入口续做（第三次「都做」：思考 + 先进经验 + 继续推进）：参考 Servo `winit_minimal`、本仓 `winit-smoke`/`shell-servo-smoke` 与 CEF/Electron OSR 范式，新增 `WindowPresenter` 把 800×600 合成画布经 surfman widget surface + `glBlitFramebuffer` 真正上屏（`present frames=1 … bright=466096 total=480000`）；winit 鼠标移动/点击/滚轮与键盘字符经三段式坐标转发为 Servo `InputEvent`（`Scroll:76`/`Typed:abc` 实跑）；`ab_glyph` + 系统字体渲染顶栏/HUD/面板文字；查找改 DOM `<mark>` 高亮 + `rect=(82,290,96,19)` 叠加黄框；Handoff Dock 窗口自绘（`highlight_pixels=2651 total_pixels=43200 bright=148`）；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`；Windows 原生上屏实拍 `screenshots/03-shell-launch-windows-multipane.png`。
  - 日常入口自主推进：动态画布 + 窗口缩放重排（`Resized` 重建 presenter 纹理/FBO 与每窗格离屏 surfman `Generic` surface 触发重绘，WSL 1000×700 `present … total=700000`、Windows `MoveWindow` 1478×994 两窗格 `red=734566 blue=734566 exit=0`）；历史后退/前进/重载（`Alt+Left`/`Alt+Right`/`Ctrl+R` + 命令面板 `cmd:back`/`cmd:forward` 共 10 命令 → `history back/forward can=true`、`reload pane=1`、`page url=…`）；底部悬停链接状态栏；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.5）。
  - 日常入口自主推进续：事件驱动空闲循环（`WinitWaker(EventLoopProxy)` 真实唤醒、交互模式 `ControlFlow::Wait` + `ui_dirty` 按需合成 + 空闲 4ms 休眠；WSL2 交互空闲 CPU 2.60s→0.18s/3s、Windows 交互 8s CPU 9.39s→1.17s）、`Ctrl+Q` 退出（`key Ctrl+Q -> quit`、`exit=0`）；`regression.sh` 新增交互模式阶段，WSL2 普通/MCP `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.6）。
  - 日常入口「都做」批次：IME 预编辑状态机 + 候选框定位（`show_embedder_control(InputMethod)` → `set_ime_cursor_area`，`ime control`/`ime cursor area`）；Servo `ContextMenu` 自绘右键菜单 + 键鼠选择；`arboard` 剪贴板/拖选/链接点击（`clipboard set/get text_len=15`、`Red Pane`）；`tools/shell-launch/win-input-test.ps1` Windows 原生输入自动化（`exit=0`）；`cargo test --bin shell-launch` 2 passed；WSL2 普通/MCP `LAUNCH_REGRESSION_EXIT=0`（`human-shell/docs/DAILY_DRIVER.md` §4.7）。
  - 日常入口「都做」续：多窗格 GPU 合成（`SharedGl` + `GpuPaneContext` + `GpuPresenter` `glBlitFramebuffer` + 透明 UI 叠加层着色器混合；WSL2 普通/MCP 回归 `LAUNCH_REGRESSION_EXIT=0`，Windows 1478×994 `red=714613 blue=714613 exit=0`、`win-input-test.ps1` `exit=0`、交互空闲 8s CPU 0.5s；`human-shell/docs/DAILY_DRIVER.md` §4.8）。
  - 发布收口：`human-shell` `v1.3.1`（`f70edca`）`release.yml` run 52947979038 success（`human-shell-x86_64-pc-windows-msvc.zip`）+ 上传 `shell-launch.exe`（188207616 B，下载 HTTP 206 `MZ` 验证）；根仓 `v3.7.1`（`8ca53c7`）Release 已创建（`rel-hs-131.md` / `rel-root-371.md`）；⑥ 上游 RSS 观察项保持记录（Servo `WebView::load()` ≈250–305KB/次，上游未修；`servo.org` 25s 超时取决于网络）。
- **详情**：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md)、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md)。

## 13. 增量章 · 第五轮（2026-12-31，`human-shell` `v1.3.2` / `v3.7.2`）

- **版本**：`human-shell` `v1.3.2`（`3eab9ca`）、`servo-core` `ac59fd1`（`0006` + 补丁链/README）、根仓 `v3.7.2`；`browse-graph` 无改动。
- **做了什么**（用户「自主一次性推进 遇到问题上网查」）：

- **embedder controls 自绘叠加层**：`LaunchDelegate::show_embedder_control` 处理 Servo 全部 7 种 `EmbedderControl`（`SelectElement` 单选/多选、`ServoColorPicker`、`ServoFilePicker`、`ServoSimpleDialog`（Alert/Confirm/Prompt）、`Tooltip`，`InputMethod`/`ContextMenu` 沿用 §4.7），状态机复用 `shell-widgets`（`SelectPopup`/`ColorPicker`/`SimpleDialog`/`FilePicker`/`Tooltip`）；`App::overlay`（`SelectOverlay`/`ColorOverlay`/`DialogOverlay`/`FileOverlay`）在 `on_key`/`handle_mouse_button` 顶部拦截，`draw_ui_overlay` 自绘下拉列表/16 色调色板/对话框/文件路径输入框/tooltip/IME `[preedit]` 浮层。提交语义：select 传扁平化 option id（`ids=[1]` 对应 Servo `list_of_options().enumerate()`，多选 `Space`+`Enter`）、color `Enter` → `select(Some("#rrggbb"))`+`submit()` / `Esc` → `select(None)`+`submit()`、confirm/alert `confirm()/dismiss()`、prompt 先 `set_current_value` 再 `confirm()`、file `;` 分隔路径 `select(&paths)`+`submit()`；日志 `select open/submit/dismiss`、`color picker open/submit/dismiss`、`file picker open/submit/dismiss`、`dialog open/confirm/dismiss`、`tooltip show/hide`。overlay 激活时 `window.set_ime_allowed(false)`（`ime allowed=false/true`）并在 `Ime::Commit` 时兜底写入 overlay 输入（`ime commit overlay text=…`）——修复 Windows 系统拼音输入法吞掉 overlay 的 `Enter`（被用于提交预编辑）并把键入字母组合成中文的问题；overlay 关闭后恢复 `set_ime_allowed(true)`，文本 UI 模式继续走 `Ime::Preedit`/`Ime::Commit`。
- **Servo fork `0006`（`<select>` 闪现即消失）**：v0.9.0 `HTMLSelectElement::handle_event` 写成 `*event.upcast::<Event>().type_() != *"blur"`，`show_menu` 之后紧跟的 focus 事件立刻 `hide_control`（点击 `<select>` 无反应）；改为 `== *"blur"`（上游 `servo/servo` main 同写法），新增 `servo-core/fork/0006-gate3-select-hide-control-on-blur.patch`（WSL `/root/g0c/servo` 与 Windows `D:/capy-build/g0-fork/servo` 均已应用），`servo-core` 的 `wpt-smoke.yml`/`b14-macos-servo-bridge.yml`/`fork/build-servoshell-linux.sh` 补丁链与 `fork/README.md`（11 个补丁）已同步。
- **历史 / 书签 / 标签页 + 面板**：CLI 新增 `--history PATH`/`--bookmarks PATH`（缺省由 `--workspace` 派生 `<ws>.history.json`/`<ws>.bookmarks.json`）；`HistoryEntry`/`Bookmark`/`TabState{title, urls: Vec<(PaneId, String)>, focused}`；`Ctrl+H` 历史面板（倒序最多 8 条、大小写不敏感匹配 url/title）、`Ctrl+B` 书签面板、`Ctrl+D` 切换书签、`Ctrl+T` 新标签、`Ctrl+Tab`/`Ctrl+Shift+Tab` 切换、`Ctrl+W` 关闭（仅剩一个忽略）；`pending_nav`（900ms）守卫避免导航/切标签瞬间的旧 URL/旧标题污染历史与标签标题；退出保存（`history saved path=… count=N`、`bookmarks saved path=… count=N`）；命令面板扩到 17 命令（`cmd:history`/`cmd:bookmarks`/`cmd:new-tab`/`cmd:next-tab`/`cmd:bookmark-add`/`cmd:graph-search`/`cmd:graph-ingest`）；HUD 增加 `tab={}/{}`。
- **browse-graph 联动**：CLI 新增 `--graph-spool DIR`/`--graph-stream ID`（默认 `shell-launch`）/`--graph-root DIR`/`--bg-cli PATH`；`SpoolWriter` 扫描 `<dir>/<stream>/*.jsonl` 取 `max epoch+1`、`seq` 跨运行递增、段文件 `<first_seq:010>.jsonl`、`node_id = n-{epoch:04}-{seq+1:06}`，`write_visit` 用显式递归键排序的 `canonical_json` 算 `crc32`（兼容依赖树的 `serde_json/preserve_order`）写 Envelope；每次访问在页面 `complete` 且标题非空后 `eval_js` 取 `document.body.innerText.slice(0,4000)` 上报（`semantic_hash = sha256:…`、`actor:"human"`、`lease_epoch:1`、`parent`、`edge_type`：`LINK_CLICK` 默认 / 历史·书签·图谱命中 `REOPEN_FROM_GRAPH`）；`run_graph_ingest()` 在 `Ctrl+G` 打开面板前与退出时调 `bg-cli --root DIR ingest <spool>`；`InputMode::Graph` 面板 `Enter` 执行 `bg-cli --root DIR search --json --limit 8 <q>`、↑↓ 选择、再 `Enter` 打开命中；日志 `graph spool ready/visit`、`graph ingest status=…`、`graph search query="…" hits=N`、`graph hit index=… node=… title="…" url=… snippet="…"`、`graph select url=…`。
- **发布工程收尾**：`human-shell/release.yml` 新增 `build-linux-shell-launch` job（ubuntu-24.04：clone servo v0.9.0 + 公开仓 `xyykmkefke/servo-core` 补丁链（含 `0006`）→ `cargo build --release --manifest-path tools/shell-launch/Cargo.toml --config patch.crates-io.servo.path=…` → `human-shell-x86_64-unknown-linux-gnu.tar.gz`），`release` job 改 `needs: [build, build-linux-shell-launch]` + `!cancelled()` 并生成 `SHA256SUMS.txt`；新增 `tools/shell-launch/README.md`（用法/CLI/快捷键/controls 语义/历史·书签·标签页/图谱联动/构建/测试/已知限制）与 `tools/shell-launch/build-windows.ps1`（Windows 构建脚本入库）。

- **验证**：

- WSL2 回归 `tools/shell-launch/regression.sh`（`--seconds 62`）：普通 + MCP（含图谱）两模式 `LAUNCH_REGRESSION_EXIT=0`；图谱 `PASS: graph stats (nodes=17 edges=16 gaps=0 provenance=0 purged=0 ledger_seq=33)`、`PASS: graph search json`。
- WSL2 手动 E2E：`/tmp/manual-controls-test.log`（select/color/file/alert/confirm/prompt/tooltip）、`/tmp/manual-history-tabs-test.log`（书签/历史/标签页 + 退出保存 history 8 / bookmarks 2）、`/tmp/manual-graph-test.log`（Spool visit → ingest `crc_fail=0` → search hit → select → `REOPEN_FROM_GRAPH` → 退出 ingest `ledger_seq=5`，`bg-cli stats` `nodes=3 edges=2`）。
- `cargo test --offline --bin shell-launch`：**5 passed**（新增 `select_options_flatten_and_color_hex`、`history_and_bookmark_filtering`、`spool_writer_envelope_and_crc`）；`cargo fmt -- --check` 0 差异；无 shell-launch 编译警告。
- Windows 原生重建 `shell-launch.exe`（188578304 B，SHA256 `C12C5B72960E67FED243356570AC3E97655A6C7559CBEEEB87B1C3F3E26ACAB4`）：`win-input-test.ps1` 扩展全流程 `exit=0`（`Select:beta`/`Probe:#00ff00`/`File:win-upload.txt`/`AlertDone`/`Confirm:false`/`Confirm:true`/`Prompt:dz`/`tooltip show/hide`/`bookmarks open entries=2`/`history open entries=5`/`tab new`→`Blue Page`→`tab switch`→`tab close`）；`example.com` `frames=6900 … title="Example Domain" complete=true exit=0`；红/蓝两窗格工作区恢复 `panes=2 views=2 … red=229200 blue=229200 exit=0`；交互空闲 8s CPU 0.33s（`frames=8 … exit=0`）。
- 提交：`human-shell` `3eab9ca`（tag `v1.3.2`）、`servo-core` `ac59fd1`；均 `main...origin/main`。

- **后续可选**：④ `WebView::load()` RSS 增长（上游观察项）；⑤ `servo-core` #2 非媒体 CRASH / WPT 剩余子目录；macOS 仍搁置。
- **详情**：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md) §7、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §6、`human-shell/docs/DAILY_DRIVER.md` §4.9、`human-shell/tools/shell-launch/README.md`。

发布：`human-shell` tag `v1.3.2`（重打到 `254f7d2`）`release.yml` run `52984885609` **success**（`build-linux-shell-launch` 15m11s：Linux `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50781483 B、Windows `human-shell-x86_64-pc-windows-msvc.zip` 489887 B、`SHA256SUMS.txt`）；经 API 上传 `shell-launch.exe`（188578304 B，SHA256 `C12C5B72…ACAB4`，asset id 978712937）并验证下载（exe HTTP 206 `MZ`、tar.gz SHA256 与 `SHA256SUMS.txt` 一致）；根仓 `v3.7.2`（`f6e16d7`）tag 与 Release 已建。首次 tag 触发 run `52982734327` 在 `cargo build` 失败——servo 克隆在 human-shell 工作区内被 cargo 当作本仓 workspace 成员、继承 `workspace.package` 缺 `rust-version`；改为克隆到 `$RUNNER_TEMP/servo-build`（`254f7d2`）后复跑成功。

## 14. 增量章 · 第六轮（2026-12-31，`human-shell` `v1.3.3` / `v3.7.3`）

- **版本**：`human-shell` `v1.3.3`（`d2ffbaa`）、`servo-core` `950f076`（fork `0007` + 补丁链/README + `SERVO_BRIDGE_HISTORY_MAX` + WPT batch11/#2 文档）、根仓 `v3.7.3`；`browse-graph` 无改动。
- **做了什么**（用户「都做」：④ 长时稳定性 + ⑤ 收尾项）：
  - ④ 定位：`rss_probe.py` / `rss_smaps.py` / `SERVO_BRIDGE_HISTORY_MAX=2` 对照 / 临时插桩（已回滚）→ 增长不是引用泄漏，而是 SpiderMonkey GC 分配触发阈值太大（GC 堆 ~37 MiB 才回收一次，GC 后存活堆仅 1.2–4.3 MiB，1500 次导航只触发 6 次 GC，每次 RSS 回落 ~44 MiB）。
  - ④ 修复：fork `0007-gate3-script-gc-after-pipeline-exit.patch`（`ScriptThread::handle_exit_pipeline_msg` 收尾 `JSGC_BYTES > 8 MiB` → `JS_GC(cx, GCReason::API)`），WSL `/root/g0c/servo` 与 Windows `D:/capy-build/g0-fork/servo` 已应用；`servo-core` 的 `wpt-smoke.yml`/`b14-macos-servo-bridge.yml`/`fork/build-servoshell-linux.sh` 与 `human-shell/release.yml` 补丁链接入 `0007`；`fork/README.md` 12 个补丁；`servo-bridge` 新增 `SERVO_BRIDGE_HISTORY_MAX`。
  - ④ 复测：`rss_probe.py PROBE_N=1500` 平台期 322→325.0 MB（HWM 325.3 MB，30.5 s 与修复前一致）；`soak.py` 120 s 80 轮 0 错误、`browserd-mcp` 7364→7404 KB、`servo-bridge` 301736→315120 KB（max 318904 KB，GC 回落；修复前 69 轮 308760→329620 KB）。
  - ⑤ `servo-core` #2 复核：`triage2` 7 用例 6 as expected、1 `CRASH [expected TIMEOUT]`（runner 归类差异）；`contentType.window.js` 不再挂起、`window-open-nourl.html` 3/3 `EXIT=0`、其余挂起候选按预期通过。
  - ⑤ WPT batch11：剩余 16 个顶层目录 57 测试 / 7 as expected / 2 ERROR / 48 unexpected subtest / 无 CRASH·TIMEOUT；累计 71655 测试、60078 as expected（83.8%）。
  - 发布：Windows `shell-launch.exe` 用含 `0007` 的 fork 重建（188569600 B，SHA256 `16ab906ab1aedb2b50bcf50a2617a8ecf616902001ab0b731bfeec3896e09546`）并上传 `human-shell` `v1.3.3` Release；根仓 `v3.7.3`。
- **后续可选**：`0007` 只在管线退出时主动 GC（单页长跑仍按 SpiderMonkey 自身阈值）；macOS 仍搁置；WPT 未实现 API 属 Servo 上游范围。
- **详情**：[`CoDriving-第四个15小时自主工作计划.md`](CoDriving-第四个15小时自主工作计划.md) §8、[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §7、`servo-core/gate3/探针清单.md`、`servo-core/gate3/wpt-results.md`、`servo-core/gate3/wpt-crash-triage.md`、`servo-core/fork/README.md`。

发布：`human-shell` tag `v1.3.3`（`d2ffbaa`）`release.yml` run `53027711815` **success**（`build-linux-shell-launch` 16m52s → `human-shell-x86_64-unknown-linux-gnu.tar.gz` 50760786 B / SHA256 `4ad0f95a…7d25`；`build` → `human-shell-x86_64-pc-windows-msvc.zip` 489886 B；`release` job 生成并上传 `SHA256SUMS.txt` 215 B）；经 API 上传 `shell-launch.exe`（188569600 B，SHA256 `16ab906a…9546`，asset id `979976545`，Release id `505785186`，notes `C:/tmp/rel-hs-133.md`）；根仓 `v3.7.3`（`9034fcf`）tag 与 Release 已创建（Release id `505771913`，notes `C:/tmp/rel-root-373.md`）。

## 15. 增量章 · 第七轮（2027-01-01，`human-shell` `v1.3.4` / `v3.7.4`）

- **版本**：`human-shell` `v1.3.4`（`4d411d4` + `d045dce`）、`servo-core` `e28c0ef`（fork `0008`/`0009`/`0010` + `wpt-actionable.md` + 探针/结果文档）、根仓 `v3.7.4`；`browse-graph` 无改动。
- **做了什么**（用户「自主完成全部」：按上一轮计划 1→2→3→4 全部自主完成）：
- **item 1 · `shell-launch` 地址栏自动补全 + 页面缩放 + 另存页面**：`Ctrl+L` 输入时从书签（倒序优先）+ 历史（倒序）匹配 URL/标题、按 URL 去重、跳过 `about:blank`、最多 8 条，`↑`/`↓` 循环选择（日志 `address select url=… source=history|bookmark index=…`），未选中时 Enter 仍按原样提交；`Ctrl+=` / `Ctrl+-` / `Ctrl+0` 调原生 `WebView::set_page_zoom`（×1.1 / ÷1.1 / 复位，clamp 0.5–2.5，仅焦点窗格，日志 `zoom factor=1.10 pane=1`）；`Ctrl+S` 把 `documentElement.outerHTML` 写到工作区目录 `page-<ms>.html`（日志 `page saved path=… bytes=…`）；命令面板 17 → 21 命令。单测 6 passed（新增 `address_suggestions_priority_and_dedupe`），`cargo fmt -- --check` 0 差异；`regression.sh` 主运行 `--seconds 62 → 78` 并新增 5 条断言，WSL2 普通 + MCP 两模式 `LAUNCH_REGRESSION_EXIT=0`。
- **item 2 · 稳定性第二阶段（fork `0008` + Windows 无输入注入长时观测）**：`0008-gate3-script-gc-live-heap-threshold.patch` 在 `ScriptThread::handle_messages` 每批消息后按 `JSGC_BYTES > 上次 GC 后存活 + 8 MiB` 触发 `JS_GC(cx, GCReason::API)`（thread-local `LAST_GC_LIVE_BYTES`），覆盖不导航的长时单页。WSL A/B（0007 vs 0008+0009+0010，`--headless` 60 s，DOM+字符串分配页）：峰值 385.6 MB → 364.8 MB，0008 稳定在 331–365 MB 锯齿（0007 55 s 时仍在爬升）；纯 JS 垃圾页两者同平台期（~468 MB）。Windows 新 `shell-launch.exe` `--frames 5 --seconds 300` 无输入注入观测：297 采样锯齿 222.4–291.7 MB（峰值 291.7 MB，无单调增长），页面 4782 tick（约 2 GB 垃圾），`frames=221860 fences_ok=221861 present=22191 exit=0`。`servo-bridge` 含 0008 重跑 `PROBE_N=1500` 导航探针 RSS 248→328.4 MB（HWM 328.8 MB，31.6 s）与 0007 基线（322→325.0 MB，HWM 325.3 MB，30.5 s）同平台期。
- **item 3 · `win-input-test.ps1` 确定性加固**：`FocusWindow`/`EnsureFocus`（置顶 + `AttachThreadInput` + `SetForegroundWindow`，每步校验前台窗口，5 次重试仍失败 `ABORT` 退出 2，绝不把输入发给别的窗口）、固定几何 800×600@40,40、地址栏键入前切 en-US 布局并 `ImmAssociateContext($h,0)`、结尾 20 项日志断言（`ASSERT_OK checks=20` 退出 0 / `ASSERT_FAIL` 退出 1）。实跑发现 `Process.MainWindowHandle` 取到 winit 隐藏事件目标窗口（class `Winit Thread Event Target`，15×15）导致输入落空，改用 `EnumWindows`（PID + 可见 + 尺寸 ≥200×150 + class 不含 `Event Target`）找真实窗口；一次全流程跑完（19 STEP，`frames=729 … exit=0`，断言页面标题误写为 `Red Pane`/`Blue Pane` 已修正为 `Red Page`/`Blue Page`），另一次中途应用被关闭时 `EnsureFocus` 在 `ctrl+q` 步骤安全 `ABORT`（没有把 Ctrl+Q 发给前台其他窗口）；因桌面活动干扰尚未取得干净的 `ASSERT_OK checks=20`。
- **item 4 · `servo-core` #1 可执行清单 + 2 个 fork 可落地的 WPT bug**：新增 `servo-core/gate3/wpt-actionable.md`（判据 / 已落地 0004–0010 / A 类 P1–P3 / B 类上游大改 / C 类媒体栈不可做 / 执行流程）。fork `0009`（Additional Windowing Controls：`Window.webidl` + `Bindings.conf` realm 列表 + `window.rs` `reject_windowing_control`）让 `window-management/additional-windowing-controls.tentative.https.html` 5/5 子测试通过、`window-management/` 5/5 as expected（原 4/5）；fork `0010`（`CoreResourceManager::fetch` 在 `spawn_task` 前同步登记 `InFlightKeepAliveRecord`）让 `beacon/beacon-basic.https.window.html` 25/25 子测试通过、`beacon/` 17/17 as expected（原 16/17）。fork 补丁 12 → 15 个，CI 补丁链（`wpt-smoke.yml`、`b14-macos-servo-bridge.yml`、`fork/build-servoshell-linux.sh`、`release.yml`）同步，纯净 v0.9.0 重放 `CHAIN_APPLY_OK`。
- **提交 / 发布**：`servo-core` `e28c0ef`（+ 探针文档提交）、`human-shell` `4d411d4`（tag `v1.3.4`）+ `d045dce`（win-input 窗口发现修正），根仓 `v3.7.4`；`browse-graph` 无改动（`196b268`）。Windows `shell-launch.exe` 用含 `0008/0009/0010/0011` + 新功能的 fork 重建（188613632 B，SHA256 `93462d201286d85a140457c579abc3b0217ef125e6e433697ef3d94ac5b37c9d`）并上传 `human-shell` `v1.3.4` Release。
- **后续可选**：`installedapp/*` 与 `webmessaging/postMessage_CryptoKey_insecure` 两个 A 类候选待重跑确认；`win-input-test.ps1` 干净 `ASSERT_OK checks=20` 待桌面无干扰时跑；macOS 仍搁置。
- **详情**：[`CoDriving-第四个15小时自主工作总结.md`](CoDriving-第四个15小时自主工作总结.md) §7.5、`servo-core/gate3/wpt-actionable.md`、`servo-core/fork/README.md`、`human-shell/tools/shell-launch/README.md`。

发布：`human-shell` tag `v1.3.4`（`4d411d4`）`release.yml` run `53082417873` **success** —— `build-linux-shell-launch` → `human-shell-x86_64-unknown-linux-gnu.tar.gz`（50797292 B，SHA256 `38779c6d8148ba1d8572dbac5344133968256075472d0cc1d31e4361755f1c46`，含 fork `0008/0009/0010`）；`build` → `human-shell-x86_64-pc-windows-msvc.zip`（489887 B，SHA256 `1ea04abfd77fbfba5a12565da4b7ea2475a955feda203dc4263e08d2bf6f8ae9`）；`release` job 生成并上传 `SHA256SUMS.txt`（215 B，SHA256 `13319872ae2bf0bb92d6028d28e85495d2c50ce7fad7fa7ea535bd29e7577068`）；经 API 上传 `shell-launch.exe`（188613632 B，SHA256 `93462d201286d85a140457c579abc3b0217ef125e6e433697ef3d94ac5b37c9d`，asset id `981751821`），Release id `506098259`，notes `C:/tmp/rel-hs-134.md`；根仓 `v3.7.4`（`b603d79`）tag 与 Release 已创建（Release id `506100112`，notes `C:/tmp/rel-root-374.md`）。
- **第七轮续（2027-01-01，自主推进）**：fork **`0011`（Get Installed Related Apps）** —— `Navigator.webidl` 新增 `RelatedApplication` 字典与 `[SecureContext] Promise<sequence<RelatedApplication>> getInstalledRelatedApps()`，`Bindings.conf` 登记 `Navigator.realm` 方法，`navigator.rs` 在 iframe 内以 `InvalidStateError` 拒绝、顶层解析为空序列；`installedapp/` 2 测试 **2/2 as expected**（原 0/2）。`webmessaging/postMessage_CryptoKey_insecure.sub.html` 单用例复跑 `EXIT=0`（`Expected results: 2 / Unexpected results: 0`，top3 的 `TIMEOUT [expected OK]` 未再复现）。`win-input-test.ps1` 干净实跑 **`ASSERT_OK checks=20`**（`PS_EXIT=0`，`frames=757 … exit=0`）。补丁链 15 → 16 个；Windows `shell-launch.exe` 重编含 `0008–0011`（188613632 B，SHA256 `93462d201286d85a140457c579abc3b0217ef125e6e433697ef3d94ac5b37c9d`，asset id `981751821`）替换 `human-shell` `v1.3.4` Release 资产（旧资产 `981669511` 已删除）。
- **稳定性第三阶段 · 300 s soak（含 `0008` 的 `servo-bridge`）**：301.3 s / 192 轮 / **0 错误** / 18 节点稳定；`browserd-mcp` RSS 7380→8008 KB（max 8008 KB），`servo-bridge` RSS 299144→314876 KB（max 319376 KB，期间 GC 回落）；对照 0007 的 300 s soak（300.8 s / 190 轮 / 0 错误 / bridge 300864→287164 KB，max 319432 KB）同一量级，无回退。
- **`servo-core` wpt-smoke CI（16 补丁链）**：run `53085754691`（`c0065c0`，0004–0010 链）**success**：step 6 clone+patches ✓、step 7 build servoshell ✓（6m17s）、step 8 WPT subset ✓（3m40s）；run `53086759422`（`652e10f`，含 `0011` 的 16 补丁链）**success**：step 6 `clone servo v0.9.0 + fork patches (incl. 0004-0011)` ✓（27s）、step 7 build servoshell ✓（8m54s）、step 8 WPT subset ✓（4m16s）。
- **开销备注**：`0008` 在 `handle_messages` 每批消息读一次 `JSGC_BYTES`（`JS_GetGCParameter`），`PROBE_N=1500` 导航探针从 30.5 s（0007）到 31.6 s（0008–0010），约 +3.6%，可接受。
- **第八轮（2027-01-01，用户「都做完」）**：`trusted-types` P2 结案（无需 fork 补丁：`crypto.subtle` 在当前 fork 构建已暴露；两用例 2/2、`WebCryptoAPI/digest/` 2/2、`trusted-types/` 249/250 且唯一意外单跑通过）；`shell-launch` 缩放持久化（`PaneSession.zoom`）、地址栏 `about:`/`file:` typed 建议、另存页面绝对 URL（`SAVE_PAGE_JS`）、图谱 Spool 标题/正文原子读取（修复 MCP 回归 `graph hit index=0` 竞态）；单测 7+7 passed，WSL2 普通（含图谱）+ MCP `LAUNCH_REGRESSION_EXIT=0`；Windows exe 重编 188619264 B（SHA256 `17650ab9…30f7`，asset id `982038268`）；发布 `human-shell` `v1.3.5`（run `53093589105` **success**，Release id `506162670`，notes `C:/tmp/rel-hs-135.md`）与根仓 `v3.7.5`（Release id `506164205`）；`servo-core` `c8a1885`；`browse-graph` 无改动。
- **第十一轮（2027-01-01，用户「全部做完」）**：`shell-launch-ci.yml`（`shell-launch` job：fmt + 8 单测 + Xvfb `regression.sh`；`coverage` job：`cargo llvm-cov` 行覆盖 8.6%（505/5887），门槛 8）run `53123481632`/`53126701103` success；Windows `shell-launch.exe` 改 `--release` 构建 118259712 B（SHA256 `b64a24373b6f7862217ee3694709f6230601b2d934ac086b66ec91f124783555`，debug 188689408 B）；`browserd-mcp` 长时内存无界增长修复（`servo-core` `ec1e362`：`AUDIT_CAP=1024`/`REPLAY_CAP=1024`/`HISTORY_CAP=256`/`ACTION_LOG_CAP=4096` + 测试 `audit_replay_and_history_stay_bounded`），40 分钟 soak `seconds=2401.2 / cycles=1501 / errors=0`，`browserd-mcp` RSS 持平 9920 KB 达 690 s / 432 轮；查找大小写不敏感、下载上限 16 MiB；文档刷新（复查评估/构建验收报告/验收对照/两份 README）；发布 `human-shell` `v1.3.8`（`091e768`，run `53127070544` **success**，Release id `506381629`，notes `C:/tmp/rel-hs-138.md`）与根仓 `v3.7.8`（Release id `506389272`）；`servo-core` `2b3cf76`；`browse-graph` 无改动（`196b268`）。
- **第十轮（2027-01-01，用户「继续」）**：`shell-launch` 页内查找上一个（`run_find(query, dir)`，`Shift+Enter` → `prev`，日志 `dir=next|prev|first`）与 `Ctrl+Shift+T` 重开关闭的标签页（`closed_tabs` 栈最多 16 个，`tab reopen index=…/… title=…`、`tab reopen count=N`）；单测 8 passed、`cargo fmt -- --check` 0 差异、`regression.sh` 主运行 `--seconds 96 → 104` + 新断言、WSL2 普通（含图谱）+ MCP `LAUNCH_REGRESSION_EXIT=0`；Windows exe 构建自动化结论为 CI 不可行（需本机 fork + 预编译 mozjs `MOZJS_ARCHIVE`），改为仓库内补传脚本 `tools/shell-launch/upload-release-exe.sh <tag> <exe> [repo]`（删同名资产后上传、连接重置最多重试 4 次、`422 already_exists` 删旧重传；`v1.3.6` 重传 `982170917` → `982491305`，`v1.3.7` 补传 3 次重置后第 4 次成功 asset `982583475`）；Windows `shell-launch.exe` 重编 188689408 B（SHA256 `66f9472d…8fd8f`）无输入注入冒烟通过；发布 `human-shell` `v1.3.7`（`ead2d12`，run `53108584684` **success**，Release id `506253001`，notes `C:/tmp/rel-hs-137.md`）；根仓 tag `v3.7.7`（Release id `506282358`）；`servo-core`（`2754d72`）与 `browse-graph`（`196b268`）无改动。
- **1 小时 soak（2027-01-01，第十轮）**：`SOAK_SECONDS=3600`（`servo-bridge` + `browserd-mcp`，每轮导航 `http://127.0.0.1:8794/page.html`，WSL2 `DISPLAY=:99`）→ `/tmp/soak-3600.json`：`seconds=3600.2` / `cycles=2319` / **`errors=0`** / `nodes_last=18`，`rss_kb_first={mcp:7416, bridge:300460}` → `rss_kb_last={mcp:11984, bridge:322984}`（max `mcp 11984` / `bridge 325672`），`rss_timeline` 338 个采样，结尾 `SOAK_OK cycles=2319 errors=0`；`servo-bridge` RSS 在 316–326 MB 锯齿（GC 回落，无单调上涨），`browserd-mcp` 1 小时 +4.6 MB（≈2 KB/轮，缓慢增长）。
- **第九轮（2027-01-01，用户「按推荐来 一次性做完」）**：`WebCryptoAPI/` 全目录复测 **340/340 as expected**（226.4 s，`EXIT=0`；无需补丁，旧二进制未暴露 `crypto.subtle`）；`shell-launch` 第二批：`<a download>`/`<area download>` 下载（`UserContentManager` 注入钩子 + `alert` 哨兵 + 落盘到工作区目录，`download saved path=… bytes=… name="…" mime="…" pane=…`；`Content-Disposition: attachment` 不支持）、标签页会话持久化（`<workspace>.tabs.json`，`tabs saved/loaded/restored`）、历史 `Delete`（`history remove`）、书签 `F2` 改名（`bookmark rename`）+ `Delete` 立即写盘；单测 8+7 passed、WSL2 普通（含图谱）+ MCP `LAUNCH_REGRESSION_EXIT=0`、Windows exe 重编 188687360 B（SHA256 `9357bc9e…3a4a`）；发布 `human-shell` `v1.3.6`（`abb3d1c`，run `53096911939` **success**，Release id `506184308`，notes `C:/tmp/rel-hs-136.md`）与根仓 `v3.7.6`（Release id `506195731`）；`servo-core` `2754d72`；`browse-graph` 无改动。
