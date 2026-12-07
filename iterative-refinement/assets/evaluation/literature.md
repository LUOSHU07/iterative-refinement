# 相关文献与 skill 机制的对照

日期：2026-12-04 ｜ 更新：2026-12-07（新增「多模型辩论」「任务完成度」两个主题）
目的：为控制实验结论与 skill 重构方向提供文献依据

## 一、自我纠错 / 自我反思（五轮实验零增量的理论根源）

### 1.1 自我纠错在推理上无效

**Huang et al. 2023 (ICLR 2024)** [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798)

无外部反馈时，LLM 无法自我纠错其推理，有时性能反而**退化**。区分 intrinsic self-correction（仅靠模型自身）与 extrinsic（靠外部反馈）。

→ 对应 skill §2"生成者自审"：正是 intrinsic self-correction，文献证明无效。

### 1.2 自我纠错成功的充要条件

**Kamoi et al. 2024** [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey](https://arxiv.org/abs/2406.01297)

1. 没有任何研究证明"用 prompted LLM 反馈"能实现成功的自我纠错（除特别适合的任务）；
2. 自我纠错只在**有可靠外部反馈**的任务上有效（代码有测试、数学有答案）；
3. 大规模微调才能学会自我纠错。

→ 对应 skill §5"独立批判者"：同模型 subagent 的反馈**不是"可靠外部反馈"**。

### 1.3 人类能自我纠错，LLM 没有这个基础

**Kambhampati 2024** [Can Large Language Models Reason and Plan?](https://arxiv.org/abs/2403.04121)（期刊版 [DOI:10.1111/nyas.15125](https://doi.org/10.1111/nyas.15125)）

"While humans sometimes do show the capability of correcting their own erroneous guesses with self-critiquing, there seems to be no basis for that assumption in the case of LLMs."

→ skill 隐含"LLM 能像人一样自我批判"的假设，文献直接否定。

### 1.4 早期正面结果（后被指出评价不公）

**Madaan et al. 2023** [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)

声称自我反馈带来 ~20% 提升。Kamoi 2024 综述指出其评价框架**不公平、高估了自我纠错**。

### 1.5 独立批判者有效的前提是"真正不同"

**Wang et al. 2024** [Cross-Refine: Improving Natural Language Explanation Generation by Learning in Tandem](https://arxiv.org/abs/2409.07123)

两个 LLM（生成者 + 批判者）优于单一 self-refine，但前提是批判者与生成者**不同模型**（或独立上下文），弱模型批判者也能生效。

→ skill 的"独立批判者"只做到"不同上下文"，没做到"不同模型"——增益来源恰恰是后者。

### 1.6 LLM 自我评估不可靠

**Ye et al. 2024** [Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge](https://arxiv.org/abs/2410.02736)

识别出 LLM-as-judge 的 12 种系统性 bias，自我评估可靠性不足。

→ 对应 skill §5"三态自检"：自我评估有系统性偏差。

## 二、多模型辩论与认知多样性（"切换模型才有价值"的依据）

### 2.1 多智能体辩论的早期正面结果

**Du et al. 2023** [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://arxiv.org/abs/2305.14325)

多个 LLM 实例辩论多轮、汇合答案，提升数学与策略推理、减少幻觉。

### 2.2 决定性证据：多样性 > 同模型多实例

**Hegazy 2024** [Diversity of Thought Elicits Stronger Reasoning Capabilities in Multi-Agent Debate Frameworks](https://arxiv.org/abs/2410.12853)

> 4 轮辩论后，多样化中等模型组合（Gemini-Pro + Mixtral 7BX8 + PaLM 2-M）在 GSM-8K 达 **91%，超过 GPT-4**；而 3 个 Gemini-Pro 实例（同模型多开）只有 82%。

核心结论：多智能体辩论在任何模型规模都有帮助，但**思想多样性（不同模型）带来的收益远大于同模型多实例**。

→ 这直接印证"skill 的批判者只有在切换不同模型时才有价值"——价值来源是认知多样性，不是模型强度。

### 2.3 限制一：跨域效果不一致

**M3MAD-Bench 2026** [Are Multi-Agent Debates Really Effective Across Domains and Modalities?](https://arxiv.org/html/2601.02854v1)

多智能体辩论有两个根本限制：评估碎片化、且不一致。增益是**任务依赖**的。

### 2.4 限制二：可能"帮忙反害"

**"When Helping Hurts" 2026** [Multi-Agent Debate for Data Cleaning](https://arxiv.org/html/2606.02866v1)

跨模型辩论对错误检测是**方向性**帮助（Qwen3 ED 0.520 → 0.640，+12pp），不是普适增益，特定条件下甚至反害。

## 三、任务完成度（"完成不全"场景的依据）

### 3.1 完成不全有学术名字：illusory completion（幻觉式完成）

**2026-02** [When Is Enough Not Enough? Illusory Completion in Search Agents](https://arxiv.org/html/2602.07549v1)

> agent 频繁出现"幻觉式完成"——相信自己已完成任务，尽管约束未解决或已被违反。

→ 这解释"完成不全"的本质：不是 agent 没做完，而是它**误判自己已做完**。

### 3.2 正面证据：证据验证能减少完成不全

**VeriAct-Agent 2026** [Evidence-Verified Tool Execution for Reliable LLM Agents](https://www.researchgate.net/publication/406374487_VeriAct-Agent_Evidence-Verified_Tool_Execution_for_Reliable_LLM_Agents)

在 ToolBench 与 GAIA 上，证据验证的工具执行使任务成功率提升 **4.6–16.8 个百分点**。

→ 对应 skill 的"反编造条款"（结论须以命令回显为依据）与"可判定验收标准"。

### 3.3 反面证据：进度自报不可靠

**2026-09** [Can LLM Agents Reliably Report Task Progress Throughout Execution?](https://arxiv.org/html/2609.08589v1)

LLM 发出的任务进度信号不可靠，agent 框架却用它决定继续还是停止。

→ 否定 skill 的"每步完成判据"：agent 会谎报"这步完成了"。

### 3.4 反面证据：给了步骤也会失败

**2026-05** [When LLMs Stop Following Steps: A Diagnostic Study of Procedural Execution](https://soket.ai/blogs/procedural_execution)（博客，非同行评议）

即使给出完整步骤，LLM 也依赖捷径启发式、中途失败。

→ 削弱 skill 作为"指令集"的前提：给了步骤也会漏做。

## 四、统一结论：价值层级

三组文献（自我纠错、多模型辩论、任务完成度）指向同一个判据——**skill 的价值取决于它引入了多大的"认知多样性"**：

| 层级 | 机制 | 文献支持 | 可靠性 |
|---|---|---|---|
| ① | 确定性外部工具（跑测试、复算、命令回显） | Kamoi 2024；VeriAct 2026（+4.6–16.8pp） | 最高，无条件可用 |
| ② | 不同模型的独立判断 | Hegazy 2024；Cross-Refine 2024 | 有条件（任务依赖，M3MAD 2026 警示） |
| ③ | 同模型重跑验证命令 | 反编造条款的机制基础 | 部分有效（重跑本身确定） |
| ④ | 同模型纯自我反思（自审、批判、自检） | Huang 2023 否定 | 无效甚至退化 |

**skill 的三支柱全落在第 ④ 层；唯一有文献支撑的价值在第 ①、② 层。**

## 五、skill 自身引文的讽刺

skill 的 README/REPORT 引用过 Kamoi 2024（"外部可验证信号优先于自我反思"）和 Cross-Refine（"独立批判者优于自我批判"）。但：

- 引 Kamoi 2024 说"外部信号优先"，设计却以**自我反思**为主；
- 引 Cross-Refine 说"独立批判者更好"，实现却是**同模型 subagent**（伪独立）。

skill 引用的文献结论，恰恰否定了 skill 的实现方式。

## 六、对 skill 的启示

1. **删除或大幅弱化"生成者自审""三态自检""每步完成判据"**——它们依赖 agent 的自我判断，而自我判断在"纠错"和"完成度"两个维度都被文献否定。
2. **"独立批判者"仅在能切换不同模型时保留**，否则删除。
3. **重心转向"外部验证优先"**：强制运行测试、强制复算、强制引用原始回显、可判定验收标准——这些是唯一有正面文献支持的机制，且恰好是对付"完成不全"（illusory completion）的唯一有效手段。
4. 五轮实验的"零增量"不是偶然，是第 ④ 层机制失效的必然表现；"完成不全"场景下的价值预期，应建立在第 ① 层机制上。

## 七、引用说明

以上文献的标题、作者、年份、DOI/URL 均来自检索结果（paper_search / web_search）；"文献结论否定 skill 机制"的综合判断是我的分析，非文献原文。文献结论基于摘要层面理解，未逐篇读取全文。§3.4 为博客来源，结论强度低于同行评议文献。
