# 接下来 15 小时自主工作计划（2026-12-29 16:50 UTC → 2026-12-30 07:50 UTC）

> 原则：只记录**已实测**结果；每项都有明确产出与验收命令；不阻塞等待后台任务（每 ~10–15 分钟短检查并汇报）；Windows 构建 target 在 `D:/capy-build/`（C: 不写大缓存）；每完成一项即提交并推送对应仓库。
> 任务量按「尽可能多」排，未完成不影响已交付部分。

## 0. 正在进行（T+0 → T+1.5h）

| # | 任务 | 产出 / 验收 | 状态 |
|---|------|-------------|------|
| 0.1 | `html/browsers`（841 测试）+ `html/` 小目录（~430 测试）WPT 重跑（设备离线时在 155/841 中断，已用 4 进程重启） | `/root/g3/wpt-html-browsers.log`、`/root/g3/wpt-html-small.log` 出现 `Ran N tests` 汇总 | 进行中 |
| 0.2 | 0.1 结果写入 `servo-core/gate3/探针清单.md` B16、`STATUS.md`、`ACCEPTANCE.md`、`servo-core/README.md` 并提交推送 | 根仓 + servo-core `origin/main` 同步 | 待 0.1 |

## 1. WPT 覆盖扩展（T+1h → T+7h，后台长跑 + 分段写文档）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 1.1 | `css/` 代表目录第一批：`css/css-color`、`css/css-variables`、`css/css-cascade`、`css/css-text` | 每目录日志 `/root/g3/wpt-css-*.log` + 汇总行，写入 B16 |
| 1.2 | `css/` 第二批：`css/css-flexbox`、`css/selectors`、`css/css-sizing`、`css/css-overflow` | 同上 |
| 1.3 | `fetch/`（fetch API 全套） | 日志 + 汇总 |
| 1.4 | `workers/`、`encoding/`、`streams/` | 日志 + 汇总 |
| 1.5 | `FileAPI/`、`IndexedDB/`、`WebCryptoAPI/` | 日志 + 汇总 |
| 1.6 | `pointerevents/`、`resize-observer/`、`intersection-observer/`、`selection/`、`focus/` | 日志 + 汇总 |
| 1.7 | 新建 `servo-core/gate3/wpt-results.md`：全部已跑目录汇总表（目录 / 测试数 / as expected / 失败分类 / 日志路径 / 结论） | 文档 + 推送 |
| 1.8 | 新建 `servo-core/gate3/wpt-run.sh`：可复现 WPT 脚本（参数化目录列表、进程数、日志路径） | 脚本 + `REPRO.md` 引用 |

## 2. 工程化与仓库标准补全（T+1h → T+4h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 2.1 | 三仓 CI 加 `cargo clippy --workspace --all-targets -- -D warnings` 步骤（WSL 已验证 0 警告） | workflow 更新 + CI 绿 |
| 2.2 | 手动触发三仓 `linux-tests.yml`（及 `human-shell`/`browse-graph` `macos-tests.yml`），确认 `cargo fmt --check` 与新 clippy 步骤通过 | **受阻（外部）**：GitHub Actions 作业 6 秒即失败且无步骤，check-run annotation 为「The job was not started because recent account payments have failed or your spending limit needs to be increased」——账号计费/额度问题，需用户在 Billing & plans 处理。已本地校验 7 个 workflow YAML 全部合法，等价步骤（fmt/clippy/test）在 Windows + WSL2 全部通过 |
| 2.3 | GitHub 标准文件：四仓 `CONTRIBUTING.md`、`.github/ISSUE_TEMPLATE/{bug_report,feature_request}.md`、`.github/PULL_REQUEST_TEMPLATE.md`、`SECURITY.md` | 文件 + 推送 |
| 2.4 | 四仓 `docs/ARCHITECTURE.md`（mermaid：servo-core 控制面/SHM/内容进程、human-shell 壳层、browse-graph 数据流、集群总图） | 文档 |
| 2.5 | Windows 原生复跑三仓 `cargo test`（fmt 后代码） | 27 / 21 / 26 passed 记录 |
| 2.6 | `servo-core/gate3/REPRO.md` 增加 WPT 复现章节（各目录命令 + 预期汇总） | 文档 |

