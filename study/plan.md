# 六阶段学习计划（零基础版）

> 用法：先看每阶段的「目标」和「读完后要能回答」，再按表格顺序读文章，读完去 [progress.md](progress.md) 打勾。
> 所有链接都指向本仓库 `docs/` 下的原教程；预计时间为参考值，可自行调整。

## 阶段 0：建立全局认知（第 1 周）

**目标**：先拿到整张地图，再写出第一个能稳定调用模型的程序。

| # | 文章 | 预计 | 读完后要能回答 |
|---|---|---|---|
| 0.1 | [2026最全大模型学习路线：从零入门到上手项目，该按什么顺序学](../docs/llm/intro/llm_learning_roadmap.md) | 30 min | 从零到项目应该按什么顺序学？ |
| 0.2 | [大模型应用开发到底在做什么：和算法岗区别、日常关注什么、核心模块](../docs/llm/intro/app_dev_overview.md) | 25 min | 应用开发和算法岗、传统后端差在哪？日常关注什么？ |
| 0.3 | [大模型应用开发岗、算法岗、C++/Java/Go 开发岗到底什么区别](../docs/llm/intro/application_development.md) | 20 min | 现有的 Java 后端基础能迁移到哪些岗位？ |
| 0.4 | [大模型关键词全解：从 Prompt 到 Agent 到 MCP，一篇搞懂 13 个核心概念](../docs/llm/intro/llm_keywords.md) | 40 min | Prompt、上下文、Token、RAG、Agent、MCP、微调分别解决什么问题？ |
| 0.5 | [大模型到底是怎么训练出来的：预训练、模型参数、SFT 微调、RLHF 对齐、推理](../docs/llm/intro/how_llm_trained.md) | 30 min | 预训练、SFT、RLHF、推理各做什么？ |
| 0.6 | [大模型怎么接入真实应用？从聊天框到业务系统的完整链路](../docs/llm/app/model_integration.md) | 30 min | 一次模型请求从业务系统到返回结果经过哪些环节？ |
| 0.7 | [Token、成本与延迟：大模型 API 计费、TTFT、TPOT 与应用优化](../docs/llm/app/token_cost_latency.md) | 30 min | 输入/输出 Token 怎么计费？TTFT 和 TPOT 指什么？ |

**动手（本周必做）**：注册一个模型 API（国内可先用 DeepSeek / 智谱 GLM 等 OpenAI 兼容接口），用 Python 或 Java 发一次请求，打印返回内容和 token 用量，记到 `notes/00-全局认知.md` 的「动手记录」。

**自测（闭卷）**：画出「用户提问 → 业务后端 → 模型 API → 流式返回 → 前端渲染」的链路图，标出 Prompt、上下文、Token 出现在哪一步。

**完成标志**：能画出一次模型请求的完整链路，能解释技术版图和岗位边界。

---

## 阶段 1：模型调用基本功（第 2–3 周）

**目标**：从「会聊天」变成「会开发」，掌握 Prompt、结构化输出、流式响应、工具调用、上下文、成本和延迟。

| # | 文章 | 预计 | 读完后要能回答 |
|---|---|---|---|
| 1.1 | [Prompt Engineering 不是「写提示词」：结构化 Prompt 设计、System/User/Assistant 角色与模板变量](../docs/llm/app/prompt_engineering.md) | 40 min | System/User/Assistant 各管什么？结构化 Prompt 怎么写？ |
| 1.2 | [Few-shot、CoT 与自我反思：示例学习、思维链提示和自检机制怎么选](../docs/llm/app/prompt_fewshot_cot_reflection.md) | 35 min | 示例学习、思维链、自我反思分别适合什么场景？ |
| 1.3 | [大模型结构化输出：为什么自然语言不稳定，JSON Schema 怎么约束](../docs/llm/app/structured_output.md) | 35 min | 为什么自然语言输出不稳定？JSON Schema 如何约束？ |
| 1.4 | [大模型同步、异步、流式输出怎么选？三种调用方式详解](../docs/llm/app/streaming_output.md) | 30 min | 三种调用方式怎么选？流式（SSE）怎么工作？ |
| 1.5 | [Function Calling 详解：大模型怎么调用工具，为什么是 Agent 的基础](../docs/llm/app/function_calling.md) | 45 min | 模型如何调用工具？一次工具调用包含哪些回合？ |
| 1.6 | [上下文窗口有多大？Context Engineering、滑动窗口、摘要压缩与记忆管理入门](../docs/llm/app/context_engineering.md) | 35 min | 上下文窗口怎么管理？滑动窗口、摘要压缩、记忆何时用？ |
| 1.7（选读） | [多模态大模型入门](../docs/llm/app/multimodal_intro.md) · [多模态应用场景](../docs/llm/app/multimodal_use_cases.md) · [多模态成本与延迟](../docs/llm/app/multimodal_cost.md) | 40 min | 图片/语音如何变成 Token？多模态成本怎么控？ |

