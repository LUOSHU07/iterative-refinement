# iterative-refinement

> ⚠️ **状态声明（2026-12-05）**：本 skill 的核心价值主张（软缺陷判据、独立批判者、边界矩阵带来可测量质量增益）**未获控制实验支持**。五轮三臂对照（含强/弱模型、反先验任务、长任务、必然失败任务）均未测出 skill 有裸跑做不到的事。**使用前请阅读 [KNOWN-ISSUES.md](KNOWN-ISSUES.md)。**

> **v5.3.10（2026-12-21）**：自测/复跑沙箱固定到系统临时目录、跑完即删；表头校验改为按列名映射兼容列序变化；仓库根目录即技能包（SKILL.md 位于根）。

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
| 软缺陷判据 | 原产物缺测试须单独记录，已有测试则记"测试覆盖不足"并给缺口；判据按产物类型分派（代码 / 写作 / 配置） |
| 三态自检 | 每项结论只写：确证有问题 / 确认正确 / 不确定，不为凑数编造发现 |
| 信号先于诊断 | 批评先引用原始验证信号再下诊断，防止虚构归因（memory confabulation） |
| 选择性事实核查 | 只核查高风险的数值/命令参数/阈值/引用断言，不逐句全拆 |
| 条件式独立批判者 | 对外交付、高风险、数值计算、长期维护产物或重大分歧时调用；结论须先复现再写入；不可用时自审并声明视角单一 |

## 实测基线（v5.3.9）

预埋缺陷的基准任务盲测，强模型（dspro）与弱模型（dsflash）双档交叉验证：

- **软缺陷召回依赖任务形态**：复杂任务上技能臂 20/20 vs 裸跑 0/20（p ≈ 1.5×10⁻¹¹）；但三臂对照显示，简单任务（明显缺测试/缺出处）上裸跑同样命中，skill 的真实增量在产出体积与记录正式性，不在召回
- **功能正确性 100%**：交付脚本全部实跑通过
- **硬缺陷识别无差异**：SQL 注入、资源泄漏、灾难性抵消、文档假事实等，技能臂与裸跑相同——这部分由模型能力决定
- **独立批判者 precision**：强模型 20/20，弱模型 10/11；补上自审在数值稳定性维度的盲点（1/5 → 5/5）
- **规则成本 2,913 字符**：较 v4.1 的 3,706 字符减少 21%，上述召回与功能零损失

完整方法、结果与局限见 [REPORT.md](REPORT.md)；基准任务与评分协议见 `assets/benchmarks/`。

## 目录结构

```
.
├── README.md
├── REPORT.md                     # 评测报告（方法、结果、局限）
├── KNOWN-ISSUES.md               # 已知问题与未获支持的价值主张
├── SKILL.md                      # 主指令（闭环：定标准→局部修复→整体审查→迭代）
├── LICENSE                       # 木兰宽松许可证 v2（Mulan PSL 2.0）
└── assets/
    ├── plan-template.md          # 计划追踪模板（跨会话/高风险时加载）
    ├── benchmarks/               # 13 个预埋缺陷任务 + 答案键 + PROTOCOL.md 评分协议
    └── evaluation/               # 三臂对照实验报告与文献对照（价值层级）
```

## 安装

仓库根目录即技能包：把本仓库克隆或复制到你的 Agent 技能扫描目录下的 `iterative-refinement/` 子目录即可，例如：

- Claude Code / SciMaster：`~/.claude/skills/iterative-refinement/` 或对应的 skills 目录
- Codex CLI：`.codex/skills/iterative-refinement/`

新会话中即可通过自然语言触发，例如："用迭代求精的方式帮我完成 XX，做完再自己检查几遍"。

## 许可证

Copyright (c) 2026 LUOSHU07。本仓库以木兰宽松许可证第 2 版（Mulan PSL v2）授权，见 [LICENSE](LICENSE)。
