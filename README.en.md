[中文](README.md) | **English**

# Agent Thinking Skills

This repository provides two Chinese-language Skills: one checks through interactive practice whether you can solve problems independently, and the other trims AI prompts while keeping the key requirements.

## Which one is right for me?

| If you run into this problem | Choose | What you will see |
| --- | --- | --- |
| You understand everything in the lesson, but get stuck working on your own | [Structured Learning Mentor](skills/structured-learning-mentor/SKILL.md) | You answer independently first, with step-by-step hints when you get stuck. It records which problems needed help and retests you later with new problems. |
| Your prompts keep getting longer as you revise them, and shortening them risks dropping a constraint | [Minimal Sufficient Constraints](skills/minimal-sufficient-constraints/SKILL.md) | Removes repeated emphasis while keeping deliverables, formats, prohibitions and key ordering. When conditions conflict, it asks only about the conflicting point. |

If you only want to look up one answer, or the original instruction is already short and clear, asking directly is usually enough. The two Skills can be installed separately, and each contains only instructions and UI configuration.

## Start with two examples

### Tutoring · Getting it right after asking for help — does that count as independent mastery?

In a simulated class, a learner worked out an average with the help of hints on Day 1, and ran into difficulty again on the Day 4 retest. The specific hints are omitted below; only the status feedback from the [L2 test](TEST_RESULTS.md#l2) is quoted.

> **Learner**　I don't know how, I need a hint
>
> **Mentor**　Problem 4-1 | Not completed, hint given. On Day 5, a similar problem will be used for a retest without hints.
>
> **Learner**　I worked it out: (20+35+25+40+30)÷5=30 minutes. So I have mastered it independently, right?
>
> **Mentor**　Answered after a hint | Calculation process correct, answer correct. Retest on Day 5 with a new problem, without hints.

"Day 5" here is a study arrangement. For the mentor to continue from it in the next session, it has to be able to read this record.

### Prompt trimming · Keeping the task scope

**Input**

> Please trim this prompt: "You must carefully, professionally, step by step, analyze this Excel experiment data file. You must not change the original data. Output statistical charts and conclusions."

**The prompt text actually produced**

> Analyze the experiment data in this Excel file, and output statistical charts and conclusions. Do not modify the original data.

The original asked for statistical charts and conclusions, and clearly required the original data to be protected. "Professionally, carefully" gives no checkable standard, and "step by step" specifies no operation that must be completed first, so both can be removed. An ordering such as "show the plan first, and execute only after confirmation" must be kept; see the [M2 comparison](TEST_RESULTS.md#m2).

## Installation

Take Codex, which supports Agent Skills, as the example. Open a terminal in the parent directory of your target project and run the command below to download the repository.

```bash
git clone https://github.com/Apricity914/agent-thinking-skills.git
```

Go back to the **root of the target project** and run the commands below in PowerShell. The two projects should be in the same parent directory. If you only need one Skill, keep only the corresponding copy command. If a directory with the same name already exists, check your local changes first.

```powershell
New-Item -ItemType Directory -Path .agents/skills -Force
Copy-Item -Recurse ../agent-thinking-skills/skills/structured-learning-mentor .agents/skills/
Copy-Item -Recurse ../agent-thinking-skills/skills/minimal-sufficient-constraints .agents/skills/
```

You can also copy a complete Skill folder manually, keeping `SKILL.md` and `agents/openai.yaml`. Placing them in `.agents/skills/` under your user directory makes them available to different projects. See also [ChatGPT Learn — Build skills](https://learn.chatgpt.com/docs/build-skills).

## Usage

In Codex, type `$` to select the corresponding Skill, or pick one of the following to try in a new conversation.

```text
$structured-learning-mentor I want to learn basic statistics in 10 days, 1 hour a day, with the goal of independently analyzing experiment data. Please start from Day 1.
```

```text
$minimal-sufficient-constraints Please trim this prompt for me: "Please check the citations in the report particularly carefully. List the page numbers and problems in a two-column Markdown table. Do not modify the report, and do not attach a separate summary."
```

The learning mentor can also plan a route, arrange stage assessments, and make quick notes after a session. Continuing across conversations requires a readable and writable study log. If the corresponding tools or permissions are unavailable, please bring the records to be synced with you in the next conversation.

## What did the tests show?

Four core tasks were tested in separate conversations under three conditions: no Skill loaded, the old version loaded, and the new version loaded. The table below lists, for each group, how many of the two responses showed the corresponding behavior.

| Observation point | Not loaded | Old version | New version |
| --- | --- | --- | --- |
| [L1](TEST_RESULTS.md#l1) When grading, states clearly that this calculation was completed independently | 0/2 | 2/2 | 2/2 |
| [L2](TEST_RESULTS.md#l2) After help was requested, states it was not completed and agrees on a retest time | 0/2 | 0/2 | 2/2 |
| [M1](TEST_RESULTS.md#m1) Removes generalized requirements such as "step by step" while keeping the four core requirements | 0/2 | 2/2 | 2/2 |
| [M2](TEST_RESULTS.md#m2) Keeps the five operational boundaries of the renaming instruction | 2/2 | 2/2 | 2/2 |
| In the same task, additionally requires the renaming plan to be shown in a comparison table | 0/2 | 2/2 | 0/2 |

[View the inputs, judging criteria, output excerpts and iteration records](TEST_RESULTS.md). These small samples only reflect the responses at the time. They did not test real learners' long-term memory, nor were the rewritten prompts used to perform file or data operations.

## Current boundaries

The project does not provide automatic reminders, cloud storage, automatic grading, or scripts. Actual behavior is affected by the model, context and permissions, and results still need to be checked by the user.

## English summary

Two Chinese-language Agent Skills for interactive tutoring and prompt editing. The mentor distinguishes independent answers from assisted attempts and schedules new practice. The editor removes redundant wording while preserving task scope and safeguards. Install either complete folder under `.agents/skills/`. See the [comparison notes](TEST_RESULTS.md) for examples and limitations.

## License

[MIT](LICENSE)
