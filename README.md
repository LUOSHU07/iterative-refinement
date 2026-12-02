# iterative-refinement

一个指导 AI 智能体（Agent）以**闭环方式**完成多步骤任务的 Skill：定目标 → 做计划 → 分步执行并逐步检查 → 整体反驳 → 迭代优化，直到达到验收标准。

An agent Skill that closes the loop: measurable goals → planned steps → execute-and-verify each step → adversarial review → iterate until acceptance criteria are met.

## 设计依据

- 工作流模式：plan-and-execute with verification + evaluator-optimizer（Anthropic《Building effective agents》）
- 反思机制：Reflexion（Shinn et al. 2023），并吸收自我纠错文献的修正性证据——**外部可验证信号优先于自我反思**（Kamoi et al. TACL 2024；Huang et al. 2023；memory confabulation, Dixit 2026）
- 独立批判者：Cross-Refine / self-bias 研究表明，独立上下文的批判者优于自我批判

## 核心机制

| 机制 | 说明 |
|------|------|
| 可判定验收标准 | 任务开始前定 1–3 条可执行验证标准，杜绝"看起来完成了" |
| 验证分级 A/B/C | 实测运行 > 静态核对 > 人工审读；无法实测必须声明"未经实测" |
| 局部修订 + 差异回归 | 只改失败点、只重验受影响验证，避免把已验证部分改坏 |
| 对象锚定 | 开工锁定被修改对象，交付前核对交付物就是该对象本身 |
| 边界导向验证 | 结构化输入列边界矩阵逐项实测（空/多列/NaN-Inf/BOM/编码…），缺口即未通过 |
| 软缺陷硬判据 | 原产物缺测试须单独记录，已有测试则记"测试覆盖不足"并给缺口 |
| 三态自检 | 每项结论只写：确证有问题 / 确认正确 / 不确定，不为凑数编造发现 |
| 信号先于诊断 | 批评先引用原始验证信号再下诊断，防止虚构归因（memory confabulation） |
| 选择性事实核查 | 只核查高风险的数值/命令参数/阈值/引用断言，不逐句全拆 |
| 条件式独立批判者 | 对外交付/高风险/重大分歧时调用；不可用时自审并声明视角单一 |

## 实测基线（v5.3.4）

用预埋缺陷的基准任务盲测（代码任务 5 个预埋缺陷：吞异常 / 未绑定 / 空输入除零 / 缺列 / 缺测试，n≥3 次运行，双模型交叉验证）：

- **缺陷召回 100%**（含软缺陷"缺测试"：技能臂 16/16，同模型裸跑 0/13，Fisher 双侧 p≈3×10⁻⁸）
- **功能 100%**（交付脚本全部实跑通过：正常/空文件/缺列/非数值/缺文件 5 类输入）
- **规则成本 2,417 字符**（较 v4.1 的 5,849 字符 −59%，召回与功能零损失）

基准任务与评分协议见 `iterative-refinement/assets/benchmarks/`。

## 目录结构

```
iterative-refinement/
├── SKILL.md                      # 主指令（闭环：定标准→局部修复→整体审查→迭代）
├── assets/
│   ├── plan-template.md          # 计划追踪模板（跨会话/高风险时加载）
│   └── benchmarks/               # 自检基准（预埋缺陷任务 + 答案 + 评分协议）
└── scripts/
    └── sync-check.ps1            # 维护工具：多副本哈希一致性检查
```

## 安装

将 `iterative-refinement/` 目录复制到你的 Agent 技能扫描目录，例如：

- Claude Code / SciMaster：`~/.claude/skills/` 或对应的 skills 目录
- Codex CLI：`.codex/skills/`

新会话中即可通过自然语言触发，例如："用迭代求精的方式帮我完成 XX，做完再自己检查几遍"。
