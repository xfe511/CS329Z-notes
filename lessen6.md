# Lecture06 Agent设计模式与脚手架 知识点总结
> CS329Z Engineering AI Agents｜精简复习版，中英对照

## 一、Workflow（工作流） VS Agent（智能体）
**核心区分：控制权（控制流在哪里）**

1. **Workflow 工作流**：控制流写死在**程序代码**中
    - ✅优点：可预测、易调试、复现性好
    - ❌缺点：灵活性差，仅能处理预设场景
    - 适用：结构清晰、重复执行的任务
2. **Agent 智能体**：控制流交给**LLM大模型**动态决定
    - ✅优点：适应性强，可处理未知、需要探索的任务
    - ❌缺点：行为不可预测，调试困难
    - 适用：需要灵活决策、探索的复杂任务

> 工程现实：**绝大多数生产系统是两者混合使用**。

| | Workflow | Agent |
|---|---|---|
|Control Flow 控制流|Code 代码|LLM 大模型|
|Adaptation 适应性|固定分支循环|根据观测动态选下一步|
|Best Fit|结构明确可重复任务|需要探索灵活决策任务|

## 二、五大 Workflow 工作流设计模式（Anthropic分类）
1. **Prompt Chaining 提示词链式串联**
    将大任务拆分为串行小步骤；上一步输出作为下一步输入；**牺牲延迟换取准确率**。

2. **Routing 路由分发**
    先对输入分类，分发到对应模型/提示词；简单任务用小模型，复杂任务用大模型，节约成本。

3. **Parallelization 并行模式**
    - Sectioning分片并行：多个独立子任务同时运行
    - Voting投票并行：同一任务多次推理，投票聚合结果（Self‑Consistency）

4. **Orchestrator‑Workers 编排器‑工作者**
    编排器LLM**运行时动态拆解任务**，派发给多个worker子模型；子任务事先不可预知。

5. **Evaluator‑Optimizer 评估‑优化迭代**
    生成器输出，评估器给出反馈，循环迭代优化；
    两个必要条件：①反馈可以清晰描述；②生成器能够根据反馈改进。

> 真实业务系统一般**组合多种模式**。
> 示例：STORM论文生成系统 = Prompt Chaining + Orchestrator‑Workers + Parallelization。

## 三、Agent推理与执行设计模式（自主Agent）
1. **ReAct（Reason + Act）思考‑行动**
    交替执行：`思考Thought → 行动Act → 观测Observation`循环。
    - 对比CoT：CoT仅做内部推理，不调用工具，容易产生幻觉
    - 对比Act‑Only：直接调用工具，缺少思考逻辑，盲目执行
    - 提示效果有限，**微调可进一步提升ReAct性能**。

2. **Reflexion 反思模式**
    基于**外部环境反馈**对失败轨迹做自我反思，将教训存入长期记忆，后续任务规避同类错误。

    > ⚠️重要论文结论《LARGE LANGUAGE MODELS CANNOT SELF‑CORRECT REASONING YET》：
    > **仅靠大模型自我评价自身输出，性能会下降；反思必须依赖外部真实反馈，不能纯脑补自省。**

3. **CRITIC**
    校验器(Critic)本身可以调用外部工具做核验，不单纯依赖模型内部知识判断对错。

4. **CodeAct**
    使用**可执行代码作为Action动作**，而非JSON/文本工具调用。
    优势：擅长复杂逻辑、循环运算；交互轮次更少，任务成功率更高。

5. **ReWOO（Reasoning Without Observation）先规划后执行**
    一次性生成完整计划，批量执行工具获取证据，最后统一求解；相比ReAct走一步看一步，**降低Token消耗**。

6. **LLMCompiler**
    ReWOO升级版；生成DAG任务图，支持**工具并行执行 + 中途动态重规划**；降低推理延迟，带来速度提升。

> 小结
> ReAct：思考行动交替；Reflexion：外部反馈驱动反思；
> CodeAct：代码作为动作；ReWOO/LLMCompiler：先规划，支持批量、并行工具调用。

## 四、Agent上下文管理 Context Management
### 两大核心原则
1. **Focus the Context 聚焦上下文**：上下文窗口只保留当下真正需要的信息，拒绝`context bloat`上下文膨胀，不必把全部历史塞进prompt。
2. **Preserve Continuity 保留连续性**：务必保留目标、约束、任务进度等关键信息。

### 5种上下文管理模式
1. **Persistent Event Log 持久事件日志**
    追加式、不可变日志完整保存所有动作、观测；每次调用LLM时，从事件日志重新拼装Prompt；便于调试、外部监控。案例：OpenHands。

2. **Memory Offloading 内存卸载**
    将暂时不用的信息卸载到外部长期存储（向量库等）；上下文窗口仅保留当前工作集；需要时再检索加载。案例：MemGPT。

3. **Compaction 压缩摘要**
    LLM对长交互历史做摘要压缩，用简短摘要替换原始大段内容，节约Token。

4. **Observation Masking 观测屏蔽/截断**
    保留思考链路，**对冗长工具返回结果做截断隐藏**（大日志、程序输出）；编码Agent场景非常实用。

5. **Context Isolation 上下文隔离（子Agent）**
    子Agent拥有独立上下文，仅把最终结果传给主Agent，中间过程不污染主上下文；
    进阶：Progressive Disclosure渐进披露，用到才加载工具/文档，不全量载入。

> 工程实践：多种上下文策略可以叠加混用。

## 五、案例：Pi — 极简Agent脚手架
1. 设计哲学：**让框架适配业务，而不是业务适配框架**；极简内核，高级能力依靠扩展实现。
2. 运行循环：ReAct风格循环，JSON格式工具调用。
3. 默认工具：`read`、`bash`、`edit`、`write`；其余能力依靠bash实现。
4. 上下文管理：事件日志、渐进披露、压缩。
5. ⚠️安全风险：无内置权限校验；和进程拥有同等权限，自动执行命令，生产环境必须额外做防护。
6. 缺失内置能力：无子Agent、无规划模式、无权限校验。

## 📖本章简答题复习要点
1. 区分Workflow与Agent看**控制流的位置**；工业生产系统经常混合两者。
2. 5大工作流模式：链式、路由、并行、编排‑工作者、评估‑优化。
3. Agent推理模式重点：ReAct循环；Reflexion依赖外部反馈，模型不能凭空自我纠错；CodeAct以代码作为动作；ReWOO/LLMCompiler先规划，支持并行工具调用。
4. 上下文工程两大原则：聚焦上下文、保留任务连续性；掌握5种上下文管理模式。
5. Pi属于极简ReAct脚手架，内核极简，缺少原生安全防护。
