# 集群架构（ARCHITECTURE）

> 个人人机共驾浏览器集群：三个独立仓库 + 一个文档仓，契约 1–5 贯穿控制面、壳层与记忆层。

## 总览

```mermaid
flowchart LR
  subgraph Human["Human（唯一持能力令牌）"]
    H1["全键盘流 / 命令面板 / Handoff Dock"]
  end
  subgraph Agents["Agents（受 ACL 约束）"]
    A1["browserd-mcp 工具调用"]
  end
  subgraph SC["servo-core"]
    MCP["bin/browserd-mcp<br/>ACL · 写三元组 · 出口 PEP · 脱敏 · 审计"]
    ARB["zenith-arbiter<br/>租约感知内存仲裁"]
    SHM["zenith-shm<br/>双缓冲 SHM + CRC/rkyv 校验"]
    POOL["zenith-pool<br/>RealContentPool + pool-ctl"]
    BR["gate3/servo-bridge<br/>无窗口真实 Servo WebView"]
    SPOOL["SpoolWriter<br/>脱敏事件流"]
  end
  subgraph HS["human-shell"]
    APP["shell-app<br/>winit 事件循环 / 帧调度 / ShellSession"]
    COMP["shell-compositor<br/>GPU Fence / 显存预算"]
    TILE["shell-tiling / shell-ime / shell-widgets / shell-hud"]
  end
  subgraph BG["browse-graph"]
    LEDGER["graph-ledger<br/>CRC32 · 原子 Ack · ledger.jsonl"]
    CAS["graph-cas<br/>SHA-256 + text_simhash"]
    IDX["graph-index<br/>SQLite FTS5"]
    MCPG["graph-mcp<br/>只读 MCP（令牌 + 域 ACL）"]
    CLI["bg-cli / browse-graphd"]
  end

  H1 --> APP
  A1 --> MCP
  MCP -->|stdio JSON-RPC| BR
  MCP --> SHM
  MCP --> ARB
  ARB --> POOL
  POOL --> BR
  BR -->|脱敏语义树| SPOOL
  APP --> COMP
  APP --> TILE
  COMP --> SHM
  SPOOL -->|spool/*.jsonl| LEDGER
  LEDGER --> CAS
  LEDGER --> IDX
  IDX --> MCPG
  IDX --> CLI
  MCPG -->|只读查询| Agents
```

## 门禁与契约映射

| 门禁 | 内容 | 仓库 | 证据 |
| --- | --- | --- | --- |
| Gate 0a/0b/0c | 无窗口缓存驻留、0px 几何等价与 SHM 契约、沙箱与热轮换 | `servo-core` | `servo-core/gate0{a,b,c}/探针清单.md` |
| Gate 1 | 控制面 ACL / 写三元组 / `SetTrustedInputValue` / 入口脱敏 / Spool | `servo-core` | `servo-core/gate1/探针清单.md` |
| Gate 2 第 1 项 | 壳层：三段式坐标 / 平铺 / IME / 页内查找 / `<select>` 浮层 / 帧调度 / S9 GPU 合成 | `human-shell` | `human-shell/docs/gate2-探针清单.md` |
| Gate 2 第 2 项 | 本地因果图谱：双模分词 + FTS5 + 域 ACL MCP + 灾备重建 | `browse-graph` | `browse-graph/docs/gate2-探针清单.md` |
| Gate 3（`servo-core`） | B1–B18：适配器、仲裁、SHM、内容进程池、混沌、真实 Servo 端到端、WPT | `servo-core` | `servo-core/gate3/探针清单.md` |
| Gate 3（`human-shell`） | D1–D14：Handoff Dock、Split & Delegate、内存仲裁、命令面板、工作区持久化 | `human-shell` | `human-shell/docs/gate3-探针清单.md` |
| Gate 3（`browse-graph`） | T1–T8：近重复、daemon、Spool 混沌、导出、校验、只读聚合工具 | `browse-graph` | `browse-graph/docs/gate3-探针清单.md` |

## 子图

- `servo-core/docs/ARCHITECTURE.md`
- `human-shell/docs/ARCHITECTURE.md`
- `browse-graph/docs/ARCHITECTURE.md`
