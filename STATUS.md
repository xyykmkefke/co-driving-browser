# 项目进度总览（截至 2026-12-28）

> 四个仓库：根仓 `co-driving-browser` + `servo-core` + `human-shell` + `browse-graph`，均以 `main` 为唯一分支并同步 `origin/main`。
> 本文件只记录**已实测**的状态；未验证项明确标注「待对应平台 / 待联调」。

## 门禁状态

| 门禁 | 状态 | 证据 |
| --- | --- | --- |
| Gate 0a | ✔ 通过 | [`servo-core/gate0a/探针清单.md`](servo-core/gate0a/探针清单.md) |
| Gate 0b | ✔ 通过 | [`servo-core/gate0b/探针清单.md`](servo-core/gate0b/探针清单.md) |
| Gate 0c | ✔ 通过（含 macOS C2 via CI） | [`servo-core/gate0c/探针清单.md`](servo-core/gate0c/探针清单.md) |
| Gate 1 | ✔ 通过（G1–G5，含 fork 原生 `SetTrustedInputValue`） | [`servo-core/gate1/探针清单.md`](servo-core/gate1/探针清单.md) |
| Gate 2 第 2 项（`browse-graph`） | ✔ 通过（双模检索 p50 9.18ms / p95 10.55ms、域 ACL + 防注入 MCP、删库重建 `missing_cas=0`） | [`browse-graph/docs/gate2-探针清单.md`](browse-graph/docs/gate2-探针清单.md) |
| Gate 2 第 1 项（`human-shell`） | ◑ 平台无关核心通过（S1–S7）；S8 输入法矩阵 / S9 winit+servo 接线待对应平台 | [`human-shell/docs/gate2-探针清单.md`](human-shell/docs/gate2-探针清单.md) |
| Gate 3（`browse-graph` 侧） | ✔ 通过（T1–T8：simhash 近重复、`browse-graphd`、Spool 混沌回归、开放格式导出、完整性校验、MCP 只读聚合工具 `list_gaps`/`graph_stats`） | [`browse-graph/docs/gate3-探针清单.md`](browse-graph/docs/gate3-探针清单.md) |
| Gate 3（`servo-core` 侧） | ✔ 通过（B1–B14：`browserd-mcp` 完整适配器、`zenith-arbiter`、`zenith-shm`（Linux 真实 `memfd` 双映射 + `rkyv` 校验）、`zenith-pool`、`chaos-suite` 5 场景、适配器↔Worker 池联动、语义树返回脱敏、MCP 协议兼容、SHM 帧校验与强杀轮换联动、`gate3/servo-bridge` 在 WSL2 驱动真实 Servo `WebView` 端到端（`navigate`/`step_action`/`semantic.get_tree`，含多进程内容子进程）） | [`servo-core/gate3/探针清单.md`](servo-core/gate3/探针清单.md) |
| Gate 3（`human-shell` 侧） | ◑ 平台无关核心通过（D1–D3、D5–D13）；D4 真实窗口/控制面联调待对应平台 | [`human-shell/docs/gate3-探针清单.md`](human-shell/docs/gate3-探针清单.md) |

## 本机可验证的测试规模（Windows + WSL2 Linux，2026-12-28）

| 仓库 | 测试 | Windows | Linux（WSL2 Ubuntu 24.04） |
| --- | --- | --- | --- |
| `servo-core` | `browserd-mcp` gate3 10、`chaos-suite` 1、`zenith-arbiter` 2、`zenith-ipc` gate1 5、`zenith-pool` 2、`zenith-shm` 6（Linux 7，含真实 `memfd` 双映射） | 26 passed / 0 failed | 27 passed / 0 failed |
| `browse-graph` | graph-cas 3、graph-dag 3、graph-index 6、graph-ingest chaos 4、graph-ledger 1、graph-mcp 2 + gate2 1 | 20 passed / 0 failed | 20 passed / 0 failed |
| `human-shell` | shell-app 6、shell-compositor 3、shell-hud 5、shell-ime 3、shell-tiling 4、shell-widgets 3 | 24 passed / 0 failed | 24 passed / 0 failed |

## 仍未做（需对应平台 / 真实 Servo / 网络环境）

- `human-shell` Gate 2 S8：macOS 原生拼音、Linux `fcitx5`/`ibus` 三段式坐标零偏移矩阵。
- `human-shell` Gate 2 S9 / Gate 3 D4：winit 事件循环 + `shell-compositor` 真实 GPU Fence 合成 + `servo-core` `WebView`/`RenderingContext` 联调。
- `servo-core`：Windows / macOS 侧 `browserd-mcp` 驱动真实 Servo `WebView`（Linux/WSL2 已通过 `gate3/servo-bridge` 实跑 B14；未配置 `BROWSERD_SERVO_BRIDGE` 时仍走适配器内占位）；`zenith-pool` 真实 Servo Content Worker 预热池接线（当前为 `mock-worker` 子进程）。
- Gate 3 第 2 项剩余：WPT 核心子集回归、常访问站点登录/挑战通过率基线报告。
- `browse-graph`：`rebuild` 在 10k 节点 debug 构建约 97s（仅记录未优化）；`near_duplicates` 为全表扫描（10k 内可接受）。

## 下一步建议顺序

1. 在 macOS / Linux 桌面补 S8 输入法矩阵与 S9/D4 真实窗口联调（`shell-app` 事件循环接 `shell-compositor` + `servo-core`）。
2. 在 WSL fork 上让 `zenith-pool` 管理真实 Servo Content Worker（`browserd-mcp` 的 `navigate`/`semantic.get_tree` 已通过 `gate3/servo-bridge` 接到真实 `WebView`，见 B14）。
3. 搭 WPT 核心子集回归与常访问站点登录/挑战基线（需要真实 Servo 构建与网络）。
