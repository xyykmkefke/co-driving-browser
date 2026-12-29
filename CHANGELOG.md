# Changelog

个人人机共驾浏览器集群 · 立项总书 v3.4 与 Gate 0–3 交付记录

## v3.4 — 2026-12-29

### Highlights

- **Gate 0（0a/0b/0c）通过**：无窗口缓存驻留全通（0a）；0px 几何等价与 DisplayList 截断绘制归零、SHM 令牌双缓冲与违约写槽 0 panic（0b）；Linux seccomp-bpf + userns / macOS Seatbelt 沙箱与 250ms 热轮换（0c，C2 via CI）。
- **Gate 1 通过**：ACL 矩阵、写三元组/幂等/lease 抢占、`SetTrustedInputValue`（fork 原生入口）、入口脱敏、Rust `SpoolWriter` → 真 `bg-cli` 闭环。
- **Gate 2 第 2 项（`browse-graph`）通过**：`jieba-rs` 双模分词 + FTS5 三级检索（10k 节点 `p50 9.184ms` / `p95 10.549ms`）、只读 MCP（令牌认证 + 域 ACL + 审计 + 防注入）、删库全量灾备重建 `missing_cas=0`。
- **Gate 2 第 1 项（`human-shell`）本机可验证部分通过**：平台无关核心（三段式坐标/平铺/IME 状态机/页内查找/`<select>` 浮层/帧调度器）、`tools/shell-servo-smoke` 直接 `RenderingContext` 接线 + 真实 GL Fence + 4 窗格 GPU 合成 pass（WSL2 Xvfb 与 Windows 原生 WGL）、S8 Linux `fcitx5`/`ibus` 通过（macOS 原生拼音待对应平台）。
- **Gate 3（`servo-core`）通过（B1–B18）**：`browserd-mcp` 完整适配器、`zenith-arbiter` / `zenith-shm` / `zenith-pool` / `chaos-suite`、`RealContentPool` + `pool-ctl`、`gate3/servo-bridge` 驱动真实 Servo `WebView`（`navigate`/`step_action`/`semantic.get_tree`/`wait`/`key`/`screenshot`/`mouse`/`history`/`type`/`scroll`/`select`）、真实站点登录/登出/负向/第二站点/验证码接管流程、WPT 全量 `dom/`（865 测试）与 `html/` 子集（1821 测试）。
- **Gate 3（`human-shell`）通过（D1–D14，本机可验证部分）**：Handoff Dock、Split & Delegate、租约感知内存仲裁、命令面板、工作区持久化、`tools/winit-smoke` 真实窗口事件循环与键位/命令面板/Handoff Dock 回归脚本。
- **Gate 3（`browse-graph`）通过（T1–T8）**：`text_simhash` 近重复聚类、`browse-graphd`、Spool 混沌回归、开放格式导出、完整性校验、只读聚合工具 `list_gaps`/`graph_stats`。
- **工程化**：三仓 Linux CI（`linux-tests.yml`）+ `human-shell`/`browse-graph` macOS CI（`macos-tests.yml`）+ `servo-core` macOS `b14-macos-servo-bridge`；Windows 构建 target 迁至 `D:/capy-build/` 并加 `disk-guard.ps1` 磁盘守卫；四仓标准化（README / CHANGELOG / LICENSE / NOTICE）。

### Docs

- `README.md`、`STATUS.md`、`ACCEPTANCE.md`、`PLAN-15H.md`、`00-总书/`；各仓 `gate*/探针清单.md`、`gate3/REPRO.md`。

### Tests

- 三仓单元/集成测试：`servo-core` 27 passed（Windows）/ 29 passed（Linux）、`browse-graph` 21 passed、`human-shell` 26 passed。
- 端到端：`e2e_drive.py` / `key_screenshot_e2e.py` / `interaction_e2e.py` / `form_controls_e2e.py` 在 WSL2、Windows 原生与 macOS CI 均通过。
