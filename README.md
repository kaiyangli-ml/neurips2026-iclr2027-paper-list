# NeurIPS 2026 Oral/Spotlight & ICLR 2027 高分论文精选

从 **NeurIPS 2026 Oral / Spotlight** 和 **ICLR 2027 平均分 ≥ 3.66（1–4 分制，如 4/4/3）** 的论文中，按个人研究兴趣（后训练、OPD/OPSD、GRPO、Agent、写作与开放式任务、最优传输、效率）筛选出的 124 篇论文，每篇附一句话中文总结。

- 例外：「写作 / 开放式任务的奖励信号」一节为专题补充，另收录 NeurIPS 2026 Poster 与 ICLR 2027 均分 ≥ 3.0 的投稿，来源列标明了会议与分数。
- 评分与 Oral/Spotlight 信息来自 [Paper Copilot](https://github.com/papercopilot/paperlists) 与 neurips.cc，统计时间 2026-12。
- 一句话总结由 AI 根据摘要生成，可能有偏差，请以原文为准。
- `papers.csv` / `papers.xlsx` 为同内容的表格版本。

## 目录

- [后训练相关（21 篇）](#后训练相关)
  - RL 后训练（RLVR / GRPO）（9 篇）
  - On-policy 蒸馏（OPD / OPSD）与蒸馏（8 篇）
  - 微调、知识编辑、模型合并与能力迁移（4 篇）
- [agent 相关（31 篇）](#agent相关)
  - LLM 智能体：工具、搜索与环境（7 篇）
  - 智能体训练与自我改进（8 篇）
  - 多智能体（LLM 协作与 MARL）（8 篇）
  - 智能体评测与可靠性（6 篇）
  - 面向智能体的推理系统（2 篇）
- [OT 相关（6 篇）](#ot相关)
  - 最优传输 / Wasserstein 距离（6 篇）
- [写作 / 开放式任务的奖励信号（19 篇）](#写作开放式任务的奖励信号)
  - NeurIPS 2026：开放式生成的奖励、自博弈与多样性（7 篇）
  - ICLR 2027 投稿（均分 ≥ 3.0）：rubric-RL 的 reward hacking 与奖励失效（6 篇）
  - ICLR 2027 投稿（均分 ≥ 3.0）：长篇小说写作（2 篇）
  - ICLR 2027 投稿（均分 ≥ 3.0）：rubric × on-policy 自蒸馏（OPSD）（4 篇）
- [efficiency 相关（17 篇）](#efficiency相关)
  - 量化、剪枝与压缩（9 篇）
  - 投机解码与并行生成（4 篇）
  - KV cache 与长上下文（4 篇）
- [其他（30 篇）](#其他)
  - 推理与测试时扩展（6 篇）
  - 预训练、数据配比与 scaling law（11 篇）
  - 扩散语言模型（7 篇）
  - 上下文学习（5 篇）
  - 博弈与逆强化学习（1 篇）

<a id="后训练相关"></a>
## 后训练相关（21 篇）

### RL 后训练（RLVR / GRPO）（9 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Beyond Uniform Token-Level Trust Region in LLM Reinforcement Learning](https://openreview.net/forum?id=XPE0YgOE6H) | 针对LLM强化学习中统一token级信赖域忽略位置与前缀累积散度的问题，提出CPPO，结合位置加权散度与累积前缀预算进行token级掩码，给出更紧的策略改进界，在数学推理上优于基线。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Diversifying RLVR Rollouts via First-Token Exploration](https://openreview.net/forum?id=4H7FrE66De) | 针对RLVR中rollout多样性不足的问题，发现回复首token分布高度集中且与正确性关联弱，提出REFT，通过多样化首token扩展每组rollout探索的推理路径。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Judging RLVR Boundary Comparisons Against Their Own Measured Noise](https://openreview.net/forum?id=fnMHUImLl3) | 针对 RLVR 是否扩展基础模型推理边界的争议，在同一 (base, RLVR) 模型对上仅改变采样温度和评分规则即可得出两种相反结论，并用实测噪声底评判每次比较，指出多数比较无法判定。 | ICLR 2027 avg 3.67 (4 4 3) |
| [LaDi-RL: Latent Diffusion Reasoning Prevents Diversity Collapse in Reinforcement Learning](https://openreview.net/forum?id=8QDrmv2Qn9) | 针对 token 级 RL 优化空间与推理结构不匹配、多样性坍缩的问题，提出 LaDi-RL，用 diffusion 模型在潜空间生成推理轨迹，并以分层 latent-text rollout 解决信用分配。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Learning What the Group Cannot Tell: Decomposed Critics for LLM Reinforcement Learning](https://openreview.net/forum?id=Mar13jaBrq) | 针对 LLM RL 中稀疏奖励下的信用分配问题，利用分组 rollout 的组级信息，提出 GAVE，将价值估计分解为 prompt 级成功先验与 critic 学习的历史相关修正。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Negative-Only Policy Optimization for One-Sided Verifiable Rewards](https://openreview.net/forum?id=RpadYP6yxY) | 针对现实中验证器只能可靠证伪、通过检查的正例可能是假正例的单侧可验证场景，提出NOPO，仅利用可信的负例进行抑制式策略优化，避免奖励捷径。 | NeurIPS 2026 Spotlight |
| [Nemotron-Cascade: Scaling Cascaded Reinforcement Learning for General-Purpose Reasoning Models](https://openreview.net/forum?id=96v36aMNTx) | 针对通用推理模型RL训练中跨领域响应长度和验证延迟差异大导致基础设施复杂、训练缓慢的问题，提出按领域顺序进行的级联RL（Cascade RL），训练出同时支持instruct与thinking模式的Nemotron-Cascade。 | NeurIPS 2026 Oral |
| [Self-Distilled RLVR](https://openreview.net/forum?id=TAt6jrbMb8) | 针对on-policy自蒸馏中仅依赖特权教师信号导致信息泄露和长期训练不稳的问题，提出RLSD，将自蒸馏与RLVR结合，找准自蒸馏的适用位置。 | NeurIPS 2026 Spotlight |
| [SpinningRL: Boosting RLVR Efficiency with Theoretical Reward Gain Modeling and Adaptive UCB Sampling](https://openreview.net/forum?id=3bWLsX86q3) | 针对RLVR训练中均匀采样浪费计算、GRPO零优势问题以及现有调度器只优化梯度幅度的问题，提出以KL约束下潜在奖励增益为指标的非平稳bandit采样框架SpinningRL，以更少rollout达到相同性能。 | ICLR 2027 avg 3.67 (4 4 3) |

### On-policy 蒸馏（OPD / OPSD）与蒸馏（8 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [DeltaPrompts: Escaping the Zero-Delta Trap in Multimodal Distillation](https://openreview.net/forum?id=KyGX4aOkhc) | 针对VLM蒸馏中大量prompt属于师生答案分布相同的“零增量”而学习信号很弱的问题，提出DeltaPrompts，用答案分歧度量能力差距来挑选有效prompt。 | NeurIPS 2026 Spotlight |
| [DivOPD: Spread Wide, Look Close for Asynchronous On-Policy Distillation of Multi-turn Agents](https://openreview.net/forum?id=UVPZsieErl) | 针对异步多轮智能体 on-policy distillation 中早到或长 rollout 主导更新、其余 rollout 过时浪费的问题，提出 DivOPD 学习端批次选择方法，将固定 turn 预算分散到更多 rollout 并优先师生分歧大的 turn，在 ALFWorld 等基准上提升成功率并加速训练。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Do We Really Need KL Divergence for On-Policy Distillation of Large Language Models?](https://openreview.net/forum?id=kK5dgC2n6K) | 针对on-policy蒸馏（OPD）是否必须使用KL散度的问题，发现只需保持朝向教师的更新方向（尤其在师生分歧大的少量token上），简单的±1奖励即可接近KL的效果。 | ICLR 2027 avg 4.00 (4 4 4) |
| [Learning When to Imitate: Counterfactual Value Modeling for On-Policy Distillation](https://openreview.net/forum?id=Bd47PXo8f6) | 针对 on-policy distillation 中局部有效的教师动作未必改善学生最终结果的问题，提出 CFOPD，通过同一冻结学生策略下的匹配 rollout 比较师生动作并学习共享反事实价值模型，以决定何时模仿。 | ICLR 2027 avg 3.67 (4 4 3) |
| [UP-MOPD: Update Projection in Multi-Teacher On-Policy Distillation](https://openreview.net/forum?id=LZxfSX1Oqu) | 针对多教师 on-policy distillation 中梯度冲突、而 AdamW 等优化器使修正后梯度仍可能增大某领域损失的问题，提出 UP-MOPD，在更新提交前对违约的候选参数位移进行投影。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Behavior Cloning is Not All You Need: The Optimality of On-Policy Distillation for Noisy Expert Feedback](https://openreview.net/forum?id=gLfGap1Y0U) | 针对理论上离线模仿学习最优、实践中在线方法（OPD）却优于SFT的矛盾，提出噪声专家模型，证明从噪声轨迹离线学习本质困难而on-policy蒸馏可达最优。 | NeurIPS 2026 Spotlight |
| [Learn in Space: On-Policy Distillation via Spatial Divergence for Vision-Centric Reasoning](https://openreview.net/forum?id=zvV9P60rcU) | 针对视觉中心推理中 on-policy distillation 对空间等价的区域描述视为不同 token 序列而产生偏置信号的问题，提出 MixOPD，用 Spatial Divergence 度量学生定位与教师证据的几何差异以校准 token 级 KL。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Learning without Overwriting: A Theory of Self-Distillation and Supervised Fine-Tuning in Continual Reasoning](https://openreview.net/forum?id=zQnQL2xLJ9) | 将 LLM 推理建模为图搜索，理论分析持续推理中 OPSD 稀疏更新可避免遗忘而 SFT 稠密更新导致灾难性遗忘，并讨论预训练多样性作用。 | ICLR 2027 avg 3.67 (4 4 3) |

### 微调、知识编辑、模型合并与能力迁移（4 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Breaking Information Islands in Sparse Tuning via Small-World Connectivity](https://openreview.net/forum?id=5VR2N1lVBd) | 针对稀疏微调中跨维交互不足形成“信息孤岛”的问题，提出SWIFT，结合块对角稀疏更新与固定置换构造小世界连通性，无需额外可训练参数。 | NeurIPS 2026 Spotlight |
| [ROSE: Risk-Aware Orthogonal Subspace Navigation for Lifelong Knowledge Editing in Multimodal Large Language Models](https://openreview.net/forum?id=7UwsQGxwFQ) | 针对MLLM终身知识编辑中的局部性侵蚀与灾难性遗忘问题，提出ROSE，将更新限制在已编辑子空间的正交补中，并用风险掩码保护关键参数子空间、推理时多粒度整合知识。 | NeurIPS 2026 Spotlight |
| [Strong Helps Weak: Directional Cross-Modal Alignment Transfer in Multi-modal LLMs](https://openreview.net/forum?id=Keys8KrDQl) | 针对数据稀缺模态（音频、视频）MLLM难以提升的问题，发现将数据充足的源模态MLLM合并进目标模态MLLM可显著增强其跨模态对齐，并据此提出方向性对齐迁移方法。 | NeurIPS 2026 Spotlight |
| [The Master Key Hypothesis: Unlocking Cross-Model Capability Transfer via Linear Subspace Alignment](https://openreview.net/forum?id=U3GUy7xRmI) | 针对后训练能力能否跨模型规模免训练迁移的问题，提出Master Key Hypothesis及UNLOCK框架，通过对比激活提取能力方向并经低秩线性对齐注入目标模型。 | NeurIPS 2026 Spotlight |

<a id="agent相关"></a>
## agent 相关（31 篇）

### LLM 智能体：工具、搜索与环境（7 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Beyond Semantic Similarity: Rethinking Retrieval for Agentic Search via Direct Corpus Interaction](https://openreview.net/forum?id=42dIxEhArH) | 针对固定相似度检索接口限制智能体搜索（如精确匹配、多线索组合、多步假设修正）的问题，研究直接语料交互（DCI），让智能体用grep、文件读取等终端工具直接搜索原始语料。 | NeurIPS 2026 Spotlight |
| [Focused Omni-Modal GUI Agents](https://openreview.net/forum?id=LaOUMzqRa7) | 针对全模态GUI agent统一暴露全部上下文导致序列性干扰和轨迹漂移的问题，提出FocusGUI轻量适配器，按步动态筛选相关模态证据压缩为latent注入冻结解码器，仅用动作监督训练且无需微调骨干。 | ICLR 2027 avg 3.67 (4 4 3) |
| [LongHarness: Advancing Agentic Reasoning over 100M-Token Corpora via Stateful Evidence Management](https://openreview.net/forum?id=6BgHc3SjtG) | 针对超长语料上智能体推理中证据与结论纠缠导致无界探索和证据状态漂移的问题，提出与模型无关的 LongHarness，通过证据-结论协同演化与证据生命周期管理显式管理状态。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Self-Programmed Execution for Language-Model Agents](https://openreview.net/forum?id=47M69IISIM) | 针对现有语言模型智能体依赖固定编排程序的问题，提出自编程执行（SPE）架构，让模型输出本身作为编排程序，并设计可自我编辑和重新求值的Lisp类语言Spell加以实现。 | NeurIPS 2026 Oral |
| [VisInteract: Towards Dynamic Interactive Text-to-Visualization under Imperfect Queries](https://openreview.net/forum?id=taklyDq3WJ) | 针对现实可视化请求常含歧义、缺失或错误而现有Text-to-Vis假设输入完美的问题，提出交互式意图恢复范式VisInteract及基准，并设计改进的MCTS方法Vis-MCTS。 | NeurIPS 2026 Spotlight |
| [NeSyKC: Neurosymbolic Knowledge Compilation For Lifelong Learning Embodied Agents](https://openreview.net/forum?id=0KyH3bbBjN) | 针对LM智能体终身学习中陈述性知识获取与程序性知识复用割裂的问题，提出NeSyKC，将经验抽象为符号规则并增量编译为可执行程序，实现两类知识的持续交互。 | NeurIPS 2026 Spotlight |
| [Schema: Discovering Unknown Environments via Agentic Program Induction](https://openreview.net/forum?id=3IWnGo30Hq) | 针对 LLM 智能体在未知规则环境中用散文记录发现、缺乏紧凑可预测理论的问题，提出 Schema 框架，以可执行程序归纳表达环境理解并据此规划与验证执行，在 ARC-AGI-3 等上大幅提升。 | ICLR 2027 avg 3.67 (4 4 3) |

### 智能体训练与自我改进（8 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Knowing When to Ask: Segment-Level Credit Assignment for LLM Tool Use](https://openreview.net/forum?id=rzZuYaw8zp) | 针对LLM不知何时该调用工具、轨迹级奖励无法区分有效与多余工具调用的问题，提出CARL，训练critic学习模型参数知识的边界，并在工具使用边界上进行片段级信用分配。 | NeurIPS 2026 Spotlight |
| [Search Environment Agent for Efficient Deep Search Reinforcement Learning](https://openreview.net/forum?id=4HmKWgvoR5) | 针对在本地模拟环境训练深度搜索 RL 智能体时奖励提升不迁移到真实网页的问题，提出 Search Environment Agent (SEA)，借助 Oracle Memory 校准本地证据并仅在必要时调用真实工具。 | ICLR 2027 avg 3.67 (4 4 3) |
| [ECHO: Terminal Agents Learn World Models for Free](https://openreview.net/forum?id=9rkAbf5ICO) | 针对GRPO式智能体RL忽略终端返回的环境观测信号的问题，提出ECHO辅助损失，在同一前向中让策略预测观测token，将终端反馈转化为稠密监督并学习终端动态的世界模型。 | NeurIPS 2026 Spotlight |
| [nanoswe: Speedrunning SWE-bench](https://openreview.net/forum?id=lmTmF6H8Mx) | 以 speedrun 为科学工具研究模型如何获得专门技能，从零在强模型示范上训练 SWE-bench 代码智能体，在有限算力下超过 GPT-4o，并发现预训练主要帮助学生模仿教师。 | ICLR 2027 avg 3.67 (4 4 3) |
| [OpenMLE: Training LLMs for Evolutionary Search in Machine Learning Engineering](https://openreview.net/forum?id=nSuEq47kb9) | 针对开源社区缺乏可训练的 AI 训练 AI 数据与测试平台的问题，提出 OpenMLE 全栈框架，包含大规模可执行 MLE 任务 Gym、SFT+RL 后训练模型及将其用作进化搜索变异算子的 OpenMLE-Evo。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Sampling Is Not Curiosity: Why LLM Agents Should Investigate](https://openreview.net/forum?id=Pl9Sb8eh7O) | 针对当前LLM智能体只是随机采样式探索而非真正好奇探索的问题，本文论证好奇心需要可在线更新的环境预测结构来驱动行动选择，主张LLM智能体应进行主动调查式探索。 | NeurIPS 2026 Spotlight |
| [SkillOpt: Executive Strategy for Self-Evolving Agent Skills](https://openreview.net/forum?id=bgUar0JP5t) | 针对智能体技能文档靠手写或松散自修订、缺乏有效优化的问题，提出SkillOpt，在文本空间对单个技能文档做结构化增删改编辑，仅在留出集提升时接受更新，为冻结智能体训练技能。 | NeurIPS 2026 Spotlight |
| [The Environment Knows Why: Bidirectional Self-Distillation from Augmented Tool Feedback for Agentic RL](https://openreview.net/forum?id=2NjyZZ4VLT) | 针对智能体 RL 中特权上下文需逐任务构建、难以复用的问题，提出 BEAD，离线挖掘工具契约将被拒反馈转为可复用局部指导，并通过双向反馈自蒸馏得到 token 级优势重加权信号。 | ICLR 2027 avg 3.67 (4 4 3) |

### 多智能体（LLM 协作与 MARL）（8 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [APS: Bias-Controlled Adaptive Prototype Simulation for Population-Scale LLM Agents](https://openreview.net/forum?id=pVNs5UOYq3) | 针对大规模LLM智能体人口模拟中每个智能体每轮都需调用LLM、成本随规模线性增长的问题，提出APS框架，仅查询自适应原型、尾部个体和影子审计智能体，并以残差校正控制近似偏差。 | NeurIPS 2026 Oral |
| [ExComm: Exploration-Stage Communication for Error-Resilient Agentic Test-Time Scaling](https://openreview.net/forum?id=EXtXoqNLl3) | 针对长程智能体test-time scaling中中间错误传播污染后续推理的问题，提出ExComm通信协议，在探索阶段周期性审计各智能体信念状态，检测并解决跨智能体事实冲突。 | NeurIPS 2026 Oral |
| [ExperiGen: Agentic Hypothesis Discovery from Observational Data](https://openreview.net/forum?id=mHGzwFfdQI) | 针对LLM假设生成依赖预测精度验证、易受伪相关影响的问题，提出ExperiGen双智能体闭环框架，由生成器提出假设、实验者执行统计检验并反馈，从观测数据中发现有统计支持的自然语言假设。 | NeurIPS 2026 Spotlight |
| [SMART: Scalable Multi-Agent Role-conditioned  Teaming via LLM-free Tree Search](https://openreview.net/forum?id=mYzIBNy0LN) | 针对大规模智能体池中为任务高效组建合适多智能体团队的问题，提出SMART，通过无需LLM的树搜索进行角色条件化的团队组建，在含300个智能体的受控环境中研究。 | NeurIPS 2026 Oral |
| [Addressing Exogenous Variability in Cooperative Multi-Agent Reinforcement Learning](https://openreview.net/forum?id=tS7YfNAPfZ) | 针对协作MARL在对手或环境机制等外生变化下失效的问题，提出ED-POMDP形式化区分内生与外生变量，并设计LEICA算法，学习上下文表示并用影响加权内在奖励塑造策略更新。 | NeurIPS 2026 Spotlight |
| [Coordination Connectivity: Shared Initialization Shapes the Joint-Policy Landscape in MARL](https://openreview.net/forum?id=D2HpZYZ8aI) | 针对协作式MARL中多个成功策略团队在参数空间是否连通的问题，提出coordination connectivity诊断与协调屏障度量，在SMAC上分析共享初始化等训练历史对联合策略景观的影响。 | NeurIPS 2026 Oral |
| [ROTATE: Regret-driven Open-ended Training for Ad Hoc Teamwork](https://openreview.net/forum?id=h76k7u9S4o) | 针对Ad Hoc Teamwork中队友群体固定生成、与智能体训练脱节的问题，提出ROTATE，将其重构为AHT智能体与对抗性队友生成器之间的开放式学习过程，以遗憾驱动交替训练。 | NeurIPS 2026 Spotlight |
| [Training Generalizable Collaborative Agents via Strategic Risk Aversion](https://openreview.net/forum?id=YmGCdpjNNh) | 针对协作智能体与新伙伴配合时策略脆弱的问题，归因于搭便车和缺乏策略鲁棒性，引入策略风险规避作为归纳偏置并据此设计多智能体RL算法，以提升与未见伙伴的泛化协作。 | NeurIPS 2026 Oral |

### 智能体评测与可靠性（6 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [AgentAbstain: Do LLM Agents Know When Not to Act?](https://openreview.net/forum?id=Iee7eL6QV0) | 针对LLM agent评测只看任务成功而忽视何时应放弃行动的问题，提出AgentAbstain配对任务基准，涵盖8类放弃场景、42个可执行沙盒环境，系统评估agent的弃权能力。 | NeurIPS 2026 Oral |
| [Can LLM Agents Respond to Disasters? Benchmarking Heterogeneous Geospatial Reasoning in Emergency Operations](https://openreview.net/forum?id=5UIA41EzVg) | 针对现有工作孤立评估遥感感知或通用工具使用、缺乏端到端灾害响应评测的问题，提出DORA基准，包含专家编写的真实灾害任务与可回放的工具调用轨迹，覆盖感知、空间分析、救援疏散规划等维度。 | NeurIPS 2026 Oral |
| [Computer Use at the Edge of the Statistical Precipice](https://openreview.net/forum?id=We2oXEmu4W) | 针对计算机使用智能体（CUA）评测中环境设计和评估方法不严谨的问题，揭示盲目回放脚本即可超越前沿模型，并提出PRISM环境设计原则及更合理的评估方法。 | NeurIPS 2026 Oral |
| [Fisher-R1: Training LLM Agents for Reliable Hypothesis Testing](https://openreview.net/forum?id=ShMNgympCf) | 针对LLM智能体在假设检验中常犯隐蔽统计推断错误的问题，构建P-Bench基准评估p值的统计有效性，并提出Fisher-R1训练智能体进行更可靠的假设检验。 | NeurIPS 2026 Oral |
| [OSReward: Instituting Standardized Evaluation for Cross-Platform Computer-Use Reward Models](https://openreview.net/forum?id=eQAELNKt4a) | 针对用 VLM 评判计算机使用智能体轨迹的可靠性缺乏系统检验的问题，提出跨四个平台、人工标注的 OSReward 基准及困难子集，发现现有 VLM 评判普遍存在宽松偏差。 | ICLR 2027 avg 4.00 (4 4 4) |
| [Resilience Matters for Embodied Agents System: New Metrics, Systematic Evaluation, and Optimization](https://openreview.net/forum?id=u2TS1Rxun2) | 针对具身智能体系统可靠性评估只看成功率等结果指标、忽视扰动下恢复能力的问题，借鉴韧性工程定义Resilience新指标，并进行系统评测与优化。 | NeurIPS 2026 Oral |

### 面向智能体的推理系统（2 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [DynamicKV: Predictive and Reversible KV-Cache Precision Allocation for Agentic LLM Inference](https://openreview.net/forum?id=ReOTai8HD3) | 针对agent与长链推理中KV cache占用大量显存且现有量化精度分配单向不可逆的问题，提出DynamicKV，按存储块分区并预测未来注意力与降级损伤，以其乘积在固定预算下进行可逆的动态精度分配。 | ICLR 2027 avg 4.00 (4 4 4) |
| [HeMeR: Heterogeneous Memory Reconciliation for Embodied Agents via Structured KV Reuse](https://openreview.net/forum?id=xMqv6BYsZv) | 针对具身智能体异构记忆分别访问导致记忆更新后需完整重算KV cache的问题，提出HeMeR推理框架，在动态更新的记忆上下文间进行KV对齐与复用，减少重复计算。 | NeurIPS 2026 Oral |

<a id="ot相关"></a>
## OT 相关（6 篇）

### 最优传输 / Wasserstein 距离（6 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Beyond Linear Decoders: Dynamic Expert-Coupled Optimal Decoding for Time Series Forecasting](https://openreview.net/forum?id=IVoznSuKtE) | 针对时序预测中静态线性解码器的瓶颈，提出异构专家库解码器 DecodeTS，用带边缘约束的 OT 动态路由分配专家并实现负载均衡。 | NeurIPS 2026 Spotlight |
| [Topographic Soft Matching Distance (TSMD): A Framework for Comparing the Spatial Organization of Neural Tuning](https://openreview.net/forum?id=CqEHkct4Dm) | 提出TSMD，用fused Gromov-Wasserstein OT在保持调谐相似性与空间几何的前提下匹配神经元，以检验不同个体间的功能拓扑是否一致。 | ICLR 2027 avg 4.00 (4 4 4) |
| [WTF?! Simulation-Free Reinforcement Learning with Wasserstein-Tilted Flow Maps](https://openreview.net/forum?id=hvPxti2lt3) | 针对flow生成模型奖励微调，提出以预训练漂移构造最优传输正则，将问题等价为确定性最优控制，给出免仿真的RL方法Wasserstein-Tilted Flow Maps。 | NeurIPS 2026 Spotlight |
| [Contrastive Beckmann Maps Improve One-step Generation](https://openreview.net/forum?id=KgTCtyntyy) | 针对 Beckmann Transport Models 一步生成质量落后、无法直接使用 CFG 的问题，提出 Contrastive Beckmann Maps，利用概率流对目标分布线性的性质，在训练中减去指向错配图像-标签对的流以实现引导。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Minimal Travel Sampling for Metric Path Discrete Flow Models](https://openreview.net/forum?id=fY0in3HE1E) | 针对度量路径离散流模型快速采样研究不足的问题，提出免训练的 travel-optimal 采样器，将最小总迁移代价的概率通量转化为最优传输并用 row-Sinkhorn 求解，在少 NFE 下提升生成质量。 | ICLR 2027 avg 4.00 (4 4 4) |
| [Binding Multiple Modalities via Multimodal Wasserstein Barycenter](https://openreview.net/forum?id=swVrjlNX4Q) | 针对多模态学习依赖单一锚定模态导致表征不均衡的问题，提出BaryBind，将模态传输至多模态Wasserstein重心并以重心单纯形体积实现全局对齐。 | NeurIPS 2026 Oral |

<a id="写作开放式任务的奖励信号"></a>
## 写作 / 开放式任务的奖励信号（19 篇）

### NeurIPS 2026：开放式生成的奖励、自博弈与多样性（7 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [G-Zero: Self-Play for Open-Ended Generation from Zero Data](https://openreview.net/forum?id=USnGWfYVux) | 针对自进化LLM在开放式任务中依赖LLM评判导致瓶颈与奖励作弊的问题，提出无验证器的G-Zero，以Hint-δ内在奖励用GRPO训练出题者、用DPO训练生成者协同进化。 | NeurIPS 2026 Spotlight |
| [Predicting Human-Gain Curves under Local Proxy Optimization from Repeated Ratings](https://openreview.net/forum?id=ehnuc3RcGX) | 针对优化代理奖励时人类感知质量随优化强度先升后降、平均相关性无法预示的问题，提出PACE，把代理优化建模为KL正则指数倾斜，用少量重复人类评分估计增益曲线 A√d+Bd，在优化前预测何时开始过度优化。 | NeurIPS 2026 Spotlight |
| [SCOPE: Self-Play via Co-Evolving Policies for Open-Ended Tasks](https://openreview.net/forum?id=zNtmWDi0vX) | 针对自博弈只适用于有规则可判答案的任务的问题，提出SCOPE，让出题者基于文档生成开放式任务、解题者多轮检索作答，并由冻结的初始模型根据源文档写任务专属rubric打分，实现无外部数据与前沿judge的开放式自博弈。 | NeurIPS 2026 Poster |
| [Rethinking Rubric Generation for Improving LLM Judge and Reward Modeling for Open-ended Tasks](https://openreview.net/forum?id=HY04Lr2rBq) | 针对开放式任务rubric覆盖不全、维度混淆、偏好方向错误和标准高度相关导致judge不准、RL奖励次优的问题，提出RRD框架改进rubric生成，提升LLM judge准确率与rubric奖励的强化微调效果。 | NeurIPS 2026 Poster |
| [Focal Reward: Balanced Reinforcement Learning under Rubric-Based Rewards](https://openreview.net/forum?id=hkAx0LeHmi) | 针对rubric奖励RL中各评分维度奖励极化不均、总分高但个别维度严重不足的问题，提出Focal Reward目标，自动平衡各rubric维度的训练。 | NeurIPS 2026 Poster |
| [Jointly Reinforcing Diversity and Quality in Language Model Generations](https://openreview.net/forum?id=IiCFuWUwnG) | 针对后训练提升质量却压缩输出多样性、不利于创意写作与头脑风暴的问题，提出DARLING，用学习的语义划分函数度量多样性，在RL中联合优化回答质量与语义多样性。 | NeurIPS 2026 Poster |
| [Long-Context Generation Is a Sampling Problem](https://openreview.net/forum?id=Gyng0YSjXM) | 针对长文生成远未到上下文上限就陷入重复循环的问题，在10个1B–120B模型、8K–64K长度上发现采样算法是主要因素，全分布感知采样器（P-less、Top-H、top-nσ）无需训练即显著改善长文质量。 | NeurIPS 2026 Poster |

### ICLR 2027 投稿（均分 ≥ 3.0）：rubric-RL 的 reward hacking 与奖励失效（6 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Scoring Higher, Answering Worse: Mitigating Reward Hacking in Rubric-Based RL via Protocol-Level Rubrics](https://openreview.net/forum?id=hNBtS0z51X) | 针对rubric-RL中按条目加权求和的奖励会让各条标准相互补偿、模型靠堆砌无关建议刷分而漏掉关键决策的问题（临床问诊上分数更高、回答更差），提出协议级rubric来缓解reward hacking。 | ICLR 2027 avg 3.00 (3 3 3) |
| [Eat Your Precision: Precision Objective Mitigates Reward Hacking in Rubric-based RL](https://openreview.net/forum?id=sMy13QhmQd) | 针对rubric奖励本质是覆盖率（召回）目标、导致RL后回答更冗长且含更多不必要或错误内容的问题，提出FORK奖励，同时优化召回与要求每段内容都必要且正确的精确率目标。 | ICLR 2027 avg 3.00 (3 3 3) |
| [HarnessRL: Co-Evolving Policies with a Just-in-Time Training Harness for Open-Ended RL](https://openreview.net/forum?id=8d1C6Gf5cl) | 针对rubric-RL中随策略进化奖励变得不可区分（分数集中）或虚假（高分不代表更好）的问题，提出HarnessRL，在训练中即时调整训练题目、探索方式与评估方式，使训练配置与策略共同进化。 | ICLR 2027 avg 3.33 (3 3 4) |
| [Not Just Saturation: Event-Structured Rewards for Open-Ended Post-Training](https://openreview.net/forum?id=E3zB17tCkW) | 针对开放式后训练后期同题回答的judge分数集中在窄区间、有限judge难以可靠排序相近回答而引入噪声优势的问题，提出事件结构化奖励，利用细粒度rubric诊断构造更可靠的相对奖励。 | ICLR 2027 avg 3.00 (3 3 3) |
| [MatrixReward: Reward from Rubric Matrix for Open-Ended Generation](https://openreview.net/forum?id=xzKxcPL8v4) | 针对开放式生成逐点rubric打分信息有限、多rubric合并为单一分数会掩盖差异的问题，提出MatrixReward，对同题多个回答在每条rubric下两两比较构成胜率矩阵，并据列分布与列间相关性计算奖励。 | ICLR 2027 avg 3.00 (3 3 3) |
| [BREW: Progress-Aware Token Weighting for Open-Ended Writing](https://openreview.net/forum?id=Jg894Na7fa) | 针对开放式写作SFT只学单一参考答案、持续拟合导致过度贴合该写法（single-reference overcommitment）的问题，提出BREW，按学习进度动态给token加权，在目标已可预测后降低其权重。 | ICLR 2027 avg 3.00 (2 3 4) |

### ICLR 2027 投稿（均分 ≥ 3.0）：长篇小说写作（2 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Scaling Long-Form Story Generation via Narrative State Tracking](https://openreview.net/forum?id=zA2u9H241Q) | 针对故事生成难以扩展到整部长篇小说、叙事一致性随长度下降的问题，提出免训练的NstAgent，让LLM跟踪人物、既往事件与后续需求等结构化叙事状态，以维持长篇一致性。 | ICLR 2027 avg 3.00 (2 3 3 4) |
| [Shared Worlds, Private Minds: Structured Memory for Long-Form Writing as World Creation](https://openreview.net/forum?id=J99AInECr2) | 针对长篇小说写作智能体需要显式记忆以保持新事件与既有设定一致的问题，提出NarraWorld，把记忆构建视为世界创建，从共享证据图派生世界事实、角色信念、未完线索与假设分支四种视图。 | ICLR 2027 avg 3.00 (3 3 3) |

### ICLR 2027 投稿（均分 ≥ 3.0）：rubric × on-policy 自蒸馏（OPSD）（4 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [CoPE: Co-Evolving Policy and Experience via Context Distillation for Open-Ended Generation](https://openreview.net/forum?id=M752QnEbXC) | 针对rubric-RL的标量奖励丢弃语言反馈信息、固定上下文随策略进步变得次优的问题，提出CoPE，以on-policy上下文蒸馏同时提升策略的任务表现与rubric生成能力，并用进化的rubric提取自适应经验。 | ICLR 2027 avg 3.00 (3 3 3) |
| [Beyond Static Criteria: Model–Rubric Co-Evolution for Reinforcement Learning with Self-Distillation](https://openreview.net/forum?id=hVIN8o7qlY) | 针对on-policy自蒸馏（OPSD）依赖预定义、与具体rollout无关且固定不变的教师特权信息的问题，提出模型与rubric共同进化的框架，让教师上下文针对每条采样的具体错误自适应更新。 | ICLR 2027 avg 3.00 (3 3 3) |
| [Rubric-Aware On-Policy Self-Distillation for LLM Personalization](https://openreview.net/forum?id=LUrQEH43d5) | 针对个性化生成中用户rubric仅被粗粒度利用（预测方面或压成单一奖励）的问题，提出rubric感知的on-policy自蒸馏，把用户rubric作为教师特权信息提供token级指导。 | ICLR 2027 avg 3.00 (3 3 3) |
| [CoCA: Criterion-Aware Credit Assignment for Rubric-Based Reinforcement Learning](https://openreview.net/forum?id=BzSjz4MgZ3) | 针对rubric-RL把各条标准的反馈压成标量奖励并均匀分配token优势、以rubric为特权信息自蒸馏又可能奖励退化的问题，提出CoCA，按各条标准的满足情况做标准感知的token级信用分配。 | ICLR 2027 avg 3.33 (3 3 4) |

<a id="efficiency相关"></a>
## efficiency 相关（17 篇）

### 量化、剪枝与压缩（9 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [CoreQ: Mismatch-Corrected Successive Rounding for LLM Quantization](https://openreview.net/forum?id=2OSsvaeOHi) | 针对LLM逐层PTQ中前层量化误差导致后层输入失配、修正系数难以确定的问题，提出CoreQ，按层学习失配修正的程度，避免对有限校准数据过拟合。 | NeurIPS 2026 Spotlight |
| [Disaggregated Quantization: Specializing LLM Prefill and Decode](https://openreview.net/forum?id=pBIUl16cPA) | 针对LLM推理prefill与decode阶段对量化需求不同的问题，提出解耦量化DQ，为两阶段分别定制计算格式、权重与存储位置，并通过SSD流式加载prefill权重，在低比特量化下显著提升精度与prefill速度。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Grid Games: The Power Of Multiple Grids for Quantizing Large Language Models](https://openreview.net/forum?id=M4Xj5w0EcJ) | 针对NVFP4/MXFP4等微缩放4-bit格式只用固定浮点网格的问题，提出每组可从多个4-bit网格中择优的PO2方案，给出理论分析并实现多种网格族以提升量化精度。 | NeurIPS 2026 Spotlight |
| [LeapQuant: Efficient Linear Attention with Accurate Recurrent State Quantization](https://openreview.net/forum?id=9a4dEL5xo8) | 针对线性注意力LLM中循环状态读写成为推理瓶颈、直接量化误差累积的问题，提出免训练的LeapQuant，采用跨窗口一次量化并保留离群值作为高精度补偿token，实现近无损的8比特状态量化。 | ICLR 2027 avg 3.67 (4 4 3) |
| [LinQuant: Functional Invariances for Low-Precision Linear Recurrences](https://openreview.net/forum?id=6egpMpGwZE) | 针对线性递归模型低精度推理不成熟、直接量化 prefill 脆弱的问题，提出 LinQuant，利用旋转、对角缩放等七种保持计算不变的函数不变性改善可量化性，并实现 INT8/INT4 kernel。 | ICLR 2027 avg 3.67 (4 4 3) |
| [No Man Is an Island: Overlapping Pruning for Near-Unstructured Quality at 2:4 Efficiency](https://openreview.net/forum?id=KZGndNHcs6) | 针对LLM上2:4半结构化稀疏比非结构化稀疏掉点严重的问题，提出算法-硬件协同的Overlapping Pruning，使相邻选择窗口重叠以扩大掩码空间，同时保持2:4的硬件代价，质量接近非结构化剪枝。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Pruning and Distilling Mixture-of-Experts into Dense Language Models](https://openreview.net/forum?id=hmvlyb1yQu) | 针对MoE需加载全部专家参数、不利于内存受限部署的问题，提出将MoE转为稠密模型的系统框架：专家打分、选择、分组后拼接为稠密FFN并用知识蒸馏精炼。 | NeurIPS 2026 Oral |
| [Quantized Reasoning Models Think They Need to Think Longer, but They Do Not](https://openreview.net/forum?id=YulzlhXlgy) | 针对激进PTQ使推理模型准确率下降且思维链变长的问题，发现量化模型常在中间已得正确答案却过度思考，并定位到高熵位置偏好“wait”等标记，提出免训练的缓解方法。 | NeurIPS 2026 Oral |
| [Requential Coding: Pushing the Limits of Model Compression with Self-Generated Training Data](https://openreview.net/forum?id=gIGw6hwmJz) | 针对量化等参数编码长度随模型规模增长、prequential编码受数据熵限制的问题，提出requential coding，由教师从学生自身分布中挑选训练样本，仅记录选择以获得更短编码。 | NeurIPS 2026 Spotlight |

### 投机解码与并行生成（4 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [D-cut: Adaptive Verification Depth Pruning for Batched Speculative Decoding](https://openreview.net/forum?id=CacgTMv4l5) | 针对高并发下长草稿使投机解码验证开销膨胀的问题，提出D-cut，在整个batch上按草稿置信度跨请求剪枝验证token，并结合运行时代价模型自适应调整剪枝深度。 | ICLR 2027 avg 3.67 (4 4 3) |
| [D-PACE: Dynamic Position-Aware Cross-Entropy for Parallel Speculative Drafting](https://openreview.net/forum?id=QrjZX92zUN) | 针对speculative decoding草稿模型训练使用固定位置权重、不随接受瓶颈变化的问题，从期望接受长度推导动态逐位置权重，提出D-PACE损失以提升并行草稿器接受长度。 | NeurIPS 2026 Spotlight |
| [Orthrus: Memory-Efficient Parallel Token Generation via Dual-View Diffusion](https://openreview.net/forum?id=fwaVRSuVPd) | 针对自回归解码串行瓶颈与扩散LM质量下降、训练昂贵的问题，提出Orthrus，在冻结LLM上加轻量可训练模块构成共享KV缓存的扩散视图，实现内存高效的并行生成。 | NeurIPS 2026 Spotlight |
| [TreeGraft: Adaptive Multi-Drafter Grafting for Tree-Based Speculative Decoding](https://openreview.net/forum?id=dRhBDs50Cm) | 针对树式speculative decoding单一草稿模型在速度与质量间两难的问题，提出TreeGraft，让不同成本的多个草稿模型协同构建共享草稿树，由强草稿器重打分并嫁接扩展。 | NeurIPS 2026 Spotlight |

### KV cache 与长上下文（4 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [CompactAttention: Accelerating Chunked Prefill with Block-Union KV Selection](https://openreview.net/forum?id=H2kz1bJFuL) | 针对现有稀疏注意力不适配长上下文LLM分块prefill的问题，提出基于Block-Union KV选择的CompactAttention，在块粒度上高效选取KV以加速分块prefill。 | NeurIPS 2026 Spotlight |
| [History Replays Itself: Unleashing Long-Context Capability in Linear Attention](https://openreview.net/forum?id=Q9UhSURI9U) | 针对线性注意力固定大小状态难以承载长上下文记忆的问题，提出免训练即插即用的稀疏情景记忆 NoteBank，归档文本并通过 replay 用骨干原生前向读取证据，使 Gated DeltaNet 在 1M token 上的 RULER 检索准确率大幅提升。 | ICLR 2027 avg 3.67 (4 4 3) |
| [KVpop - Key-Value Cache Compression with Predictive Online Pruning](https://openreview.net/forum?id=QbNnbiHvpL) | 针对 KV cache 随上下文线性增长、现有启发式淘汰不能跟踪未来 token 效用的问题，提出 KVpop，直接监督 keep-or-drop 决策学习固定预算淘汰策略，在高压缩率下保持数学推理性能。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Periodic Weak Spots: Phase Sensitivity from Chunked KV-Cache Compression](https://openreview.net/forum?id=2dhoYgHiC2) | 针对分块KV-cache压缩带来的位置相关性问题，发现检索性能随token相对压缩窗口的相位周期性变化（phase-sensitivity），并通过从头预训练多种压缩设计复现和分析该现象。 | ICLR 2027 avg 4.00 (4 4 4) |

<a id="其他"></a>
## 其他（30 篇）

### 推理与测试时扩展（6 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [An Asymptotic Theory of Chain-of-Thought in In-Context Learning](https://openreview.net/forum?id=B3HqjP2biY) | 针对CoT推理深度如何影响泛化的问题，在线性回归in-context权重预测模型中用随机矩阵理论推导泛化误差精确公式，揭示相变、饱和与overthinking现象。 | NeurIPS 2026 Spotlight |
| [MUX: Continuous Reasoning via Multiplexed Tokens](https://openreview.net/forum?id=dXcdEoI6I5) | 针对自然语言推理每步只传一个子词、计算效率低的问题，提出MUX，将离散推理蒸馏为可无损复原的连续多路复用潜在token，实现高带宽紧凑推理。 | NeurIPS 2026 Spotlight |
| [Towards a Universal Causal Reasoner](https://openreview.net/forum?id=MeL6BM40Ro) | 针对LLM因果推理训练数据匮乏、难以泛化的问题，提出数据生成框架UniCo，覆盖因果阶梯18种查询类型并转译到代码与叙事领域，用精确因果推断保证答案质量后做SFT。 | NeurIPS 2026 Spotlight |
| [Backtracking with Linear-in-Depth Search-Space Growth: Width-Limited Tree Search for Large Language Models](https://openreview.net/forum?id=7683TYQZFN) | 针对序列搜索无法回溯、树搜索随深度指数膨胀的问题，提出Width-Limited Tree Search，以动态可扩展性准则限制每层宽度，使搜索树随深度线性增长并保留回溯能力。 | NeurIPS 2026 Spotlight |
| [Compare to Correct: Pairwise-Guided Logit Adjustment for LLM Test-Time Scaling](https://openreview.net/forum?id=3jRtNUf9T6) | 针对采样式test-time scaling只用答案频率或路径置信度聚合、缺少答案间比较的问题，受Condorcet原则启发提出PGLA，引入成对置信度比较并以KL正则目标调整投票logits。 | ICLR 2027 avg 3.67 (4 4 3) |
| [TTS-Route: Query-Adaptive Test-Time Scaling Graphs on the Fly](https://openreview.net/forum?id=1nVm6m48DD) | 针对LLM测试时扩展多为任务级算力分配、忽略单个query需求差异的问题，提出query自适应TTS路由方法TTS-Route，结合预算感知路由器估计动作成功率与Lagrangian动作选择，为每个query动态选择模型和扩展策略。 | ICLR 2027 avg 3.67 (4 4 3) |

### 预训练、数据配比与 scaling law（11 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Kaiyuan-2B: Open LLM Pretraining Guided by Quantile Benchmarking of Heterogeneous Corpora](https://openreview.net/forum?id=lwteHS4l8A) | 针对不同开放语料打分不可比、难以合理混合的问题，将其形式化为异构top-p混合，提出分位数基准测试的代理训练框架来比较各源数据效用，并据此训练Kaiyuan-2B。 | NeurIPS 2026 Spotlight |
| [LinMix: Data Mixing as Linear Domain Attribution](https://openreview.net/forum?id=VO8iMqGA6p) | 针对预训练数据配比方法用 Dirichlet 采样代理配比导致回归设计差、难以扩展到数百个领域的问题，提出 LinMix，在带上限单纯形顶点采样以解耦领域效应，得到可解释的线性领域归因与最优配比。 | ICLR 2027 avg 3.67 (4 4 3) |
| [LittleLearner: Language Models Under Pedagogically-Controlled Knowledge Exposure](https://openreview.net/forum?id=zSwgtp9S5a) | 针对网络规模语料使模型知识来源难以刻画的问题，构建仅含美国五年级以下内容的88B token语料LittleCurriculum，并训练2B模型LittleLearner作为研究知识习得的受控沙盒。 | NeurIPS 2026 Oral |
| [Scaling Laws for Multimodal Data Mixtures](https://openreview.net/forum?id=xX1gcyTLbF) | 针对多模态预训练中各模态如何配比及相互干扰缺乏科学认识的问题，基于MoE开展268组实验，推导文本、视觉、音频三模态数据混合的scaling laws。 | NeurIPS 2026 Spotlight |
| [Bridging Compute- and Data-Optimal Pretraining](https://openreview.net/forum?id=6HVSfPO1cT) | 针对算力增长快于高质量数据、经典scaling law假设数据无限的问题，提出Compute-Data scaling laws，引入token有效性函数衡量重复或改写数据相对新数据的价值。 | NeurIPS 2026 Oral |
| [How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models](https://openreview.net/forum?id=iBvm5lCnAJ) | 针对循环（深度复用）Transformer中一次递归相当于多少独立参数的问题，通过等深度预训练扫描拟合联合scaling law，测得递归等价指数约0.46。 | NeurIPS 2026 Spotlight |
| [Latent Taxonomies: How Property Induction Develops in Language Model Pre-training](https://openreview.net/forum?id=m5TLPK0U7O) | 针对语言模型是否以及如何在预训练中形成类别化属性归纳的问题，构建合成实体的层次分类体系注入Pythia和OLMo 2的继续预训练，发现仅靠下一词预测即可涌现与分类对齐的归纳行为。 | ICLR 2027 avg 4.00 (4 4 4) |
| [Small-Scale Experiments: Are We There Yet?](https://openreview.net/forum?id=hAZxes7EMV) | 针对小规模实验中 scaling law 不可靠的问题，指出混淆因素是超参数调优，小模型对超参高度敏感且该敏感性随规模减弱，并提出新的以模型为中心的研究方法论。 | ICLR 2027 avg 3.67 (4 4 3) |
| [SMELT: Scaling Laws for Compute-Matched MoE Looped Transformers](https://openreview.net/forum?id=RFvMxqnGL9) | 针对Looped Transformer的增益混杂了额外计算量的问题，在MoE Transformer上与FLOPs、参数量和KV cache匹配的非循环基线比较，研究循环本身是否有优势并给出scaling law。 | ICLR 2027 avg 4.00 (4 4 4) |
| [Smooth Scaling Laws Hide Stepwise Token Learning](https://openreview.net/forum?id=THZDVZArRH) | 针对LLM损失为何呈平滑幂律scaling law的问题，用sigmoid拟合token损失轨迹，发现token学习集中于局部阶跃且学习时间谱决定scaling law，并据此重塑训练分布加速训练。 | NeurIPS 2026 Spotlight |
| [UltraBERT: Beyond the Limit of BERT Pre-Training](https://openreview.net/forum?id=5nZYvSLKhV) | 针对双向编码器预训练沿用小规模惯例、未充分优化的问题，系统研究训练token数、掩码率和蒸馏剪枝等设计，并据此训练在分类与检索上均有竞争力的UltraBERT。 | ICLR 2027 avg 4.00 (4 4 4) |

### 扩散语言模型（7 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [ARA: Asynchronous Restoration Attribution for Attention Heads in Diffusion Language Models](https://openreview.net/forum?id=faABsoUN7r) | 针对扩散语言模型中注意力头重要性随去噪阶段变化而不明的问题，提出 Asynchronous Restoration Attribution (ARA)，按独立采样的调度逐步恢复各头输出以捕捉交互依赖贡献，用于剪枝与稀疏注意力。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Clock Diffusion: Efficient Semi-Autoregressive Continuous Diffusion Language Models](https://openreview.net/forum?id=6mobCb4hQ7) | 针对连续扩散语言模型缺乏变长生成与 KV cache 且质量落后的问题，提出 Clock Diffusion，用位置相关噪声调度定义半自回归连续扩散 LM，在 OpenWebText 上取得 SOTA 似然界。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Continuous Latent Diffusion Language Model](https://openreview.net/forum?id=BXGQBSGCtv) | 针对离散扩散等非自回归方法难以兼顾效率、表示学习与全局语义建模的问题，提出层次化连续潜空间扩散语言模型Cola DLM，结合Text VAE与block-causal DiT先验。 | NeurIPS 2026 Spotlight |
| [Ermine: Neural Differential Scaling Laws for Diffusion Language Models](https://openreview.net/forum?id=xowZZM2XqB) | 针对扩散语言模型沿用 Chinchilla 定律在扩散时间步上均匀分配算力的低效问题，提出微分 scaling law Ermine，并用分位数分层采样与稀疏 MoE 实现，提升 DLM 计算效率。 | ICLR 2027 avg 3.67 (4 4 3) |
| [From Next-Token to Next-Block: A Principled Adaptation Path for Diffusion LLMs](https://openreview.net/forum?id=VLjkAcK9fS) | 针对从头训练扩散语言模型成本高、AR到DLM适配路径不明的问题，论证Block-Diffusion是自然目标，并提出从下一token逐步过渡到下一block的原则性适配路径。 | NeurIPS 2026 Spotlight |
| [Reasoning with Undecoded Tokens in Diffusion Language Models](https://openreview.net/forum?id=Rx75ZMFQKT) | 针对扩散语言模型推理计算量大的问题，发现其准确性依赖对未解码token的联合预测，将其视为潜在token并提出调节其数量的方法以平衡速度与质量，还可引入自回归模型。 | NeurIPS 2026 Spotlight |
| [The Design Space of Tri-Modal Masked Diffusion Models](https://openreview.net/forum?id=NBUCuy2uaq) | 提出首个从头预训练的文本、图像、音频三模态masked diffusion模型，系统研究临界批量、多模态缩放律与模态混合等设计空间以提升训练稳定性与效率。 | NeurIPS 2026 Spotlight |

### 上下文学习（5 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Can In-Context Learning Support Intrinsic Curiosity?](https://openreview.net/forum?id=aHSKeImV3Z) | 针对基于学习进度的内在好奇心需要昂贵梯度内循环的问题，研究能否用序列模型的in-context learning作为免更新世界模型来计算探索奖励。 | NeurIPS 2026 Oral |
| [Context Language Models](https://openreview.net/forum?id=U1ObEVC4A7) | 针对LLM上下文依赖外部框架管理的问题，提出Context Language Models，让模型把上下文当作可编辑文件自主管理，并可扩展到多智能体系统。 | ICLR 2027 avg 4.00 (4 4 4) |
| [Convergent Emergence of In-Context Learning Across Modalities](https://openreview.net/forum?id=o0eustAJW1) | 针对few-shot ICL是否跨领域普遍涌现及其共同结构的问题，构建跨模态受控框架在多种模态上实例化同一任务集，检验ICL难度分布跨模态一致的趋同涌现假设。 | ICLR 2027 avg 3.67 (4 4 3) |
| [Do LLMs Learn from Rewards in Context? : Rethinking the role of reward in In-Context RL](https://openreview.net/forum?id=c9GSAkKpkb) | 针对in-context RL是否真正从奖励中学习的问题，通过多模型多基准对照实验发现奖励作用很小、打乱轨迹同样有效，论证直接ICRL更接近一种in-context learning。 | NeurIPS 2026 Spotlight |
| [The Value of Being Wrong: Self-Mined Visual In-Context Learning from Errors](https://openreview.net/forum?id=dVu1u4QgAp) | 针对视觉上下文学习依赖复杂反事实示例构造流程的问题，提出SMILE，离线收集目标VLM自身预测错误作为困难示例池，测试时按预测检索作为示范。 | NeurIPS 2026 Spotlight |

### 博弈与逆强化学习（1 篇）

| 论文 | 一句话总结 | 来源 |
|---|---|---|
| [Recovering and Certifying Incentives in Zero-Sum Stopping Games](https://openreview.net/forum?id=VTj3YBDwJi) | 针对零和停止博弈中的离线逆强化学习问题，一次求解共同延续价值，由边界值恢复双方激励与博弈值，并通过全局验证排除有利偏离，在光滑拟合类中给出必要性、充分性与唯一性保证。 | ICLR 2027 avg 3.67 (4 4 3) |
