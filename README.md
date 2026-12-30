# AIRCAT v0.11.0-beta

A local MCP tool for controlled code retrieval, managed tests, and smaller tool responses in AI coding agents.
In one matched DSH / DeepSeek long-task run, steps fell from 70 to 33 and total tokens from 7.95M to 2.67M.
Estimated API cost fell 45.3%; both solutions still had a production compatibility defect, so this is not a quality win.
10-slot closed beta for Windows x64; binaries are privately distributed for personal evaluation only.
English release: TBD. No public download is available.

## AIRCAT 是什么

一个本地 Rust MCP 工具层，服务于 AI 编程中的跨文件检索、按需读取、Git 检查和受管离线测试。它不替换模型，也不改变模型本身的推理能力。

- 控制工具回包长度，避免冗长输出进入上下文。
- 批量读取及检索，减少不必要的重复读取。
- 支持受管测试画像、明确的工作区边界及本地审计统计。
- 当前优先验证 DSH 与 OpenCode（含 OpenCode Go）；Codex 为兼容模式。OpenCode Go 是独立的模型订阅服务，AIRCAT 不提供模型或订阅额度。

## 真实 A/B 账本（一个复杂长任务）

同一代码基线、任务要求、DSH 0.4.0-rc.1、DeepSeek Flash 高推理档位；A 为原生，B 为 AIRCAT。仅统计正式会话，非所有场景的平均值。

| 指标 | A 原生 | B AIRCAT | B 相对 A |
|---|---:|---:|---:|
| 模型步数 | 70 | 33 | -52.86% |
| 总 Token | 7,952,284 | 2,667,537 | -66.46% |
| 未缓存输入 | 129,956 | 65,650 | -49.48% |
| 缓存输入 | 7,746,688 | 2,550,656 | -67.07% |
| 输出 Token（含模型记录的推理） | 75,640 | 51,231 | -32.27% |
| 耗时 | 442.8 s | 212.1 s | -52.09% |
| 工具调用 | 89 | 78 | -12.36% |
| 工具返回正文 UTF-8 字节 | 419,251 | 212,208 | -49.38% |
| 估算 API 费用（人民币） | ¥0.58745 | ¥0.32159 | -45.26% |
| 指定离线测试 | 234 passed / 4 skipped / 0 failed | 227 passed / 4 skipped / 0 failed | 均 exit=0 |

费用按本场使用的 DeepSeek 非高峰费率估算（每百万 Token：未缓存输入 ¥1、缓存输入 ¥0.02、输出 ¥4），不是实际账单或订阅额度。

**重要背景：** A 遇到 Windows 临时目录 ACL 权限错误，花费额外步骤修复测试环境；B 的受管测试没有遇到同类折返。仅从 A 账本中扣除已识别的 ACL 处理阶段，估算费用仍低约 30.6%，耗时低约 19.6%；这只是敏感性计算，不是一次新的公平复测。此外，两组都存在同一生产数据兼容性缺陷，A 的边界测试覆盖更充分，双方均未通过最终质量放行。因此这里仅展示成本及流程指标，不能宣称 B 的交付质量更高。

## 反面结果与适用边界

- pytest 失败风暴任务中，首次受管测试回包缩小约 61.9%，但 B 正式答题估算费用反涨 **12.7%（约 23%）**；若纳入赛后追问，则约 **25.1%**。两组仍存在漏测的业务缺陷。所以一分钟左右的短任务，工具回包减少并不必然带来整场费用下降。
- Codex Astra 6.3 原生工具和编排能力较强，实测部分长任务三次有两次可以有效减少未缓存输入以及输出的TOKEN消耗。但优势比例不如DSH平台；短任务收益则更不稳定。
- 简单单文件修改、几步即可完成的任务、纯问答及纯推理不适合为了节省 Token 强制接入。
- 3D 视觉、图片比较、渲染与像素分析的主要消耗不在文本读搜；目前不提供视觉压缩或渲染加速。
- 效果受模型、宿主、路由选择、代码规模、缓存及任务类型影响。没有保证固定节省比例。

## 内测（10 人，暂不公开下载）

- Windows x64，愿意安装本地 EXE，并使用 DSH、OpenCode（含 Go）或 Codex。
- 优先招募已有真实项目、常处理跨文件长任务、反复跑测试或遇到额度限制的用户。
- 正常开发即可，欢迎跑 A/B测试，并分享脱敏后的账单，欢迎反馈脱敏的工具统计、宿主账单、失败情况及使用体验。
- 二进制只通过私下渠道发给确认的内测者；无公开下载链接。仅限个人闭源评估，条款见 LICENSE。

## 配置与完整性核验

- `examples/mcp-config.example.json` 展示 DSH 的 MCP 插入节点（用 JSON 表示 YAML 等价结构）及 OpenCode 本地 MCP 的最小配置。两者分别合入各自宿主的配置，不是同一个可直接加载的文件。替换路径占位符后使用；正式安装/卸载以随附安装器及说明为准。示例仅挂载 MCP，不包含 Guard、工作区注册、权限或自动配置变更。
- `SHA256SUMS` 记录本次闭源评估 EXE 的 SHA-256，用于核对私发文件是否一致。仓库不包含二进制或 Rust 源码。

本仓仅为信息说明及配置示例，不是开源软件发行仓。