**阶段项目（AI 业务助手）**：实现一个支持流式输出、JSON Schema 结构化返回、Function Calling、超时重试和 Token 成本统计的最小业务服务。
- 最低交付标准：有异常处理、Token 统计、自动化测试。

**完成标志**：能独立写出带流式、结构化、成本统计的接口，并解释每个设计选择。

---

## 阶段 2：构建可评估的 RAG（第 4–5 周）

**目标**：打通「文档处理 → 切片 → Embedding → 召回 → Rerank → 生成 → 引用 → 评估」完整链路。

| # | 文章 | 预计 | 读完后要能回答 |
|---|---|---|---|
| 2.1 | [为什么有了大模型还需要 RAG？幻觉、私有知识、时效性四大问题](../docs/llm/app/why_rag.md) | 25 min | 幻觉、私有知识、时效性、不可追溯分别是什么问题？ |
| 2.2 | [RAG 完整链路拆解：离线阶段和在线阶段到底做了什么](../docs/llm/app/chain_of_rag.md) | 35 min | 离线阶段和在线阶段各做什么？ |
| 2.3 | [RAG 切片策略：固定长度、递归字符、语义切分、结构感知四种方式对比](../docs/llm/app/how_to_chunking.md) | 35 min | 四种切片方式怎么选？chunk 大小和重叠怎么定？ |
| 2.4 | [Embedding 是什么：语义压缩、模型选型、和 Rerank 的区别](../docs/llm/app/embedding.md) | 30 min | Embedding 和 Rerank 各管什么？ |
| 2.5 | [向量数据库解决了什么问题：为什么不能用 MySQL 做向量检索、ANN 索引原理](../docs/llm/app/vector_database.md) | 35 min | 为什么不能用 MySQL 做向量检索？ANN 索引原理？ |
| 2.6 | [RAG 系统答不准的常见问题：检索侧五类、生成侧四类问题逐一排查](../docs/llm/app/rag_problems.md) | 35 min | 答不准时先查什么、后查什么？ |
| 2.7 | [RAG 优化思路：Query 改写、混合检索、Rerank、父子块检索、Context 压缩](../docs/llm/app/rag_optimization.md) | 40 min | 这些优化手段怎么组合、各自代价是什么？ |
| 2.8 | [长文档与代码 RAG 怎么检索？结构化切分、Parent-Child、AST 与版本权限过滤](../docs/llm/app/long_document_code_retrieval.md) | 30 min | 长文档和代码库检索的特殊处理有哪些？ |
| 2.9 | [RAG 评估体系：检索召回率、精准率、MRR、NDCG 与 RAGAS 框架详解](../docs/llm/app/rag_evaluation.md) | 40 min | 每个指标衡量什么？怎么搭离线评测集？ |
| 2.10 | [Agentic RAG 是什么？从传统 RAG、Advanced RAG 到智能体检索的演进与原理](../docs/llm/intro/agentic_rag.md) | 30 min | 传统 RAG 到 Agentic RAG 的演进是什么？ |

**阶段项目（企业知识库）**：准备 20–50 篇自己的文档（课程资料 / 项目文档），做一个有混合检索、答案引用、离线评测集（约 50 条问答）和 Bad Case 分类的知识库。

**面试深化（选读，按刷题需要）**：
- [面试官怎么问 RAG？RAG 高频面试题、项目链路、选型优化与指标回答框架](../docs/llm/app/rag_interview_framework.md)
- [2026 年 RAG 大厂面试题汇总](../docs/interview/llm/rag_interview.md)
- [RAG 落地最难的地方在哪](../docs/interview/llm/rag_hardest_parts_interview.md)
- [GraphRAG 与 LightRAG 大厂面试题汇总](../docs/interview/llm/graphrag_interview.md)

