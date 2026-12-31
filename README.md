<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="Gaole Dai · AI Agent Engineering" width="100%">
</picture>

我用 Python 开发智能客服和数据分析应用。这里也记录了我对检索质量和跨会话记忆的实验。

## 代表项目

### [<img src="./assets/smartcs.svg" width="24" height="24" align="absmiddle" alt=""> SmartCS](https://github.com/GaoleDai/agent-service-workbench) · 电商售后多智能体客服系统

四个 Agent 通过 LangGraph 协作，处理政策咨询、订单查询和退款申请。政策答复附有原文出处，工单写入前由服务端校验权限并按需送审。在一次退款工单测试中，**24 次并发重试均复用原回执**，没有重复建单。

[在线体验](http://101.132.94.33:18000/) · [多智能体编排](https://github.com/GaoleDai/agent-service-workbench#核心设计) · [并发与恢复测试](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/implementation-history/17-transactional-execution.md)

### [<img src="./assets/metriclens.svg" width="24" height="24" align="absmiddle" alt=""> MetricLens](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics) · 多源数据分析与报告工作台

用户通过网页、飞书或 MCP 提问，系统从授权文件和 PostgreSQL 表中选择数据源。Deep Agents 协调数据分析和报告生成，**报告指标可追溯到源文件或 SQL 快照**。修改 HTML 或 Excel 报告时，原版和修订版分别保存。

[工作流设计](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics#agent-如何协作) · [指标校验实现](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics/blob/main/src/workflows/verification.py) · [版本回归测试](https://github.com/GaoleDai/MetricLens-MultiAgent-Analytics/blob/main/tests/test_report_versions.py)

### [<img src="./assets/memory.svg" width="24" height="24" align="absmiddle" alt=""> Agent Memory Lab](https://github.com/GaoleDai/four-layer-agent-memory-lab) · 跨会话记忆对照实验

在相同的选餐任务下，对比四层记忆、Deep Agents 文件记忆和关闭长期记忆时的表现。实验台并排展示读回的偏好与 SQL 筛选条件，方便核查**哪些偏好真正影响了推荐**，并比较耗时和 Token 用量。

[记忆架构](https://github.com/GaoleDai/four-layer-agent-memory-lab#四层记忆与跨会话编排) · [复现实验](https://github.com/GaoleDai/four-layer-agent-memory-lab/blob/main/docs/MEAL_LAB.md) · [验证记录](https://github.com/GaoleDai/four-layer-agent-memory-lab/blob/main/docs/VALIDATION.md)

## 实验笔记 · 售后政策检索

SmartCS 能找到退货条款，有时却漏掉下一行的例外。把切片上限从 1,000 字符降到 650 后，切片数仍是 1,115。检查原文发现，解析器早已把条款拆成短段落，中位长度只有 31 个字符。

**把同一条款的相邻段落合并后，第二轮 12 道新题都能在重排后的前五条结果中找齐证据。** 代价是平均正文长度从 378 字符增加到 754 字符。

<details>
<summary>查看两轮对照数据与实验口径</summary>

| 指标 | 按原段落切分 | 合并同条款 |
| :--- | ---: | ---: |
| 索引切片数 | 1,115 | 522 |
| 首轮对照题 · Top 5 证据齐全 | 12 / 16 | 16 / 16 |
| 第二轮新题 · Top 5 证据齐全 | 11 / 12 | 12 / 12 |
| 第二轮 Top 5 平均正文长度 | 378 字符 | 754 字符 |

实验使用 8 份公开资料。第二轮沿用首轮选定的参数，换用未重复的来源与条款组合。表中统计的是检索结果能否覆盖所需证据，回答是否正确还要单独核验。

[实验设计与失分案例](https://github.com/GaoleDai/agent-service-workbench/blob/main/docs/rag-chunking-evaluation.md)

</details>