## 3. 代码质量与性能（T+4h → T+9h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 3.1 | `browse-graph` `rebuild` 性能：10k 节点 `bg-cli bench` 重建计时 | 已完成（`c55f222`）：逐条 `set_ledger_seq`/`set_stream_watermark` 改内存归并循环外各写一次；同负载 2960.5ms → 2399.7ms（约 -19%），空闲复测 1921.1ms；查询 `p50=8.908ms / p95=10.317ms` PASS |
| 3.2 | `browse-graph` `near_duplicates` 优化（候选分桶/前缀过滤）或给出结论 | 已完成（`c55f222`）：`bg-cli bench` 加计时行，10k 节点 `max_distance=24` 9.4ms（命中 3359）→ 全表扫描已满足，暂不分桶 |
| 3.3 | `servo-core` `zenith-arbiter` 补充测试（冷驱逐边界、背压、租约抢占） | 新增测试通过 |
| 3.4 | `human-shell` `shell-ime` 候选窗坐标 + `shell-tiling` 多窗格布局补充测试 | 新增测试通过 |
| 3.5 | `servo-core` `mask_secrets` 追加矩阵用例（token/JWT/邮箱/手机号/URL query） | 测试通过 |
| 3.6 | 三仓 `cargo test --workspace` + `cargo fmt --check` + `cargo clippy` 全量复跑 | 测试数记录 |

## 4. 真实站点与端到端复跑（T+9h → T+12h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 4.1 | 重跑 `e2e_drive.py`（单进程 + 多进程）、`key_screenshot_e2e.py`、`interaction_e2e.py`、`form_controls_e2e.py`（WSL） | 全 `EXIT=0` |
| 4.2 | 重跑 `login_flow.py` / `login_flow_negative.py` / `logout_flow.py` / `login_flow_site2.py` / `captcha_handoff.py`（外网依赖） | 结果记录（成功或网络原因） |
| 4.3 | 重跑 `perf_baseline.py` / `site_baseline.py`（8 站） | 数据表更新 |
| 4.4 | 重跑 `real_worker_e2e.py`（B15） | 日志 |
| 4.5 | 重跑 `human-shell/tools/winit-smoke/regression.sh`（纯键位 + MCP）与 `shell-servo-smoke`（WSL Xvfb） | `REGRESSION_EXIT=0`、`APP_EXIT=0` |
| 4.6 | Windows 原生复跑 `winit-smoke` + `browserd-mcp` + `servo-bridge` 链路 | 记录 |

## 5. 收尾（T+12h → T+15h）

| # | 任务 | 产出 / 验收 |
|---|------|-------------|
| 5.1 | 结果写入本文件 §8、`STATUS.md`、`ACCEPTANCE.md`、`servo-core/README.md`、各仓 `CHANGELOG.md` | 文档 |
| 5.2 | 四仓提交推送 + `origin/main` 同步核对 | 四仓同步 |
| 5.3 | WPT 日志镜像到 `D:/capy-build/wpt-logs/`，磁盘空间记录 | 空间记录 |

## 6. 任务池（有余力继续做，按优先级）

- P1：`css/css-grid`（3826）、`css/css-transforms`（1248）、`css/css-contain`（836）分批跑。
- P1：`servo-core` `gate3/wpt-results.md` 增加「失败归因」小节（Servo 上游缺失 vs 本项目回归）。
- P2：`human-shell` `shell-hud` 增加更多确定性状态快照测试（命令面板过滤、Handoff Dock 状态）。
- P2：`browse-graph` `bg-cli bench` 增加 `near_duplicates` / `rebuild` 耗时基准。
- P3：四仓 README 增加 mermaid 架构图链接与「参考/致谢」小节。
- P3：`servo-core/gate3/servo-bridge/README.md` 补充 `wpt-run.sh` 与 `wpt-results.md` 链接。

## 7. 风险与降级

- **WPT 长跑**：每个目录单独日志（`/root/g3/wpt-*.log`）；后台 op 6h 超时前切换目录；日志镜像到 `D:/capy-build/wpt-logs/`；设备离线中断时从日志解析已跑部分并重启该目录。
- **外网依赖任务**（真实站点登录/基线）：失败不阻塞，如实记录原因。
- **磁盘**：Windows 构建 target 在 `D:/capy-build/`，C: 不写大缓存；WSL 磁盘 891GB 可用。
- **GitHub 网络**：推送/gh API 间歇失败，用重试循环（最多 20–25 次）。

## 8. 执行结果（收尾时填写）

（待填）