**完成标志**：有混合检索、答案引用、离线评测集和错误分析的知识库；能说清每个环节的取舍。

---

## 阶段 3：从 Workflow 走向 Agent（第 6–7 周）

**目标**：理解什么时候需要 Agent，掌握工具契约、状态、记忆、规划、权限、失败恢复和评估。

> 开始前把阶段 1.5 的 Function Calling 再看一遍。

| # | 文章 | 预计 | 读完后要能回答 |
|---|---|---|---|
| 3.1 | [Agent 到底是什么？和普通大模型问答、ChatBot、Workflow 有什么区别](../docs/llm/app/agent_intro.md) | 30 min | Agent 的边界在哪？ |
| 3.2 | [Agent vs Workflow：什么时候根本不需要 Agent，别把简单流程做复杂](../docs/llm/app/agent_vs_workflow.md) | 30 min | 什么时候用固定流程就够了？ |
| 3.3 | [工具设计决定 Agent 上限：Tool Use、Function Calling、参数 Schema 和返回值怎么设计](../docs/llm/app/agent_tool_design.md) | 40 min | 一个好工具应该长什么样？ |
| 3.4 | [ReAct、Reflection、规划执行：Agent 三种常见思路怎么选](../docs/llm/app/react_reflection_planning.md) | 40 min | 三种思路的区别和适用场景？ |
| 3.5 | [Plan-and-Execute 怎么落地成 DAG 执行器？拓扑调度、Checkpoint 与局部 Replan](../docs/llm/app/plan_execute_dag.md) | 35 min | DAG 执行、Checkpoint 和局部重规划怎么实现？ |
| 3.6 | [MCP 协议详解：Agent 工具调用的新标准，和 Function Calling 有什么区别](../docs/llm/app/mcp_protocol.md) | 40 min | MCP 是什么？和 Function Calling 的关系？ |
| 3.7 | [Agent 的记忆：短期记忆、长期记忆、RAG 到底什么关系](../docs/llm/app/agent_memory.md) | 35 min | 三种记忆各存什么、存多久？ |
| 3.8 | [Agent 为什么容易翻车？死循环、误调用、上下文污染、权限越界怎么兜底](../docs/llm/app/agent_failure_modes.md) | 35 min | 常见失败模式和兜底手段？ |
| 3.9 | [Agent 怎么评估？任务完成率、步骤效率、错误恢复率和可靠性度量](../docs/llm/app/agent_evaluation.md) | 35 min | 评估 Agent 看哪些指标？ |
| 3.10 | [Planner、Worker、Reviewer 怎么分工？Multi-Agent 角色边界、任务包与验收机制](../docs/llm/app/multi_agent_roles.md) | 35 min | 多 Agent 怎么分工与验收？ |
| 3.11 | [多 Agent 上下文、消息和 Token 怎么治理？独立 Thread、Artifact 与全局预算](../docs/llm/app/multi_agent_context_governance.md) | 30 min | 多 Agent 的上下文和预算怎么管？ |
| 3.12（选读） | [2026 最全 AI Agent 学习路线](../docs/llm/app/agent_learning_roadmap.md) | 20 min | 从零学 Agent 开发的顺序是什么？ |

**阶段项目（工具型 Agent）**：一个具有权限边界、Checkpoint、失败恢复、全链路 Trace 和固定评测集的工具型 Agent。
- 最低交付标准：有 Trace、失败恢复、预算上限和完成率评估。

**面试深化（选读）**：
- [2026 年 Agent/大模型大厂面试题汇总](../docs/interview/llm/agent_interview.md)
- [Agent 上下文漂移与工具调用幻觉大厂面试题](../docs/interview/llm/agent_drift_hallucination_interview.md)
- [Agent 幻觉控制大厂面试题](../docs/interview/llm/agent_hallucination_control_interview.md)
- [Harness Engineering 大厂面试题汇总](../docs/interview/llm/harness_interview.md)
- [生产级 Agent 全景面试详解](../docs/interview/llm/production_agent_architecture_harness_org_talent.md)

**完成标志**：Agent 可中断、可恢复、可追踪、可评估；能说清工具设计、失败模式和权限边界。

---

## 阶段 4：补齐生产工程能力（第 8 周）

**目标**：把 Demo 变成可上线服务：部署、缓存、量化、限流、超时、重试、监控、压测和容量规划。

