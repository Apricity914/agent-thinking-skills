# Agent Thinking Skills

A small collection of instruction-only agent skills for better learning and better AI collaboration.

## 解决什么问题

AI 可以给出答案，却不一定能让学习者独立掌握知识；过长或过短的提示词也可能降低任务质量。本项目提供两个可复用的工作流程，帮助使用者进行持续互动式学习，以及以可检验的目标和必要约束委托 AI 任务。

## 主要功能

| Skill | 用途 |
| --- | --- |
| [structured-learning-mentor](skills/structured-learning-mentor/SKILL.md) | 制定学习路线、分阶段互动教学、安排练习与考核、维护项目级学习日志及每日总结。 |
| [minimal-sufficient-constraints](skills/minimal-sufficient-constraints/SKILL.md) | 编写、精简和审查提示词、项目规范与 Skill；明确背景、目标、边界和验收条件，并通过输出反馈迭代。 |

两个 Skill 均仅包含指令与 UI 元数据，不依赖项目内的脚本、API 密钥或额外运行时。

## 安装方法

下载或克隆本仓库。对于支持 Agent Skills 的 Codex 环境，将所需的完整 Skill 文件夹复制到目标项目的 `.agents/skills/`，或复制到用户目录的 `.agents/skills/` 以供不同项目使用。每个 Skill 应保留其 `SKILL.md` 与 `agents/openai.yaml`。

例如，在目标项目根目录使用 PowerShell（将示例中的相对源路径替换为已下载仓库的实际位置）：

```powershell
New-Item -ItemType Directory -Path .agents/skills -Force
Copy-Item -Recurse ../agent-thinking-skills/skills/structured-learning-mentor .agents/skills/
Copy-Item -Recurse ../agent-thinking-skills/skills/minimal-sufficient-constraints .agents/skills/
```

其他环境使用其支持的 Skill 安装与加载方式。参见 [Agent Skills 官方文档](https://learn.chatgpt.com/docs/build-skills)。

## 使用方法

在支持 Skill 显式调用的环境中，选择相应 Skill，或在 Codex 对话中使用：

```
$structured-learning-mentor 我想用10天学习基础统计学，每天1小时。
$minimal-sufficient-constraints 帮我精简这段提示词，但保留所有关键约束。
```

## 输入输出示例

### 结构化学习导师

**输入**

> 我从零开始学习统计学，计划10天、每天1小时，希望独立分析实验数据。从第1天开始。

**预期输出行为**

- 简短评估基础，给出可调整的10天路线。
- 公布第1天课纲，并从第一小节开始互动教学。
- 等待学习者作答，逐步提供提示和反馈，而不是一次性提供答案。
- 在实际结束课程后总结、预告下一天，并在具备相应工具和权限时维护独立学习日志。

### 最小充分约束

**输入**

> 你务必一步一步、专业、认真地分析这个 Excel 实验数据文件。不能改原始数据。输出统计图和结论。

**示例输出**

> 分析所提供的 Excel 实验数据，保留原始文件不变。输出统计表、图表及结论，说明关键指标的计算方式、异常数据处理和结论适用条件，使结果可复核。根据数据特点自主选择合理的分析方法。

优化保留了禁止修改原始数据的要求，并加入可验证的输出标准；非必要的固定操作顺序及重复强调被移除。实测前不声称输出效果已得到证明。

## 当前边界

- Skill 是 AI 行为指南，不保证每个模型的输出完全一致。
- 不自动提供云端学习日志存储、实验数据、专业知识或外部服务权限；使用时取决于当前环境和用户授权。
- 不包含自动评分系统、自动化提示词基准测试或代码执行脚本。实际结果需要使用者验收。
- 当前以独立 Skill 文件夹形式分发，尚未打包成插件。

## English summary

Two instruction-only Agent Skills: **Structured Learning Mentor** for interactive, project-based learning and **Minimal Sufficient Constraints** for concise, verifiable task instructions. Copy a complete skill folder to a supported Codex skills directory (for example, project-local `.agents/skills/`) or use an environment's supported skill installer. Invoke either skill with its name. No bundled scripts or credentials are required.

## License

[MIT](LICENSE)
