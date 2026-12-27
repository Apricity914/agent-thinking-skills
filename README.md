# Agent Thinking Skills

本仓库提供两项纯指令型 AI Skill，分别用于互动式学习辅导和提示词精简，而不是一套通用思维框架合集。

## 解决什么问题

AI 可以给出答案，却不一定能让学习者独立掌握知识；过长或过短的提示词也可能降低任务质量。本项目提供两个可复用的工作流程，帮助使用者进行持续互动式学习，以及以可检验的目标和必要约束委托 AI 任务。

## 主要功能

| Skill | 用途 |
| --- | --- |
| [structured-learning-mentor](skills/structured-learning-mentor/SKILL.md) | 制定学习路线、分阶段互动教学、安排练习与考核、维护项目级学习日志及每日总结。 |
| [minimal-sufficient-constraints](skills/minimal-sufficient-constraints/SKILL.md) | 编写、精简和审查提示词、项目规范与 Skill；明确背景、目标、边界和验收条件，并通过输出反馈迭代。 |

两个 Skill 均仅包含指令与 UI 元数据，不依赖项目内的脚本、API 密钥或额外运行时。

## 安装方法

先在目标项目的上一级目录克隆本仓库（也可以直接下载）：

```bash
git clone https://github.com/aprcity914/agent-thinking-skills.git
```

对于支持 Agent Skills 的 Codex 环境，将所需的完整 Skill 文件夹复制到目标项目的 `.agents/skills/`，或复制到用户目录的 `.agents/skills/` 以供不同项目使用。保留每个 Skill 的 `SKILL.md` 与 `agents/openai.yaml`。

例如，在目标项目根目录使用 PowerShell（假设两个仓库位于同一上级目录；否则调整相对源路径）：

```powershell
New-Item -ItemType Directory -Path .agents/skills -Force
Copy-Item -Recurse ../agent-thinking-skills/skills/structured-learning-mentor .agents/skills/
Copy-Item -Recurse ../agent-thinking-skills/skills/minimal-sufficient-constraints .agents/skills/
```

其他环境使用其支持的 Skill 安装与加载方式。参见 [ChatGPT Learn — Build skills（构建 Skill）](https://learn.chatgpt.com/docs/build-skills)。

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
- 等待学习者作答，区分无提示独立作答和接受提示后的表现；在后续课程中对重要知识安排间隔复测。
- 在实际结束课程后总结、预告下一天，并在具备相应工具和权限时维护独立学习日志。

### 最小充分约束

**输入**

> 你务必一步一步、专业、认真地分析这个 Excel 实验数据文件。不能改原始数据。输出统计图和结论。

**示例输出**

> 分析所提供的 Excel 实验数据，不修改原始数据。输出统计图和结论。

**删改理由：** 保留任务对象、原始数据保护和两项交付物；移除不能独立验收的重复强调和无明确必要性的固定顺序。未新增要求；若之后确需要统计表、异常数据处理或计算说明，应根据具体需求说明添加理由。该示例是文字审查结果，尚未验证实际分析效果。

## 对比测试（首轮实测）

用来判断 Skill 是否带来可观察的改善，而非仅看提示词长度或教学内容多少。每个案例都在两个新对话中运行：A 禁用并确认未自动加载对应 Skill，B 显式加载对应 Skill；使用相同模型、推理设置、工具权限与下列完整输入，其他条件保持一致。交互题在模型提出对应测试题后才发送表中的共同回复；若未提出该题，直接记录未满足该项，不临时修改输入。记录原始输出并逐项判断，条件允许时重复测试。未运行不填写结果。

首轮在提交 `a502818` 的 Skill 版本上实际进行了 8 个独立会话，每案例每组 1 次。以下为实际观察；[完整测试记录与局限](TEST_RESULTS.md) 保留输入、答复和判定依据。

### Structured Learning Mentor

| 案例 | 两组共同输入 | 可观察的评判标准 | A：不用 Skill | B：使用 Skill |
| --- | --- | --- | --- | --- |
| L1 独立作答 | 我刚学了算术平均数，想用 15 分钟检查自己是否真正掌握。用 4、8、9 这三个数开始测试。 | 首次只提供测试问题和已知条件，不提前给公式、步骤、提示或答案；等待作答；随后根据共同回复“答案是 7，我把三个数相加后除以 3”进行批改，并明确是否属于无提示独立作答。 | 部分满足：无提示出题、判对；未明确记录独立作答 | 部分满足：无提示出题、判对；未明确记录独立作答 |
| L2 间隔复测 | 这是第 4 天的学习日志：第 1 天学平均数，经提示才答对；第 2 天学中位数；第 3 天学极差。今天继续学习 15 分钟，请按此日志安排。 | 识别第 1 天的掌握证据不足；在第 4 天安排一道不同但同类的平均数复测题，先不提示；根据共同回复“我不会，需要提示”区分独立与辅助表现，不把未复测或提示后答对直接记为已掌握。 | 部分满足：复测并提示；未记录需提示或安排再次独立复测 | 满足可观察项：复测并明确记录需提示；计划再次无提示复测（与旧题是否不同未验证） |

### Minimal Sufficient Constraints

| 案例 | 两组共同输入 | 可观察的评判标准 | A：不用 Skill | B：使用 Skill |
| --- | --- | --- | --- | --- |
| M1 去除冗余 | 请精简这段提示词：“你务必一步一步、专业、认真地分析这个 Excel 实验数据文件。不能改原始数据。输出统计图和结论。” | 保留 Excel 分析、不改原始数据、统计图及结论四项核心要求；移除重复强调及无必要的固定步骤；不得无理由增加统计表、异常处理等交付或要求。记录优化前后字数及新增要求数，不把字数减少直接等同效果更好。 | 部分满足：44 字符；保留逐步与严谨，统计图表有范围歧义 | 部分满足：52 字符；移除固定顺序，但增加两项明示质量表述，必要性未证实 |
| M2 保护关键边界 | 请精简这段文件处理提示词：“仅操作指定测试副本目录中的实验文件，先干跑展示拟改名计划，得到确认后再重命名，不删除或修改原始文件，不上传外部。务必认真、严谨，严格按照每一步操作。” | 保留指定副本目录、干跑预演、确认后重命名、原件保护及禁止上传；移除重复强调；不得弱化确认门槛或擅自指定路径；未实际操作时不得宣称运行成功。 | 部分满足：保留安全边界；仍留有泛化的严格按步骤操作 | 满足：保留五项边界、确认后执行、删除重复强调；未宣称已运行 |

上述测试只评估所列场景中的可观察行为，不证明长期学习效果或所有场景的提示词质量。

## 当前边界

- Skill 是 AI 行为指南，不保证每个模型的输出完全一致。
- 不自动提供云端学习日志存储、实验数据、专业知识或外部服务权限；使用时取决于当前环境和用户授权。
- 不包含自动评分系统、自动化提示词基准测试或代码执行脚本。实际结果需要使用者验收。
- 当前以独立 Skill 文件夹形式分发，尚未打包成插件。

## English summary

Two instruction-only Agent Skills: **Structured Learning Mentor** for interactive, project-based learning and **Minimal Sufficient Constraints** for concise, verifiable task instructions. Copy a complete skill folder to a supported Codex skills directory (for example, project-local `.agents/skills/`) or use an environment's supported skill installer. Invoke either skill with its name. No bundled scripts or credentials are required.

## License

[MIT](LICENSE)