| # | 文章 | 预计 | 读完后要能回答 |
|---|---|---|---|
| 4.1 | [大模型部署方案怎么选？云 API、托管推理、自部署与 vLLM、SGLang 选型](../docs/llm/app/deployment_options.md) | 35 min | 四种部署方式怎么选？ |
| 4.2 | [KV Cache 为什么会吃光显存？PagedAttention、Prefix Cache 与大模型推理优化](../docs/llm/app/kv_cache_paged_attention.md) | 40 min | 为什么 KV Cache 吃显存？PagedAttention 怎么省？ |
| 4.3 | [大模型量化怎么选？FP8、INT8、W4A16、AWQ、GPTQ、GGUF 与 KV Cache 量化](../docs/llm/app/model_quantization.md) | 35 min | 各种量化方案怎么选？代价是什么？ |
| 4.4 | [大模型服务怎么压测？TTFT、TPOT、P99、吞吐、Goodput 与容量规划](../docs/llm/app/stress_testing.md) | 40 min | 这些指标怎么测、怎么用来算容量？ |
| 4.5 | [大模型应用怎么稳定上线？LLM 网关、限流、监控、灰度发布与回滚](../docs/llm/app/production_reliability.md) | 40 min | 上线后的可靠性手段有哪些？ |

**阶段项目（生产级 AI 服务）**：给阶段 2 或阶段 3 的服务做生产化改造，交一份包含 P99、TTFT、TPOT、Goodput 和容量估算的报告（可用 Locust / JMeter 等压测自己的服务）。

**选读：微调与选型（知道何时用即可）**
- [SFT、RLHF、DPO 微调方法全景认知](../docs/llm/app/finetuning_sft_rlhf_dpo.md)
- [LoRA、QLoRA 低秩微调详解](../docs/llm/app/lora_qlora.md)
- [什么时候微调、什么时候 RAG？](../docs/llm/app/finetuning_vs_rag.md)
- [大模型蒸馏到底是什么](../docs/llm/intro/model_distillation.md)
- [面试官怎么问微调？应用开发者该怎么答](../docs/llm/app/finetuning_interview.md)
- [大模型微调面试详解：SFT、RLHF、DPO、PPO](../docs/interview/llm/finetuning_sft_rlhf_interview.md)

**完成标志**：能针对目标流量给出模型与部署方式、显存估算、TTFT/TPOT/P99 指标、压测方法、容量余量和降级策略。

---

## 阶段 5：理解原理，准备面试（第 9–10 周）

**目标**：从应用开发者视角理解 Transformer，把知识、项目与工程取舍整理成有证据的面试表达。

### 5A. Transformer 原理

| # | 文章 | 预计 | 读完后要能回答 |
|---|---|---|---|
| 5.1 | [为什么大模型绕不开 Transformer？RNN、CNN 与自注意力的并行训练和长距离依赖对比](../docs/llm/transformer/transformer_base_1.md) | 25 min | 自注意力解决了 RNN/CNN 的什么问题？ |
| 5.2 | [Transformer 数据流详解：从 Token、Embedding、Attention 到 FFN 与大模型生成原理](../docs/llm/transformer/transformer_data_flow.md) | 35 min | 从 Token 到生成，数据经过哪些层？ |
| 5.3 | [Attention 到底在干嘛？Query、Key、Value 角色解析](../docs/llm/transformer/qkv.md) | 40 min | Q、K、V 各是什么角色？ |
| 5.4 | [Attention 计算全过程：从 QK 转置到 Softmax 加权求和一步步拆解](../docs/llm/transformer/qkv_cal.md) | 40 min | 每一步矩阵的形状和含义？ |
| 5.5 | [Multi-Head Attention 详解：为什么一个头不够，多头怎么拆分和拼接](../docs/llm/transformer/mha.md) | 35 min | 为什么要多头？怎么拆分和拼接？ |
| 5.6 | [位置编码详解：Transformer 为什么必须知道 Token 顺序](../docs/llm/transformer/pos_encode.md) | 30 min | 正弦位置编码怎么工作？ |
| 5.7 | [一层 Transformer Block 长什么样？自注意力、FFN、残差、LayerNorm 拼起来](../docs/llm/transformer/transformer_structure.md) | 35 min | 一层 Block 由哪些部分组成？ |
| 5.8 | [残差连接、LayerNorm、FFN：Transformer 里缺一不可的配角组件](../docs/llm/transformer/ffn_ln.md) | 35 min | 这三个组件各解决什么问题？ |
| 5.9 | [Transformer 三种架构详解：Encoder-only、Decoder-only、Encoder-Decoder 与 BERT、GPT、T5 对比](../docs/llm/transformer/transformer_base_encoder_decoder.md) | 30 min | 三种架构分别适合什么任务？ |

