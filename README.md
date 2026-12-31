<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Gaole Dai · AI Agent Engineering" width="100%">
</picture>

我用 Python 构建 AI 应用，主要做多智能体协作、知识检索和跨会话记忆。

## 代表项目

### [<img src="./assets/smartcs.svg" width="25" height="25" align="absmiddle" alt=""> SmartCS](https://github.com/GaoleDai/agent-service-workbench) · 电商售后

用户说“帮我退款”时，模型先生成办理草稿。服务端核验订单归属、等待确认和必要的审批，执行后再凭回执更新状态。重复提交时，系统返回原有回执。

`LangGraph` `FastAPI` `PostgreSQL` `pgvector`　[在线演示](http://101.132.94.33:18000/) · [查看编排](https://github.com/GaoleDai/agent-service-workbench#核心设计)

### [<img src="./assets/metriclens.svg" width="25" height="25" align="absmiddle" alt=""> MetricLens](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics) · 数据分析

一笔订单有多件商品、分多次支付，怎样避免销售额被重复计算？工作台按各自粒度汇总商品和支付记录，保留查询快照。用户可以从网页、飞书或 MCP 发起分析，按版本核对报告。

`Deep Agents` `SQL` `MCP` `React`　[查看工作流](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics#agent-如何协作)

### [<img src="./assets/memory.svg" width="25" height="25" align="absmiddle" alt=""> Agent Memory Lab](https://github.com/GaoleDai/four-layer-agent-memory-lab) · 跨会话记忆

先告诉助手“不吃辣，午餐预算 30 元”，再开一个会话，只问“明天中午吃什么？”实验台并排展示四层记忆和 Deep Agents 读回的偏好、实际 SQL 条件及 Token 用量。

`Agent Memory` `SQLite`　[复现选餐实验](https://github.com/GaoleDai/four-layer-agent-memory-lab/blob/main/docs/MEAL_LAB.md)

## 检索实验 · 为什么调小切片上限没有效果？

SmartCS 检索售后政策时，有时找到了条款，却漏掉了下一行的例外。把切片上限从 1,000 字符调到 650，切片数仍是 1,115。原文在解析时就已被拆成了短段落。

接着把同一条款下的相邻段落合并，再检查重排后的前五条结果能否找齐证据。

| 重排后的前五条结果 | 按原段落切分 | 合并同条款 |
| :--- | ---: | ---: |
| 首轮对照 · 证据齐全的题数 | 12 / 16 | 16 / 16 |
| 第二轮新题 · 证据齐全的题数 | 11 / 12 | 12 / 12 |
| 第二轮平均正文长度 | 378 字符 | 754 字符 |

代价是第二轮送入上下文的正文接近翻倍。这里统计的是证据覆盖，回答是否正确还需要单独核验。[实验设计与失分案例](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/rag-chunking-evaluation.md)
