# AIRCAT v0.11.0-beta

A local Rust MCP guardrail layer for AI coding agents — enforcing fail-closed workspace boundaries, hard payload caps, managed offline tests, and local audit stats. Built to cut wall-clock wait time and keep long coding sessions from blowing up context windows (whether you pay per token or run on a subscription like OpenCode Go).

In one matched DSH / DeepSeek long-task run, wall-clock time dropped from 442.8s to 212.1s (-52.1%; ~19.6% faster even after stripping the baseline's ACL detour), steps fell from 70 to 33, and total tokens fell from 7.95M to 2.67M (est. API cost -45.3%; both runs still had a production compatibility defect, so this is a speed/cost/workflow benchmark, not a quality win).

10-slot closed beta for Windows x64; binaries are privately distributed for personal evaluation only. English release: TBD. No public download is available.

## AIRCAT 解决什么问题（不只是省 Token）

一个纯本地 Rust MCP 工具层，服务于 AI 编程中的跨文件检索、按需读取、Git 检查和受管离线测试。它不替换模型，也不改变模型本身的推理能力，而是替 AI 编程代理加上**提效路由、上下文护栏、安全边界与可观测账本**：

- **更短的端到端交付耗时（任务完成速度更快）**：不改变模型本身的生成速度，而是靠批量读搜砍掉多余往返步数、靠回包截断压缩上下文膨胀与冗余输出，缩短整轮任务的等待时间（实测复杂长任务耗时从 442.8 s 降至 212.1 s，模型步数从 70 降至 33；剔除对照组 ACL 环境折返后，耗时仍低约 19.6%）。
- **上下文防膨胀（长会话续航）**：按需批量读搜 + 按工具类型设置硬性回包上限。挡住模型一口吞下大 JSON、构建产物或刷屏日志，避免上下文滚雪球触发提前压缩——按量计费能降本，OpenCode Go 这类包月订阅也能让额度更耐造、减少长对话降智。
- **Fail-Closed 与默认只读边界**：默认只读（`READ-ONLY`）写策略，显式注册工作区边界；未授权不越界，非法参数（如错误正则）明确拒止，不把宿主工具静默放飞。
- **受管离线测试与受控 Git 检查**：内置 `pytest` / `vitest` 受管测试画像（支持合并执行、超时控制与失败回包截断，减少原生 Shell 折返与日志刷屏），以及带范围约束的 Git 历史与差异检查。
- **本地离线审计战报 + 多宿主接入**：自带本地终端统计面板，直接查看调用分布、截断次数、平均回包体积与错误定位，代码与日志不出本机。当前优先验证 DSH 与 OpenCode（含 OpenCode Go），Codex 为兼容模式；支持重跑安装器增量接入多个宿主。
  > OpenCode Go 是独立的模型订阅服务，AIRCAT 不提供模型或订阅额度。

  ## 适合谁用

- **跑长会话 / 全自动代理的重度用户**：在 DSH、OpenCode 等宿主里经常单会话跑几十轮连续开发、跨文件重构或长链路调试，最怕中途上下文失控、提前触发压缩导致缓存失效和模型降智。
- **仓里有“大文件雷区”的真实项目**：例如独立游戏或前端/全栈多模块仓，含大 JSON、数值配置表、自动生成构建产物或刷屏日志——光靠 `AGENTS.md` 提示词管不住模型手贱全量读入，需要工具层硬截断兜底。
- **订阅制额度焦虑者 & 按量 API 付费者**：用 OpenCode Go 这类订阅服务，想让固定额度更耐造、少撞限流；或用按量 API，想把复杂长任务的端到端等待时间和账单同时压下来。
- **高频跨文件检索与反复跑测试的开发者**：经常在多目录间查代码、跑 `pytest` / `vitest`，受够了原生工具多次往返干等，或测试报错日志一口气吃爆上下文。

## 真实 A/B 账本（一个复杂长任务）

同一代码基线、任务要求、DSH 0.4.0-rc.1、DeepSeek Flash 高推理档位；A 为原生，B 为 AIRCAT。仅统计正式会话，非所有场景的平均值。

| 指标 | A 原生 | B AIRCAT | B 相对 A |
| :--- | ---: | ---: | ---: |
| 耗时 | 442.8 s | 212.1 s | -52.09% |
| 模型步数 | 70 | 33 | -52.86% |
| 总 Token | 7,952,284 | 2,667,537 | -66.46% |
| 未缓存输入 | 129,956 | 65,650 | -49.48% |
| 缓存输入 | 7,746,688 | 2,550,656 | -67.07% |
| 输出 Token（含模型记录的推理） | 75,640 | 51,231 | -32.27% |
| 工具调用 | 89 | 78 | -12.36% |
| 工具返回正文 UTF-8 字节 | 419,251 | 212,208 | -49.38% |
| 估算 API 费用（人民币） | ¥0.58745 | ¥0.32159 | -45.26% |
| 指定离线测试 | 234 passed / 4 skipped / 0 failed | 227 passed / 4 skipped / 0 failed | 均 exit=0 |

费用按本场使用的 DeepSeek 非高峰费率估算（每百万 Token：未缓存输入 ¥1、缓存输入 ¥0.02、输出 ¥4），不是实际账单或订阅额度。

**重要背景**：A 遇到 Windows 临时目录 ACL 权限错误，花费额外步骤修复测试环境；B 的受管测试没有遇到同类折返。仅从 A 账本中扣除已识别的 ACL 处理阶段，估算费用仍低约 30.6%，耗时低约 19.6%；这只是敏感性计算，不是一次新的公平复测。此外，两组都存在同一生产数据兼容性缺陷，A 的边界测试覆盖更充分，双方均未通过最终质量放行。因此这里仅展示耗时、成本及流程指标，不能宣称 B 的交付质量更高。

## 反面结果与适用边界

- `pytest` 失败风暴任务中，首次受管测试回包缩小约 61.9%，但 B 正式答题估算费用反涨 `[核对：12.7% 或 约 23%]`；若纳入赛后追问，则约 25.1%。两组仍存在漏测的业务缺陷。所以一分钟左右的短任务，工具回包减少并不必然带来整场费用下降。
- Codex Astra 6.3 原生工具和编排能力较强，实测部分长任务三次有两次可以有效减少未缓存输入以及输出的 Token 消耗，但优势比例不如 DSH 平台；短任务收益更不稳定。
- 简单单文件修改、几步即可完成的任务、纯问答及纯推理，不适合为了节省 Token 强制接入。
- 3D 视觉、图片比较、渲染与像素分析的主要消耗不在文本读搜；目前不提供视觉压缩或渲染加速。
- 效果受模型、宿主、路由选择、代码规模、缓存及任务类型影响，不保证固定节省比例。

## 内测（10 人，暂不公开下载）

- **环境要求**：Windows x64，愿意安装本地 EXE，并使用 DSH、OpenCode（含 Go）或 Codex。
- **优先招募**：已有真实项目、常处理跨文件长任务（如含大 JSON/配置表或反复构建测试的仓）、常受限于等待时间、上下文膨胀或订阅额度的开发者。
- **参与方式**：正常开发即可；欢迎跑 A/B 测试，并分享脱敏后的宿主账单、本地工具统计、失败情况及使用体验。
- **分发方式**：二进制只通过私下渠道发给确认的内测者，无公开下载链接。仅限个人闭源评估，条款见 `LICENSE`。

## 配置与完整性核验

- `examples/mcp-config.example.json` 展示 DSH 的 MCP 插入节点（用 JSON 表示 YAML 等价结构）及 OpenCode 本地 MCP 的最小配置。两者分别合入各自宿主的配置，不是同一个可直接加载的文件。替换路径占位符后使用；正式安装/卸载以随附安装器及说明为准。示例仅挂载 MCP，不包含 Guard、工作区注册、权限或自动配置变更。
- `SHA256SUMS` 记录本次闭源评估 EXE 的 SHA-256，用于核对私发文件是否一致。仓库不包含二进制或 Rust 源码。

> 本仓仅为信息说明及配置示例，不是开源软件发行仓。