### 5B. 手写代码（每周至少手敲一个，CPU + PyTorch 即可）

依次完成： [手撕 Attention](../docs/llm/transformer/attention_code.md) → [手撕 Multi-Head Attention](../docs/llm/transformer/mha_code.md) → [手撕 FFN](../docs/llm/transformer/fnn_code.md) → [手撕 LayerNorm 与残差](../docs/llm/transformer/layernorm_residual_code.md) → [手撕 Transformer Block](../docs/llm/transformer/transformer_block_code.md) → [手撕 Tiny Transformer](../docs/llm/transformer/tiny_transformer_code.md)

每手写完一个，在 `notes/05-原理与面试.md` 里记「卡住的点 + 不看原文默写的版本」。

### 5C. 模型家族与演进（选读，按面试范围）

[BERT：双向编码的代表](../docs/llm/transformer/bert.md) · [GPT：为什么自回归成为主流](../docs/llm/transformer/gpt_autoregressive.md) · [T5：Encoder-Decoder 的代表作](../docs/llm/transformer/t5.md) · [MoE 稀疏专家网络](../docs/llm/transformer/moe.md) · [手撕 MoE-FFN](../docs/llm/transformer/moe_ffn_code.md) · [现代 LLM 四大改进：RoPE、RMSNorm、SwiGLU、GQA](../docs/llm/transformer/modern_llm_improvements.md)

### 5D. 面试题闭环

- [Transformer 大厂面试题汇总](../docs/interview/llm/transformer_interview.md)
- [2026 年 RAG 大厂面试题汇总](../docs/interview/llm/rag_interview.md)
- [2026 年 Agent/大模型大厂面试题汇总](../docs/interview/llm/agent_interview.md)
- [大模型微调面试详解](../docs/interview/llm/finetuning_sft_rlhf_interview.md)
- [2026 年 Vibe Coding 大厂面试题汇总](../docs/interview/llm/vibe_coding_interview.md)
- [2026 最全大模型面经汇总（总目录）](../docs/interview/llm/README.md)

**回答项目题的统一结构**（来自原仓库）：业务问题 → 技术选型 → 系统设计 → 评估指标 → 故障与优化 → 最终结果。

**完成标志**：能手写最小 Transformer；能用上面六个环节讲清四个项目里的取舍和指标。

---

## 选修：AI 编程专题（贯穿全程，随时看）

- 入门：[AI 编程产品三层架构](../docs/llm/intro/ai-coding-three-layers.md) · [为什么 Agent 时代都在做 CLI](../docs/llm/claude/agent_cli.md)
- 工具：[Claude Code 完整使用指南](../docs/llm/claude/claude_code_toolkit_guide.md) · [从 CLAUDE.md 到 Hooks、Skills、Subagents](../docs/llm/claude/claude_code_extensions_evolution.md) · [Claude Code 怎么读懂大代码库](../docs/llm/claude/claude_code_large_codebase.md) · [Prompt Cache、Plan Mode 与上下文压缩](../docs/llm/claude/claude_prompt_cache.md)
- 工程方法：[Loop Engineering 实战](../docs/llm/claude/loop_engineering_guide.md) · [动态工作流](../docs/llm/claude/dynamic_workflows.md) · [大规模代码迁移案例](../docs/llm/claude/ai_code_migration.md) · [AI 原生软件研发工作流](../docs/llm/claude/ai_native_sdlc_playbook.md)
- 面试：[Spec-Driven Development](../docs/interview/llm/spec_driven_development_interview.md) · [Vibe Coding 避坑指南](../docs/interview/llm/vibe_coding_backup_engineering.md) · [AI 增强开发三件套](../docs/interview/llm/ai_enhanced_development_openspec_superpowers_gstack.md)
- 分工总览：[Prompt、Context、Harness 与 Loop 的分工](../docs/llm/app/prompt_context_harness_loop.md)
