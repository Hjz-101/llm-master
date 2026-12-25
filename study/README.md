# LLM-Master 零基础学习区

> 本仓库 Fork 自 [youngyangyang04/llm-master](https://github.com/youngyangyang04/llm-master)，原教程正文全部保留在 `docs/`，未做任何改动。
> `study/` 是个人学习整理区：学习计划、进度打卡、阶段笔记，配合原教程使用。

## 这份整理包含什么

| 文件 | 用途 |
|---|---|
| [plan.md](plan.md) | 六阶段详细学习计划：每阶段读哪些文章、每篇读完要能回答什么、阶段项目、完成标志 |
| [progress.md](progress.md) | 进度打卡表：读完一篇勾一个框并写日期，附带打卡日志 |
| [notes/README.md](notes/README.md) | 笔记模板与写法说明；六个阶段各有一个已预填目录的笔记文件 |

## 六阶段路线总览

| 阶段 | 主题 | 核心目标 | 官方路线入口 | 建议周期 | 完成标志 |
|---|---|---|---|---|---|
| 0 | 全局认知 | 看懂岗位、术语、技术版图 | [开发者入门路线](../docs/roadmap/beginner.md) | 第 1 周 | 能画出一次模型请求的完整链路，说清 Prompt、RAG、Agent、微调各解决什么问题 |
| 1 | 模型调用基本功 | 把模型可靠地接进业务 | [应用开发路线](../docs/roadmap/application.md) | 第 2–3 周 | 做出支持流式输出、JSON Schema、错误处理和 Token 成本统计的最小应用 |
| 2 | RAG | 建立可评估的知识库 | [RAG 专题](../docs/topics/rag.md) | 第 4–5 周 | 有混合检索、答案引用、离线评测集和错误分析的知识库 |
| 3 | Agent | 工具、状态、规划与失败恢复 | [Agent 专项路线](../docs/roadmap/agent.md) | 第 6–7 周 | 一个可中断、可恢复、可追踪、可评估的工具型 Agent |
| 4 | 生产工程 | 部署、性能、成本与可靠性 | [部署与性能专题](../docs/topics/deployment.md) | 第 8 周 | 给 RAG/Agent 服务交一份压测、容量、可靠性和成本报告 |
| 5 | 原理与面试 | 理解 Transformer，形成面试表达 | [Transformer 专题](../docs/topics/transformer.md) · [面试路线](../docs/roadmap/interview.md) | 第 9–10 周 | 能手写最小 Transformer，能用"问题—原理—取舍—指标—项目证据"讲清项目 |

> 时间按「每周 6–8 小时」估算；课多或实习忙可把 10 周拉长到 14 周，但阶段顺序不要跳。

## 四个能写进简历的项目（按阶段推进）

| 项目 | 对应阶段 | 核心能力 | 最低交付标准 |
|---|---|---|---|
| AI 业务助手 | 阶段 1 | Prompt、流式输出、结构化结果、Function Calling | 有异常处理、Token 统计和自动化测试 |
| 企业知识库 | 阶段 2 | 文档解析、混合检索、Rerank、引用、RAG 评估 | 有固定评测集、Bad Case 分类和指标基线 |
| 工具型 Agent | 阶段 3 | 工具契约、状态机、规划、权限、Checkpoint | 有 Trace、失败恢复、预算上限和完成率评估 |
| 生产级 AI 服务 | 阶段 4 | 网关、限流、缓存、压测、监控、灰度 | 有 P99、TTFT、TPOT、Goodput 和容量报告 |

项目不以「跑通 Demo」为结束，要能回答：为什么这样选、效果如何度量、失败如何恢复、成本如何控制。

## 每周固定动作

1. **读**：完成本周 2–3 篇核心文章，在 `notes/` 对应文件里记关键点
2. **做**：把文中的代码或接口亲手跑一遍（没有 API Key 就先申请一个国内 OpenAI 兼容接口的 Key）
3. **测**：合上笔记，把 `plan.md` 里「读完后要能回答」的问题口头答一遍
4. **打卡**：更新 `progress.md`，把读完的 `- [ ]` 改成 `- [x]` 并写日期

## 怎么打卡

```bash
# 1. 改 progress.md 勾选，改 notes 里对应阶段的笔记
# 2. 提交并推送
git add study
git commit -m "study: 完成阶段0 第1-3篇"
git push
```

也可以在 GitHub 网页上直接点开文件编辑（铅笔图标）后 Commit。

## 同步上游更新

Fork 之后原作者更新了教程时：

```bash
git remote add upstream https://github.com/youngyangyang04/llm-master.git   # 只需执行一次
git fetch upstream
git merge upstream/main
```

`study/` 下的文件上游没有，正常不会冲突。

## 原仓库重要入口

- 完整学习路线：`docs/roadmap/README.md`
- 专题索引：`docs/topics/README.md`
- 全部资料索引（189 篇）：`docs/README.md`
- 面试题库：`docs/interview/llm/README.md`
