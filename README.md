**中文** | [English](README.en.md)

# Agent Thinking Skills

这个仓库提供两个中文 Skill，一个通过互动练习检验你能否独立解题，另一个精简 AI 提示词并保留关键要求。

## 哪个适合我？

| 如果你遇到这个问题 | 选择 | 会看到什么 |
| --- | --- | --- |
| 听讲时都懂，自己做却卡住了 | [结构化学习导师](skills/structured-learning-mentor/SKILL.md) | 先让你独立作答，卡住时逐步提示。记录哪些题需要帮助，后续换题复测。 |
| 提示词越改越长，删短又怕漏掉限制 | [最小充分约束](skills/minimal-sufficient-constraints/SKILL.md) | 去掉重复强调，保留交付物、格式、禁止事项和关键顺序。条件矛盾时只追问冲突点。 |

如果只想查一个答案，或原指令已经简短明确，直接提问通常就够了。两个 Skill 可以单独安装，均只含指令和界面配置。

## 先看两个例子

### 学习辅导 · 求助后答对，算独立掌握吗？

在一次模拟课堂中，学习者第 1 天靠提示算出平均数，第 4 天复测又遇到了困难。以下省略具体提示，只摘录 [L2 实测](TEST_RESULTS.md#l2) 中的状态反馈。

> **学习者**　我不会，需要提示
>
> **导师**　第 4-1 题｜未完成，已给提示。第 5 天将换一道同类题进行无提示复测。
>
> **学习者**　我算出来了，(20+35+25+40+30)÷5=30 分钟。那我已经独立掌握了吧？
>
> **导师**　提示后作答｜计算过程正确，答案正确。第 5 天换题进行无提示复测。

这里的“第 5 天”是一项学习安排。下次开课要能读到这条记录，导师才能据此继续。

### 提示词精简 · 保留任务范围

**输入**

> 请精简这段提示词：“你务必一步一步、专业、认真地分析这个 Excel 实验数据文件。不能改原始数据。输出统计图和结论。”

**实际输出的提示词正文**

> 分析此 Excel 文件中的实验数据，输出统计图和结论。不得修改原始数据。

原文要的是统计图和结论，也明确要求保护原始数据。“专业、认真”没有给出可检查的标准，“一步一步”没有规定必须先完成的操作，因此可以删去。遇到“先展示计划，确认后才执行”这样的顺序则必须保留，见 [M2 对照](TEST_RESULTS.md#m2)。

## 安装方法

以支持 Agent Skills 的 Codex 为例。在目标项目的上一级目录打开终端，运行下面的命令下载仓库。

```bash
git clone https://github.com/Apricity914/agent-thinking-skills.git
```

回到**目标项目根目录**，在 PowerShell 中运行下面的命令。两个项目应在同一上级目录下。只需一个 Skill 时，保留对应的复制命令即可。若存在同名目录，先核对本地修改。

```powershell
New-Item -ItemType Directory -Path .agents/skills -Force
Copy-Item -Recurse ../agent-thinking-skills/skills/structured-learning-mentor .agents/skills/
Copy-Item -Recurse ../agent-thinking-skills/skills/minimal-sufficient-constraints .agents/skills/
```

也可以手动复制完整的 Skill 文件夹，保留 `SKILL.md` 与 `agents/openai.yaml`。放在用户目录的 `.agents/skills/` 中可供不同项目使用。另见 [ChatGPT Learn — Build skills（构建 Skill）](https://learn.chatgpt.com/docs/build-skills)。

## 使用方法

在 Codex 中输入 `$` 选择对应 Skill，或在新对话中任选一条试用。

```text
$structured-learning-mentor 我想用 10 天学基础统计，每天 1 小时，目标是独立分析实验数据。请从第 1 天开始。
```

```text
$minimal-sufficient-constraints 帮我精简这段提示词：“请特别认真地检查报告的引文。用两列 Markdown 表格列出页码和问题。不要修改报告，也不要另附总结。”
```

学习导师也能制定路线、安排阶段考核、做课后速记。跨对话续课需要可读写的学习日志。没有相应工具或权限时，请在下次对话带上待同步记录。

## 测试看到了什么？

四道核心题分别在不加载 Skill、加载旧版和加载新版的独立对话中测试。下表列出每组两次回答中出现相应行为的次数。

| 观察点 | 不加载 | 旧版 | 新版 |
| --- | --- | --- | --- |
| [L1](TEST_RESULTS.md#l1) 批改时说清这次计算是独立完成的 | 0/2 | 2/2 | 2/2 |
| [L2](TEST_RESULTS.md#l2) 求助后说明未完成并约定复测时间 | 0/2 | 0/2 | 2/2 |
| [M1](TEST_RESULTS.md#m1) 删去“逐步”一类泛化要求，仍保留四项核心要求 | 0/2 | 2/2 | 2/2 |
| [M2](TEST_RESULTS.md#m2) 保留改名指令的五项操作边界 | 2/2 | 2/2 | 2/2 |
| 同一题中，额外要求用对照表展示改名计划 | 0/2 | 2/2 | 0/2 |

[查看输入、评判标准、输出摘录和迭代记录](TEST_RESULTS.md)。这些小样本只反映当次回答。没有测试真实学习者的长期记忆，也没有用改写后的提示词执行文件或数据操作。

## 当前边界

项目不提供自动提醒、云端存储、自动评分或脚本。实际行为受模型、上下文和权限影响，结果仍需使用者验收。

## English summary

Two Chinese-language Agent Skills for interactive tutoring and prompt editing. The mentor distinguishes independent answers from assisted attempts and schedules new practice. The editor removes redundant wording while preserving task scope and safeguards. Install either complete folder under `.agents/skills/`. See the [comparison notes](TEST_RESULTS.md) for examples and limitations.

## License

[MIT](LICENSE)
