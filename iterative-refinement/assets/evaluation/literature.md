# 相关文献与 skill 机制的对照

日期：2026-12-04　｜　目的：为五次控制实验的"零增量"结论提供文献依据

## 一、核心文献（按与 skill 的相关度）

### 1. 自我纠错在推理上无效

**Huang et al. 2023 (ICLR 2024)** [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798)

关键结论：无外部反馈时，LLM 无法自我纠错其推理，有时性能反而**退化**。区分了 intrinsic self-correction（仅靠模型自身）与 extrinsic（靠外部反馈）。

→ 对应 skill §2"生成者自审"：这正是 intrinsic self-correction，文献证明无效。

### 2. 自我纠错成功的充要条件

**Kamoi et al. 2024** [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey](https://arxiv.org/abs/2406.01297)

三条结论：
1. **没有任何研究证明**"用 prompted LLM 反馈"能实现成功的自我纠错（除了特别适合的任务）；
2. 自我纠错只在**有可靠外部反馈**的任务上有效（如代码有测试、数学有答案）；
3. 大规模微调才能让模型学会自我纠错。

→ 对应 skill §5"独立批判者"：批判者是同模型 subagent，反馈来自同一个 LLM，**不是"可靠外部反馈"**。这是 skill 无法产生增量的理论根源。

### 3. 人类能自我纠错，LLM 没有这个基础

**Kambhampati 2024** [Can Large Language Models Reason and Plan?](https://arxiv.org/abs/2403.04121)（期刊版 [DOI:10.1111/nyas.15125](https://doi.org/10.1111/nyas.15125)）

"While humans sometimes do show the capability of correcting their own erroneous guesses with self-critiquing, there seems to be no basis for that assumption in the case of LLMs."

→ skill 的设计隐含了"LLM 能像人一样自我批判"的假设，文献直接否定。

### 4. 早期正面结果（后被指出评价不公）

**Madaan et al. 2023** [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)

声称自我反馈带来 ~20% 提升。但 Kamoi 2024 综述指出，这类研究的评价框架**不公平、高估了自我纠错**（unfair evaluations that over-evaluate self-correction）。

### 5. 独立批判者有效的前提是"真正不同"

**Wang et al. 2024** [Cross-Refine: Improving Natural Language Explanation Generation by Learning in Tandem](https://arxiv.org/abs/2409.07123)

两个 LLM（生成者 + 批判者）优于单一 self-refine。但关键前提：批判者与生成者是**不同的模型**（或独立上下文），且弱模型批判者也能生效。

→ skill 的"独立批判者"只做到了"不同上下文"，没做到"不同模型"——Cross-Refine 的增益来源恰恰是后者。

### 6. LLM 自我评估不可靠

**Ye et al. 2024** [Justice or Prejudice? Quantifying Biases in LLM-as-a-Judge](https://arxiv.org/abs/2410.02736)

识别出 LLM-as-judge 的 12 种系统性 bias，自我评估可靠性不足。

→ 对应 skill §5"三态自检"（确证有问题/确认正确/不确定）：自我评估有系统性偏差。

## 二、理论链条：为什么五次实验零增量

skill 的三个支柱机制，恰好落在文献划定的"无效区"：

| skill 机制 | 文献判定 | 机制本质 |
|---|---|---|
| §2 生成者自审 | Huang 2023：intrinsic self-correction 无效 | 同模型自我反思 |
| §5 独立批判者 | Kamoi 2024：只有外部反馈有效；Cross-Refine：需不同模型 | 同模型 subagent，伪独立 |
| §5 三态自检 | Ye 2024：LLM-as-judge 有 bias | 同模型自我评估 |

**skill 唯一可能有效的机制是 Kamoi 2024 说的"可靠外部反馈"（代码测试、数学答案、工具执行），但 skill 没有把重心放在这上面——它的三个支柱全是"同模型自我反思"。**

## 三、skill 自身引文的讽刺

skill 的 README/REPORT 引用过 Kamoi 2024（"外部可验证信号优先于自我反思"）和 Cross-Refine（"独立上下文的批判者优于自我批判"）。但：

- 引 Kamoi 2024 说"外部信号优先"，设计却以**自我反思**为主（§2 自审是核心流程）；
- 引 Cross-Refine 说"独立批判者更好"，实现却是**同模型 subagent**（伪独立）。

skill 引用的文献结论，恰恰否定了 skill 的实现方式。

## 四、对 skill 的启示

1. **删除或大幅弱化"生成者自审"**（Huang 2023 证明无效）。
2. **"独立批判者"必须换成真正的不同模型或外部工具**，否则就是 Self-Refine 的变体（Kamoi 2024 证明无效）。
3. **重心应转向"外部可验证信号"**：强制运行测试、强制复算、强制引用原始回显——这些是 Kamoi 2024 唯一确认有效的反馈源。
4. 五次实验的"零增量"不是偶然，是上述理论结论的必然表现。

## 五、引用说明

以上文献的标题、作者、年份、DOI 均来自检索结果（paper_search / web_search）；"文献结论否定 skill 机制"的综合判断是我的分析，非文献原文。文献摘要仅提供结论层面依据，未逐篇读取全文。
