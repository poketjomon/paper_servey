# 个性化长程主动服务智能体核心文献整理

## 分类概览

| 序号 | 研究方向 | 篇数 |
| :---: | :--- | :---: |
| 1 | 一、大模型基础与工具执行智能体 | 16 |
| 2 | 二、个性化服务与评测方法 | 13 |
| 3 | 三、长期记忆与长程任务执行 | 21 |
| 4 | 四、主动服务评测与自适应决策 | 13 |
| 5 | 五、多智能体协作与开销优化 | 10 |
| - | **合计** | **73** |

## 一、大模型基础与工具执行智能体

| 编号 | 论文标题 | 年份 / 来源 | 核心摘要 | 链接 |
| :---: | :--- | :---: | :--- | :---: |
| 1 | Attention Is All You Need | NeurIPS 2017 | 提出Transformer编码器—解码器结构，用自注意力联系同一序列位置，结合多头注意力、前馈层与位置信息。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html) |
| 2 | BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding | ACL 2019 | 用Transformer编码器结合掩码词预测和下一句预测预训练，再以标注任务数据微调整体参数。 | [Paper](https://aclanthology.org/N19-1423/) |
| 3 | Language Models are Few-Shot Learners | NeurIPS 2020 | 扩大自回归语言模型，并比较零示例、单示例和少量示例提示；推断阶段不更新权重；规模扩大提高所测多项任务的提示适应能力；少量示例在部分任务可与既有微调方法竞争，但并非所有任务均达到最好。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html) |
| 4 | Training language models to follow instructions with human feedback | NeurIPS 2022 | 先学习人工示范，再用回答排序训练奖励模型，最后用该奖励优化生成策略；在论文提示分布上，标注者更偏好InstructGPT；真实性和部分有害输出指标也改善，但仍会犯错。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2022/hash/b1efde53be364a73914f58805a001731-Abstract-Conference.html) |
| 5 | Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | NeurIPS 2022 | 在少样本提示示例中加入从问题到答案的中间推理步骤，引导模型先生成步骤再给答案；在所测较大模型及多步任务上，推理步骤提示改善结果；小模型或简单题并非总有收益。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html) |
| 6 | Toolformer: Language Models Can Teach Themselves to Use Tools | NeurIPS 2023 | 少量示例触发API调用采样，以调用能否降低后续文本预测损失进行筛选，再微调模型；自监督工具调用训练改善多类下游任务，同时维持基础语言建模能力。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract-Conference.html) |
| 7 | ReAct: Synergizing Reasoning and Acting in Language Models | ICLR 2023 | 交替生成推理轨迹与任务动作，通过知识源或环境取得新信息；交替推理与行动在所测问答、核验和交互任务中改善表现。 | [Paper](https://openreview.net/forum?id=WE_vluYUL-X) |
| 8 | Intelligent agents: theory and practice | The Knowledge Engine… 1995 | 概念综述分别讨论智能体理论、架构、语言与应用；智能体概念早于大语言模型；自主性、反应性、主动性和社会交互可分别分析。 | [Paper](https://www.cambridge.org/core/journals/knowledge-engineering-review/article/abs/intelligent-agents-theory-and-practice/CF2A6AAEEA1DBD486EF019F6217F1597) |
| 9 | A survey on large language model based autonomous agents | Frontiers of Compute… 2024 | 归纳角色设定、记忆、规划和行动模块，并区分架构设计与能力获取；提供分析系统组织和能力获取的框架；可以用来区分组件连接与模型能力。 | [Paper](https://link.springer.com/article/10.1007/s11704-024-40231-1) |
| 10 | RecMind: Large Language Model Powered Agent For Recommendation | NAACL 2024 | 结合个人记忆与领域知识工具构建推荐智能体，提出 Self-Inspiring 规划策略融合历史路径以提升个性化推荐与解释能力。 | [Paper](https://aclanthology.org/2024.findings-naacl.271/) |
| 11 | ChatDev: Communicative Agents for Software Development | ACL 2024 | 对话链划分子任务，角色按约定对话；阶段内保存对话、跨阶段保留结论，并结合执行反馈；所测设置优于选定基线；自然语言与代码在不同开发阶段有不同作用。 | [Paper](https://aclanthology.org/2024.acl-long.810/) |
| 12 | Augmenting large language models with chemistry tools | Nature MI 2024 | 提出 ChemCrow 化学智能体，集成 18 个专业化学工具，能够自主规划并执行有机合成、药物发现与材料设计等多步科研任务。 | [Paper](https://www.nature.com/articles/s42256-024-00832-8) |
| 13 | Autonomous chemical research with large language models | Nature 2023 | 提出 Coscientist 自主科研智能体，结合文献检索、代码执行与实验仪器操控，能够自主设计、规划并完成复杂化学实验。 | [Paper](https://www.nature.com/articles/s41586-023-06792-0) |
| 14 | DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning | Nature 2025 | R1-Zero从基础模型直接进行规则奖励强化学习；最终R1另外引入冷启动监督数据、推理强化学习、拒绝采样和后续训练。 | [Paper](https://www.nature.com/articles/s41586-025-09422-z) |
| 15 | Building effective agents | Anthropic 2024 | 归纳链式、路由、并行和编排者—执行者等组织模式；动态委派根据当前输入确定子任务，区别预定义并行分支。 | [Paper](https://www.anthropic.com/research/building-effective-agents) |
| 16 | DSPy: Compiling Declarative Language Model Calls into State-of-the-Art Pipelines | ICLR 2024 | 开发者给定程序结构和模块签名，bootstrap主实验从训练执行轨迹中选择模块示例；原论文也讨论编译到微调模型的路径。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/f1cf02ce09757f57c3b93c0db83181e0-Abstract-Conference.html) |

## 二、个性化服务与评测方法

| 编号 | 论文标题 | 年份 / 来源 | 核心摘要 | 链接 |
| :---: | :--- | :---: | :--- | :---: |
| 17 | Personalization of Large Language Models: A Survey | Transactions on Mach… 2025 | 按个性化粒度、技术、数据、评测和应用建立分类；明确区分个性化文本生成和语言模型驱动的下游个性化应用。 | [Paper](https://openreview.net/pdf/da2706371e2b0e1970b97f111313686e5c0ff03a.pdf) |
| 18 | PersonaLens: A Benchmark for Personalization Evaluation in Conversational AI Assistants | ACL Findings 2025 | 用户画像和任务上下文驱动模拟用户；另一模型分维度评价助手；高任务完成率与较低个性化得分可以同时出现；历史交互信息比仅提供人口属性更有帮助。 | [Paper](https://aclanthology.org/2025.findings-acl.927/) |
| 19 | LaMP: When Large Language Models Meet Personalization | ACL 2024 | 从用户历史检索条目，再以提示拼接或解码器融合进行个性化；检索用户历史能够改善该基准中的语言任务表现。 | [Paper](https://aclanthology.org/2024.acl-long.399/) |
| 20 | LongLaMP: A Benchmark for Personalized Long-form Text Generation | arXiv 2024 | 构造邮件正文、论文摘要、商品评论和话题写作四类长文本任务，比较用户历史检索增强；多数设置下用户历史检索有帮助，但并非所有模型、检索器和任务均改善；该论文Llama-2 7B零样本设置中。 | [Paper](https://arxiv.org/abs/2407.11016v3) |
| 21 | Persona2Web: Benchmarking Personalized Web Agents for Contextual Reasoning with User History | ICML 2026 | 构造隐含偏好的浏览历史和不同模糊程度查询，在真实开放网页执行，分开评价偏好、意图和成功。 | [Paper](https://proceedings.mlr.press/v306/kim26ap.html) |
| 22 | APeB: Benchmarking Personalization Ability of Large Language Model Agents | arXiv 2026 | 从平台行动日志配对初期意图、历史、用户浏览候选和购买目标；以历史辅助查询改写VQRA优化。 | [Paper](https://arxiv.org/abs/2607.03162v3) |
| 23 | PERMA: Benchmarking Personalized Memory Agents via Event-Driven Preference and Realistic Task Environments | arXiv 2026 | 按时间组织事件和多会话对话，注入文本噪声与语言风格差异，在时间线上插入多选和交互任务。 | [Paper](https://arxiv.org/abs/2603.23231v2) |
| 24 | Latent Preference Modeling for Multi-Session Personalized Tool Calling | arXiv 2026 | MPT区分偏好回忆、归纳和迁移；PRefine把偏好写成可修订假设，执行生成、验证、修订循环。 | [Paper](https://arxiv.org/abs/2604.17886v3) |
| 25 | Toward Personalized LLM-Powered Agents: Foundations, Evaluation, and Future Directions | arXiv 2026 | 围绕画像建模、记忆、规划、动作执行四种互相关联能力梳理研究及评测；个性化涉及决策流程中的多种能力，不能仅按回答措辞归类。 | [Paper](https://arxiv.org/abs/2602.22680v2) |
| 26 | Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena | NeurIPS 2023 | 对话测试集与众包对战，比较模型判断和人类评价，并检查位置、长度等偏差；报告强模型评价与人类判断较高一致性，同时发现位置、冗长偏好、自我偏好及推理限制。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html) |
| 27 | τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains | ICLR 2025 | 模型模拟用户与数据库API环境；比较最终数据库状态与目标状态，并以pass^k衡量重复执行全部成功的概率。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b126cc38b8638e07bef37e7b2bb72bf-Abstract-Conference.html) |
| 28 | Know Me, Respond to Me: Benchmarking LLMs for Dynamic User Profiling and Personalized Responses at Scale | COLM 2025 | PersonaMem构造用户画像、模拟对话、随时间更新偏好，设置候选答复选择及生成式候选打分。 | [Paper](https://openreview.net/forum?id=6ox8XZGOqP) |
| 29 | AgentBench: Evaluating LLMs as Agents | ICLR 2024 | 建立八类交互环境，对行动轨迹的任务结果进行评估，并分析失败模式；模型在交互任务上的差距明显，长程推理、决策和指令跟随构成失败来源。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/e9df36b21ff4ee211a8b71ee8b7e9f57-Abstract-Conference.html) |

## 三、长期记忆与长程任务执行

| 编号 | 论文标题 | 年份 / 来源 | 核心摘要 | 链接 |
| :---: | :--- | :---: | :--- | :---: |
| 30 | LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory | ICLR 2025 | 用带证据的问答覆盖提取、多会话推理、时间推理、知识更新与拒答；不同记忆能力应分开评价；索引、检索和阅读环节均可影响结果。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html) |
| 31 | Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks | ICML 2026 | 在相互依赖的多会话任务中，把记忆建立和后续任务执行放入同一评价流程；记忆问答表现不能充分代表多会话行动表现。 | [Paper](https://proceedings.mlr.press/v306/he26am.html) |
| 32 | Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions | ICLR 2026 | MemoryAgentBench按增量交互测量提取、测试时学习、长距离理解和选择性遗忘。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd1eff9dd295df50a41f2521942fa31d-Abstract-Conference.html) |
| 33 | Evaluating Very Long-Term Conversational Memory of LLM Agents | ACL 2024 | 用人物设定和时间事件图生成对话，再人工校验，形成LoCoMo；长上下文与检索能改善结果，但与人类仍有差距。 | [Paper](https://aclanthology.org/2024.acl-long.747/) |
| 34 | LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues | arXiv 2026 | 采用上下文收集协议：系统读取预收集的网页操作轨迹，查询时返回预算内证据，交由固定读者回答；提出AgentRunbook-R和AgentRunbook-C基线。 | [Paper](https://arxiv.org/abs/2605.12493v1) |
| 35 | Generative Agents: Interactive Simulacra of Human Behavior | Proceedings of the 3… 2023 | 记录自然语言经历，检索记忆，形成较高层反思，并据此规划行为；记忆、规划和反思共同支持较可信的个体及群体模拟行为。 | [Paper](https://doi.org/10.1145/3586183.3606763) |
| 36 | Voyager: An Open-Ended Embodied Agent with Large Language Models | TMLR 2024 | 提出自动课程规划、可执行代码技能库与环境反馈自校验机制，实现开放环境持续探索与技能复用。 | [Paper](https://arxiv.org/abs/2305.16291) |
| 37 | MemoryBank: Enhancing Large Language Models with Long-Term Memory | AAAI 2024 | 保存和检索历史、总结用户，借鉴遗忘曲线调整保留强度；受试者偏好更贴合用户的回复，系统能利用历史回答回忆问题；作者同时观察到错误或虚构回复。 | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/29946) |
| 38 | MemGPT: Towards LLMs as Operating Systems | arXiv 2023 | 用函数调用管理主上下文和外部记忆，并控制后续执行；可通过显式记忆调度处理超出窗口的历史。 | [Paper](https://arxiv.org/abs/2310.08560v2) |
| 39 | A-Mem: Agentic Memory for LLM Agents | NeurIPS 2025 | 为新记忆创建带关键词和描述的笔记，建立联系，并更新已有记忆表示；链接与记忆演化提供一种动态组织记忆的实现。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/19909c36f51abc4856b4560aff3d36d6-Abstract-Conference.html) |
| 40 | Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory | ECAI 2025 2025 | 从对话抽取候选记忆，与已有内容比较后新增、更新、删除或不操作；另探索图结构；报告记忆质量与效率的改进。 | [Paper](https://doi.org/10.3233/FAIA251160) |
| 41 | Dense Passage Retrieval for Open-Domain Question Answering | EMNLP 2020 | 提出基于双编码器的稠密段落检索（DPR），以向量语义匹配显著超越传统稀疏检索，奠定外部记忆检索基础。 | [Paper](https://aclanthology.org/2020.emnlp-main.550/) |
| 42 | Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | NeurIPS 2020 | 将参数化预训练记忆与非参数稠密检索知识库结合，提出 RAG 范式以提升生成事实准确性与可追溯性。 | [Paper](https://papers.nips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html) |
| 43 | Lost in the Middle: How Language Models Use Long Contexts | TACL 2024 | 系统揭示长上下文大模型的“中间位置退化（U 型曲线）”现象，说明单纯拉长上下文无法替代结构化记忆管理。 | [Paper](https://aclanthology.org/2024.tacl-1.9/) |
| 44 | Zep: A Temporal Knowledge Graph Architecture for Agent Memory | arXiv 2025 | 构造事件、语义实体和社区层次的时序图，维护事实的时间信息与失效关系；展示将时间变化纳入结构化记忆的设计路径。 | [Paper](https://arxiv.org/abs/2501.13956v1) |
| 45 | Reflexion: language agents with verbal reinforcement learning | NeurIPS 2023 | 把评价反馈转成文字反思，保存在情节记忆中，供下一轮决策使用；不更新模型权重；说明文字化反馈可成为后续尝试的改进资源。 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html) |
| 46 | A Survey on the Memory Mechanism of Large Language Model-based Agents | TOIS 2025 | 以记忆机制的分类、操作和评价组织领域工作；记忆管理不仅是扩大输入，还涉及信息存取和更新。 | [Paper](https://dl.acm.org/doi/10.1145/3748302) |
| 47 | From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms | ACL Findings 2026 | 提出存储、反思、经验三个阶段，区分轨迹保留、轨迹精炼与轨迹抽象；跨轨迹抽象和主动探索被作为经验阶段的重要机制。 | [Paper](https://aclanthology.org/2026.findings-acl.2069/) |
| 48 | Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents | ACL 2026 | 把长期记忆写入、更新、删除与短期检索、摘要、过滤作为工具动作，通过建立长期记忆、干扰下上下文控制、查询推理三个阶段训练策略参数。 | [Paper](https://aclanthology.org/2026.acl-long.981/) |
| 49 | Evaluating Memory Capability in Continuous Lifelog Scenario | ACL Findings 2026 | LifeDialBench把生活事件转成对话，在事件到来时在线构建记忆并插入问答；简单原文检索是有竞争力的基线；不能说每种模型和任务都最优。 | [Paper](https://aclanthology.org/2026.findings-acl.351/) |
| 50 | What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory | arXiv 2026 | 冻结盲写入器生成的记忆库，在匹配的填充上下文中比较有/无同一记忆的配对收益；同时报告建库、存储、展示成本。 | [Paper](https://arxiv.org/abs/2611.03930) |

## 四、主动服务评测与自适应决策

| 编号 | 论文标题 | 年份 / 来源 | 核心摘要 | 链接 |
| :---: | :--- | :---: | :--- | :---: |
| 51 | Principles of mixed-initiative user interfaces | CHI 1999 | 用用户目标概率、行动收益与出错/打扰成本计算帮助价值；展示邮件日程助手LookOut。 | [Paper](https://dl.acm.org/doi/10.1145/302979.303030) |
| 52 | Proactive Agent: Shifting LLM Agents from Reactive Responses to Active Assistance | ICLR 2025 | 真实活动收集接受/拒绝标注，训练接受度评分器，再合成ProactiveBench并微调代理。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/75c37811e830bf029584b1c6fac17726-Abstract-Conference.html) |
| 53 | ContextAgent: Context-Aware Proactive LLM Agents with Open-world Sensory Perceptions | NeurIPS 2025 | 提取视听情境与persona；微调推理器输出主动分数，过阈值后执行工具链；移除persona或感知模态会降低所测主动预测及工具调用表现。 | [Paper](https://proceedings.nips.cc/paper_files/paper/2025/hash/f4e5cd2079f5a6cf5176818add841531-Abstract-Conference.html) |
| 54 | BusyBody: creating and fielding personalized models of the cost of interruption | Proceedings of the 2… 2004 | 间歇询问本人忙碌程度，结合桌面历史、会议、位置和对话，学习个人概率模型并计算打扰成本。 | [Paper](https://dl.acm.org/doi/10.1145/1031607.1031690) |
| 55 | PRISM: Festina Lente Proactivity—Risk-Sensitive, Uncertainty-Aware Deliberation for Proactive Agents | ICLR 2026 | 根据校准接受概率和漏帮助/误报成本设门槛；只在边界附近进行较慢推理，并蒸馏策略；门控和选择性慢推理在该基准下改善收益与误报取舍。 | [Paper](https://arxiv.org/abs/2602.01532v2) |
| 56 | ProAgentBench: Evaluating LLM Agents for Proactive Assistance with Real-World Data | arXiv 2026 | 采集真实桌面事件及用户实际发出的LLM查询，自动识别/标注交互；分开评估时机预测和内容生成。 | [Paper](https://arxiv.org/abs/2602.04482v2) |
| 57 | Proactive Agent Research Environment: Simulating Active Users to Evaluate Proactive Assistants | arXiv 2026 | 应用有限状态机；主动助手观察、等待或提出计划，模拟用户接受后再执行；提议被接受与后续执行成功是不同瓶颈；更高提议率未必有更高接受率。 | [Paper](https://arxiv.org/abs/2604.00842v1) |
| 58 | π-Bench: Evaluating Proactive Personal Assistant Agents in Long-Horizon Workflows | arXiv 2026 | 模拟用户跟踪隐含意图，区分代理直接完成、主动问出与用户自行提供；另检查任务完成；完成显式任务与主动恢复隐含意图是不同能力；先前交互可帮助后续恢复。 | [Paper](https://arxiv.org/abs/2605.14678v3) |
| 59 | SentinelBench: A Benchmark for Long-Running Monitoring Agents | arXiv 2026 | 动态网页回放脚本事件；比较固定sleep与条件等待wait_for；等待机制显著改变响应与资源取舍；持续调用工具不等于有效持续监测。 | [Paper](https://arxiv.org/abs/2606.05342v2) |
| 60 | VibeLifeBench: Can Your Life Agent Be Proactive and Persistent in a Living World? | arXiv 2026 | 虚拟时钟推进用户消息、通知和静默状态变更；按阶段检查持久产物、及时性和约束；所测模型容易漏掉未通知变化，主动性、持久状态与后期一致性表现不足。 | [Paper](https://arxiv.org/abs/2608.10875v2) |
| 61 | ProAgent: Harnessing On-Demand Sensory Contexts for Proactive LLM Agent Systems in the Wild | arXiv 2025 | 低成本传感线索按需触发更强感知；结合分层记忆、偏好推断需求与工具；所测设置改善主动预测；用户评价覆盖时机、内容与侵入性。 | [Paper](https://arxiv.org/abs/2512.06721v2) |
| 62 | Proactive Service Agents: A Unified Decision Framework, Methods, and Evaluation | arXiv 2026 | 综述以受权限与风险约束的序列决策统一状态估计、介入门控、行动构造和反馈适应；分类正确不等于部署收益；等待与提问也有决策价值。 | [Paper](https://arxiv.org/abs/2609.03727v1) |
| 63 | LiveProBench: Can Streaming Video Models Really Interact Like Humans? | arXiv 2026 | 逐秒评价完整视频流；区分提前、窗口内、漏答与重复，联合响应率和沉默率；部分系统提前响应多于漏答；单个选定时间点提问会隐藏过早响应。 | [Paper](https://arxiv.org/abs/2609.12658v2) |

## 五、多智能体协作与开销优化

| 编号 | 论文标题 | 年份 / 来源 | 核心摘要 | 链接 |
| :---: | :--- | :---: | :--- | :---: |
| 64 | CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society | NeurIPS 2023 | 先设任务和角色，再由AI user与AI assistant按通信及结束规则多轮合作。 | [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/a3621ee907def47c1b952ade25c67698-Abstract-Conference.html) |
| 65 | AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors | ICLR 2024 | 专家招募、协同决策、行动执行与评价循环；区分横向讨论及求解者—评审者结构；群体方案在部分任务有收益，但Group并非每项优于Solo；亦观察到从众和破坏行为。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/578e65cdee35d00c708d4c64bce32971-Abstract-Conference.html) |
| 66 | AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversations | First Conference on … 2024 | 可配置对话智能体与对话编程，定义交互和自动回复方式；展示多智能体对话作为可复用系统组织接口的可行性。 | [Paper](https://openreview.net/forum?id=uAjxFFing2) |
| 67 | MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework | ICLR 2024 | 将标准操作流程写入角色与工作流；使用结构化文档、发布订阅消息和代码执行反馈；在所测软件任务中结构化流程及执行反馈有帮助；角色与通信组织是方法关键。 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) |
| 68 | AgentScope: A Flexible yet Robust Multi-Agent Platform | arXiv 2024 | 统一agent、消息及模型封装；管道与消息中心定义交互，actor机制支持分布式部署。 | [Paper](https://arxiv.org/abs/2402.14034v2) |
| 69 | AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration | ICML 2026 | 主代理以指令、上下文、工具、模型四元组调用Delegate；执行者回传摘要、产物及错误，再由主代理继续决策。 | [Paper](https://proceedings.mlr.press/v306/ruan26e.html) |
| 70 | Why Do Multi-Agent LLM Systems Fail? | NeurIPS 2025 | 分析主流多智能体框架执行轨迹并提出失效分类体系，指出阶段交接信息丢失与状态不一致是核心失败诱因。 | [Paper](https://arxiv.org/abs/2503.13657) |
| 71 | An LLM Compiler for Parallel Function Calling | ICML 2024 | 借鉴编译器思路基于依赖图并行调度工具调用，在保证准确性的前提下显著降低延迟与词元开销。 | [Paper](https://proceedings.mlr.press/v235/kim24y.html) |
| 72 | AgentOrchestra: Orchestrating Multi-Agent Intelligence with the Tool-Environment-Agent(TEA) Protocol | arXiv 2025 | 中央规划者拆分任务、分派专长子代理或工具、整合反馈并重规划；协议统一工具/环境/代理调用。 | [Paper](https://arxiv.org/abs/2506.12508v6) |
| 73 | How we built our multi-agent research system | Anthropic 2025 | 主智能体制定策略，子智能体在独立上下文中检索并回传结果；提供并行委派、局部上下文和结果汇总的实现案例。 | [Paper](https://www.anthropic.com/engineering/multi-agent-research-system) |
