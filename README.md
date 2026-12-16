# 论证拆解与论证批判

[English](#english)

这两个 Codex skill 最初是给我自己用的。现在放出来，方便有同样需求的人做个人学习和非商业研究。

## 选择技能

两个技能都属于**论证分析**。按你希望得到的结果选择入口。

| 任务 | 技能 | 适合的问题 |
| --- | --- | --- |
| 论证重构 | [论证拆解](argument-decomposition/SKILL.md) · v1.2.1 | 作者从哪些前提出发？推导依赖什么？哪些理由没有说出来？ |
| 论证评价 | [论证批判](argument-criticism/SKILL.md) · v1.3.1 | 理由足够吗？这一步有没有反例？一条路线失败后，结论还有其他支持吗？ |

只想读懂原文时，选论证拆解。需要评价时，直接选论证批判，它会先完成或复核拆解。两者默认采用二级分析。一级适合把握主线，三级适合核对争议步骤。

## 安装与调用

把 `argument-decomposition/` 和 `argument-criticism/` 并列放进同一个 [Codex 技能目录](https://learn.chatgpt.com/docs/build-skills)，保留各自的 `SKILL.md`、`agents/` 与 `references/`。拆解可单独使用，批判 v1.3.1 与拆解 v1.2.1 配套。

> 请用 $argument-decomposition 完整拆解下文关于通勤时间的论证，展示前提、推导和结论，文末另附一段自然语言重构。

> 请用 $argument-criticism 判断下文的结论能否成立。如果有多条支持路线，请分别评价。

论证拆解一次处理一个发言者的一项完整论证。先展示目标、必要定义、编号前提、各步推导和最终支持判断，再另起一段，用自然语言连起理由和结论。只有末段省去编号、技术标签和分析者的评价。多条独立论证逐条处理。论证批判须先完成或复核对应的完整拆解，交付前检查每项异议是否抬高了原主张的证明要求。

## 非演绎推理怎么查

1. **拆解**　对每一步找出原结论、直接依据、支持理由与适用条件，保留比较对象和主张强度。按[拆解流程](argument-decomposition/references/non-deductive.md)写回原有四项标注。
2. **批判**　先按[支持检查](argument-criticism/references/assessment.md#非演绎推理)固定目标，再按[归纳、溯因、类比、因果、证言、实践、规范](argument-criticism/references/non-deductive.md)的相应步骤检查。材料允许时可作概率比较。遇到例外或特殊逻辑时另查[击败、非单调逻辑、反事实与模态](argument-criticism/references/defeat-and-semantics.md)。
3. **形成判断**　说清每条证据起了什么作用，合并后能支持到哪一步，是否[达到作者的主张](argument-criticism/references/ranking-and-report.md#原论证是否达标)。原论证获得的支持与批判本身的把握分开报告。

例如，同一组罕见错字可以让两种传抄解释都优于独立出错，却无法指出哪一种传抄解释更好。可对读[拆解示例第 6 例](argument-decomposition/references/worked-cases.md#6-同一证据支持哪一项比较)和[对应的批判](argument-criticism/references/examples.md#同一证据的两项比较)。各流程是对所引理论的操作化整理，参考链接供追溯，判断依据和材料范围以具体任务为准。

## 示例与检查

- [拆解示例](argument-decomposition/references/worked-cases.md)展示如何标出隐含前提、假设撤销和多条支持路线。
- [批判示例](argument-criticism/references/examples.md)展示如何核验反例、评估回应和判断问题的影响范围。
- [回归测试](argument-criticism/references/regression-cases.md)含 43 项题设和预期判断，第 28–43 项分别给出拆解与批判的核对点。

## 关于 AI 制作

这两个 skill 由 ChatGPT 辅助设计，并主要由 ChatGPT 制作。如果你介意使用 AI 制作的内容，可以选择不使用。

## 自用与免责

这套 skill 按现状提供。我不保证分析结果正确、完整或可靠。请自行核对原文、证据和推理，并自行承担使用和据此作出判断的风险。在适用法律允许的范围内，我不对因使用本项目或其输出而产生的损失承担责任。觉得这套做法不适合你，欢迎自己写一套。

## 更新计划

接下来计划更新并分享以下三个项目。发布时间未定。

- **完整论证创作工作流**（`complete-argument-creation`）将问题拆解、论证链接、论证拆解和论证批判串起来。它从指定问题和结论出发构造论证，并根据检验结果修订。
- **问题拆解**（`problem-decomposition`）澄清问题的范围、关键术语和回答条件，识别会改变答案或证据要求的子问题。
- **论证链接**（`argument-linking`）为指定结论构造论证，寻找支持该结论的理由，并保留结论原有的强度。

## 许可证

本项目采用 [PolyForm Strict License 1.0.0](LICENSE)。许可证允许个人学习等非商业用途，未授予商用、修改或重新分发的许可。完整条款以英文许可证为准。GitHub 站内的查看和 fork 权限适用 [GitHub 服务条款](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users)。

Copyright © 2026 mangguoMC

## English

### Argument Decomposition and Argument Criticism

I originally made these two Codex skills for my own use. I’m sharing them for personal study and noncommercial research.

### Choose a skill

Both skills are part of the argument analysis collection.

| Task | Skill | Typical question |
| --- | --- | --- |
| Reconstruction | [Argument Decomposition](argument-decomposition/SKILL.md) · v1.2.1 | What are the premises, the intermediate conclusions, and the gaps? |
| Evaluation | [Argument Criticism](argument-criticism/SKILL.md) · v1.3.1 | How well do the reasons support the conclusion? Does another route survive a failed inference? |

Choose Decomposition to reconstruct a text. For an assessment, start with Criticism. It performs or verifies the reconstruction first. Both default to level 2. Use level 1 for the main structure or level 3 for close inspection of disputed steps.

### Install and use

Place `argument-decomposition/` and `argument-criticism/` side by side in the same [Codex skills directory](https://learn.chatgpt.com/docs/build-skills). Keep each folder’s `SKILL.md`, `agents/` and `references/` together. Decomposition works independently. Criticism v1.3.1 uses Decomposition v1.2.1.

> Use $argument-decomposition to show the premises, reasoning, and conclusion of the argument about commuting time. Append a plain-language paragraph reconstructing the argument.

> Use $argument-criticism to assess the argument. Examine each line of support separately.

Decomposition covers one complete argument by one speaker at a time. The report shows the objective, relevant definitions, numbered premises, inferences, and assessment of support. It ends with an additional standalone paragraph that restates the argument in plain language without numbers, technical labels, or commentary. Criticism first completes or verifies the full decomposition and checks each objection against the scope and strength of the original claim.

For non-deductive arguments, [reconstruct each step](argument-decomposition/references/non-deductive.md), [assess how the evidence bears on the claim](argument-criticism/references/assessment.md#非演绎推理) and [apply the relevant criteria](argument-criticism/references/non-deductive.md). Check [defeaters and special semantics](argument-criticism/references/defeat-and-semantics.md) when relevant. The two stages share the same conclusion numbers.

See the [reconstruction examples](argument-decomposition/references/worked-cases.md), [worked assessments](argument-criticism/references/examples.md), or [43 regression cases](argument-criticism/references/regression-cases.md). The reference files are in Chinese.

### AI involvement

ChatGPT assisted with the design and did most of the work of creating these skills. If you prefer not to use AI-produced material, feel free to skip them.

### Personal use and disclaimer

These skills are provided as is. I make no guarantees about the accuracy, completeness, or reliability of their results. Verify the source text, evidence, and reasoning for yourself. You use the skills and act on their results at your own risk. To the extent permitted by applicable law, I accept no liability for losses arising from use of this project or its output. If this approach doesn’t suit you, feel free to build your own.

### License

This project uses the [PolyForm Strict License 1.0.0](LICENSE). The license permits noncommercial uses such as personal study and grants no permission for commercial use, modification, or redistribution. See the license for the full terms. Viewing and forking on GitHub are governed by the [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users).

### Roadmap

I plan to update and share the following. There is no release date yet.

- **Complete Argument Creation workflow** (`complete-argument-creation`) brings problem decomposition, argument linking, argument decomposition, and argument criticism into one workflow. It builds an argument from a specified question and conclusion, then revises it based on the review.
- **Problem Decomposition** (`problem-decomposition`) clarifies a question’s scope, key terms, and conditions for answering it. It identifies subquestions that could change the answer or the evidence required.
- **Argument Linking** (`argument-linking`) builds an argument for a specified conclusion. It seeks reasons that support the conclusion while preserving its original strength.
