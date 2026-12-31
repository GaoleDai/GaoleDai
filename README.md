<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Gaole Dai · AI Agent Engineer" width="100%">
</picture>

[公开交流 · GitHub Issues](https://github.com/GaoleDai/GaoleDai/issues/new) · [在线体验 SmartCS](http://101.132.94.33:18000/)

## Featured Projects · 代表项目

### [![SmartCS · 电商售后智能客服](./assets/smartcs-cover.svg)](https://github.com/GaoleDai/agent-service-workbench)

顾客可以在同一段对话里查询退货政策、核对订单并申请退款。LangGraph 协调四个 Agent，政策答复附上原文出处。**退款工单由服务端核验并按需送审**，网络中断后重试也能取回原回执。

[![Live Demo](./assets/demo.svg)](http://101.132.94.33:18000/) [![Architecture](./assets/architecture.svg)](https://github.com/GaoleDai/agent-service-workbench#核心设计) [![Evaluation](./assets/evaluation.svg)](https://github.com/GaoleDai/agent-service-workbench#评测结果)

### [![MetricLens · 多智能体数据分析工作台](./assets/metriclens-cover.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics)

在网页、飞书或 MCP 客户端提问，Deep Agents 从授权文件或 PostgreSQL 查询数据，生成可修订的 HTML 或 Excel 报告。同一订单有多件商品和多笔付款时，系统按各自的统计口径汇总，**避免重复计数，并保留查询快照供复核**。

[![离线演示 · 用合成数据修订报告](./assets/report-demo.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics/blob/main/docs/screenshots/report-revision.gif) [![Workflow](./assets/workflow.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics#agent-如何协作) [![Evaluation](./assets/evaluation.svg)](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics#不配置密钥先验证两种工作流)

### [![Agent Memory Lab · 跨会话记忆实验台](./assets/memory-cover.svg)](https://github.com/GaoleDai/four-layer-agent-memory-lab)

**助手记住了预算，选餐时也遵守了吗？** 实验台用同一组问题对比四层记忆、Deep Agents 文件记忆和关闭长期记忆的结果。在新会话里，可以逐项核对召回的偏好、实际执行的 SQL 条件、耗时和 Token 用量。

[![Architecture](./assets/memory-architecture.svg)](https://github.com/GaoleDai/four-layer-agent-memory-lab#四层记忆与跨会话编排) [![Experiment](./assets/experiment.svg)](https://github.com/GaoleDai/four-layer-agent-memory-lab/blob/main/docs/MEAL_LAB.md)

## Engineering & Benchmarks · 工程实践

| 验证方向 | 对照方法 | 结果 |
| :--- | :--- | :--- |
| [RAG 检索](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/rag-chunking-evaluation.md) | 合并同条款相邻段落，检查重排前 5 条能否找齐证据 | 首轮 **12/16 → 16/16**，新题 **11/12 → 12/12** |
| [Agent 决策](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/portfolio/agent-benchmark.md) | 固定规划提示词，对比启用服务端校验前后，48 题各跑 3 轮 | 平均决策成功率 **74.31% → 92.36%** |
| [跨会话记忆](https://github.com/GaoleDai/four-layer-agent-memory-lab/blob/main/docs/VALIDATION.md) | 清空对话上下文，对比开启和关闭长期记忆时的 SQL | 两种引擎都沿用了预算、口味和热量限制，关闭后均使用默认值 |
| [并发与恢复](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/implementation-history/17-transactional-execution.md) | 对同一笔已提交的退款工单发起 24 次并发重试 | **24 次均返回原回执**，未重复建单 |

<details>
<summary>查看检索成本、评测范围与故障恢复条件</summary>

**检索成本**　8 份公开资料在解析时已被拆成短段落。把切片上限从 1,000 字符降到 650，切片数仍是 1,115。合并同条款后，索引缩至 522 个切片，但第二轮重排前五条结果的平均正文长度从 378 增至 754 字符。证据覆盖率和回答正确率需要分开评估。

**决策范围**　SmartCS 的决策评测检查路由、工具参数、澄清和拦截。另有 [14 条端到端评测任务](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/portfolio/agent-e2e-benchmark.md)检查审批前的草稿和状态，或核对回答、引用与拒答。两组结果都不能直接推算退款办结率。

**记忆对照**　实验分别保存两组记忆，再用相同问题检查实际查询条件。单次耗时与 Token 用量会受模型调用过程影响，不据此给两种方案排名。

**故障恢复**　SmartCS 在数据库提交后、检查点保存前中断时，恢复流程会先查询原回执。MetricLens 的[同机双 Worker 演练](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics/blob/main/docs/多Worker租约_实现与故障验收.md)使用 PostgreSQL 租约和共享存储。任务接管后，旧进程的迟到写入会被拒绝。跨物理机部署尚未验证。

</details>
