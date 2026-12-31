<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Gaole Dai · AI Agent Engineer" width="100%">
</picture>

## Featured Projects · 代表项目

### [![SmartCS · 电商售后智能客服](./assets/smartcs-cover.svg)](https://github.com/GaoleDai/agent-service-workbench)

SmartCS 通过 LangGraph 调度四个 Agent，处理政策咨询、订单查询和退款申请。政策答复附原文出处，工单由**服务端核验权限、按需送审并保存回执**。

[![Live Demo](./assets/demo.svg)](http://101.132.94.33:18000/) [![Architecture](./assets/architecture.svg)](https://github.com/GaoleDai/agent-service-workbench#核心设计) [![Evaluation](./assets/evaluation.svg)](https://github.com/GaoleDai/agent-service-workbench#评测结果)

### [![MetricLens · 多智能体数据分析工作台](./assets/metriclens-cover.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics)

MetricLens 支持从网页、飞书或 MCP 发起分析。Deep Agents 协调文件分析与只读 SQL 查询，生成可逐版修订的 HTML 或 Excel 报告。**指标可追溯到源文件或查询快照**。

[![Source Code](./assets/source.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics/tree/main/src) [![Workflow](./assets/workflow.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics#agent-如何协作) [![Evaluation](./assets/evaluation.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics#不配置密钥先验证两种工作流)

### [![Agent Memory Lab · 跨会话记忆实验台](./assets/memory-cover.svg)](https://github.com/GaoleDai/four-layer-agent-memory-lab)

Agent Memory Lab 用同一个选餐任务对比四层记忆、Deep Agents 文件记忆和无记忆基线。并排查看召回的偏好与 SQL 条件，核查**哪些偏好真正影响了推荐**，同时比较耗时和 Token 用量。

[![Architecture](./assets/memory-architecture.svg)](https://github.com/GaoleDai/four-layer-agent-memory-lab#四层记忆与跨会话编排) [![Experiment](./assets/experiment.svg)](https://github.com/GaoleDai/four-layer-agent-memory-lab/blob/main/docs/MEAL_LAB.md)

## Engineering & Benchmarks · 工程实践

| 验证方向 | 实验设计与结果 |
| :--- | :--- |
| [RAG 检索](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/rag-chunking-evaluation.md) | 合并同一条款的相邻段落后，重排前五条结果能找齐证据的题数从 **12/16 增至 16/16**。换用第二轮新题后，从 **11/12 增至 12/12**。 |
| [Agent 决策](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/portfolio/agent-benchmark.md) | 48 道任务，每种配置重复 3 轮。使用同一规划提示词，跳过服务端校验时平均决策成功率为 **74.31%**，启用校验后为 **92.36%**。 |
| [跨会话记忆](https://github.com/GaoleDai/four-layer-agent-memory-lab/blob/main/docs/VALIDATION.md) | 在不携带上轮聊天记录的新会话中，两种记忆引擎都把预算、口味和热量限制带入了查询。关闭长期记忆后，两组均使用默认条件。 |
| [并发与恢复](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/implementation-history/17-transactional-execution.md) | 在退款工单演练中，**24 次并发重试**均复用原回执，没有重复建单。若进程在数据库提交后、检查点保存前退出，恢复时先查原回执。 |

<details>
<summary>查看检索成本、评测范围与故障恢复条件</summary>

**检索成本**　8 份公开资料在解析时已被拆成短段落。把切片上限从 1,000 字符降到 650，切片数仍是 1,115。合并同条款后，索引缩至 522 个切片，但第二轮重排前五条结果的平均正文长度从 378 增至 754 字符。证据覆盖率和回答正确率需要分开评估。

**决策范围**　SmartCS 的决策评测检查路由、工具参数、澄清和拦截。另有 [14 条端到端评测任务](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/portfolio/agent-e2e-benchmark.md)检查审批前的草稿和状态，或核对回答、引用与拒答。两组结果都不能直接推算退款办结率。

**记忆对照**　实验分别保存两组记忆，再用相同问题检查实际查询条件。单次耗时与 Token 用量会受模型调用过程影响，不据此给两种方案排名。

**故障恢复**　MetricLens 的[同机双 Worker 演练](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics/blob/main/docs/多Worker租约_实现与故障验收.md)使用 PostgreSQL 租约和共享存储。任务接管后，旧进程的迟到写入会被拒绝。跨物理机部署尚未验证。

</details>
