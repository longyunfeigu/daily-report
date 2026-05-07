---
name: daily-session-report
description: Use when the user wants a Claude Code session daily report, session card, work recap, AI coding activity summary, or traceable summary from local Claude Code JSONL transcripts under ~/.claude/projects.
---

<!--
Schema influences:
- US Army AAR (Intent / Reality / Gap / Adapt)
- Argyris double-loop learning (single-loop action vs double-loop assumption)
- Episodic→semantic memory consolidation (rules over titles, abstraction over recap)
These are scaffolding for the schema, not vocabulary to quote in output.
-->

# Daily Session Report

Generate traceable Claude Code work reports from local session transcripts. Treat the skill as an operator guide: run the bundled Python script for deterministic parsing/evidence, then use the LLM only for semantic naming, gap analysis, and rule crystallization.

The schema is designed so a daily report functions as a cognitive instrument, not a fill-in form. Three design commitments:

1. **Intent vs Reality is first-class.** Every session card and the daily report itself surface gaps between what was attempted and what actually happened.
2. **Single-loop and double-loop are separated.** Action-level improvements (do X next time) live apart from belief-level shifts (the assumption Y is wrong). Counterfactuals (what almost happened) get their own slot to fight survivorship bias.
3. **Episodic recall and semantic crystallization are both kept.** `今日一句话` is the time-ordered narrative snapshot for fast recall; `今天学到的` is the detached rule for next time. The first feeds the second; do not collapse them.

## Core Pipeline

```text
Raw JSONL transcript
  -> Python Session Parser
  -> Python Evidence Extractor
  -> Python candidate event stream
  -> LLM Session Cards (8 fields)
  -> LLM Daily Report (10 sections)
```

Do not feed full transcripts to the LLM unless the user explicitly asks. Use the compact JSON context created by `scripts/build_report_context.py`.

## Quick Start

From this skill directory:

```bash
python3 scripts/build_report_context.py --date YYYY-MM-DD --pretty --out /tmp/claude-report-context.json
```

For selected sessions:

```bash
python3 scripts/build_report_context.py --session f66e2252 --session 55e3ff9b --pretty --out /tmp/claude-report-context.json
```

Then read the generated JSON and write:

1. One Session Card per top-level session.
2. One Daily Report synthesized from those Session Cards.

Before writing the final answer, read `references/report-prompts.md` and follow its output contract exactly.

Final output must have exactly these two top-level parts:

```text
Session Cards
Daily Report
```

Do not replace the Daily Report with a free-form overview, reflection, table-only summary, or timeline-only summary. Tables are allowed only inside the required sections.

## Required Session Card Schema

Every Session Card must include these fields in this order:

```text
原本想做什么
主要过程
产出
关键决策
差距
走过的弯路
证据
沉淀
  - 下次怎么做
  - 想法被推翻的
```

These eight fields cover three different cognitive functions on purpose:

- **过程** narrates how thinking moved (调研路径、grep 序列、推理拐点)
- **产出** lists what artifacts were created (改了什么文件、给了什么结论)
- **决策** crystallizes why a choice was made (X vs Y 的判断依据)

Do not collapse them into a single narrative; each carries information the others cannot.

Field-level constraints:

- **原本想做什么**: anchor to `user_prompts`; describe the start-of-session goal, not the eventual outcome. Quote a short fragment when it sharpens meaning.
- **主要过程**: bullet or short-paragraph form. Each step ties to tool calls, files read, commands, or web searches. Show the trail, not just the destination.
- **产出**: enumerate concrete deliverables—modified files (with paths), generated tables/snippets, conclusions stated in the conversation. If nothing was produced, write `无产出工件`.
- **关键决策**: each entry framed as "在 X 和 Y 之间为何选 X"; bind to evidence (file, command, web source, benchmark). A choice without a visible alternative is an action, not a decision—belongs to 主要过程.
- **差距**: state intent-vs-reality deviation plainly; if matched, write `无显著偏离`. Do not invent gaps. Unfinished work is a gap (timing or scope reason).
- **走过的弯路**: identify abandoned paths, reverted edits, killed branches, mid-flight reversals; if none, write `今天没走值得记的弯路`.
- **证据**: tool counts (e.g. `Bash×35, Read×23, Edit×16, WebSearch×5`), important files, key commands; if no edits, write `无本地文件修改证据`.
- **沉淀**: split `下次怎么做`（action to repeat/change）and `想法被推翻的`（assumption overturned）; if neither applies, write `今天没什么值得记的`.

If any field lacks evidence, use the explicit "no evidence" phrase from `references/report-prompts.md` instead of inventing content.

## Required Daily Report Schema

Every Daily Report must include these sections in this order:

```text
时间范围 / Audience
今日一句话
今天学到的
进展与差距
关键决策
想法被推翻的
走过的弯路
验证结果
风险与阻塞
明日计划
Session 附录
```

Section-level constraints:

- **今日一句话**: 2-4 sentences of plain-language recap. Audience: **a colleague who was NOT in your head today**. They should know in 5 seconds roughly what you did, without parsing code or paths. Hard limits:
  - Total length ≤ 150 Chinese characters; each sentence ≤ 50 characters.
  - **No code symbols**: 类名、函数名、私有方法 (`._execute`)、修饰器 (`@start`)、文件后缀 (`.py`).
  - **No precise timestamps**: 用"上午/下午/晚上"，不写 `10:05`、`14:23`.
  - **No file paths or note IDs**: 不写 `S05B-Agent身份`、`~/.claude/projects/`、绝对路径.
  - **No insider jargon verbs**: 避免"顺手摸了 X 为 Y 攒证据"这类只有自己懂的表达.
  - Concrete product/topic nouns are fine and encouraged (CrewAI、Agent、向量库). Detail belongs to 主要过程/产出/证据—not here.
  - Example shape: "上午到下午精读 X 源码、搞清 Y 机制；穿插期间帮老板设计了 Z 方案，并调研了 W 的方法论。"
  - If the day is single-themed, one sentence is fine. Do not pad to fill 4 sentences.
- **今天学到的**: one rule that survives after stripping today's specifics. **Must include an observable trigger condition** (e.g. "下次 SSE 卡顿时…"). Slogans fail this constraint. If no rule emerges, write `今天没学到能带走的`.
- **进展与差距**: per-session 原本想做什么 → 实际 → 差距原因; aggregate cross-session themes only when justified.
- **关键决策**: each formatted as "在 X 和 Y 之间为何选 X". Bare actions without alternatives are not decisions.
- **想法被推翻的**: each item lists 原本以为 / 推翻点 / 证据. Must reference a reversal in the transcript. If none, `今天没遇到想法被推翻的`.
- **走过的弯路**: aggregate session-level reversals; group into 差点合并 / 被否决 / 差点踩. If none, `今天没走值得记的弯路`.
- **验证结果**: bind to concrete evidence (tests run, commands succeeded). If absent, name the session and write `未发现明确验证证据`.
- **风险与阻塞**: per-line blocker + impact + earliest unblock signal.
- **明日计划**: each item "动作 → 验证：<可观察的成功条件>". No "看一下"/"了解一下".
- **Session 附录**: one line per session with tool counts and key artifacts.

## Evidence Rules

- Treat top-level sessions as the report mainline.
- Treat subagent transcripts as optional evidence only; include them only when the user asks or when debugging.
- Use file paths, commands, tool counts, web searches, token usage, and prompt excerpts from the JSON context as evidence.
- Use `assistant_segments` to infer conclusions and insights Claude produced during the session.
- Treat segment `signals` as mechanical hints only, not importance labels.
- Select or rewrite key points from `assistant_segments` yourself; do not assume Python has already decided what matters.
- Do not treat assistant text as proof of external facts or code completion; bind factual claims to file/command/tool evidence.
- Never claim tests passed, code was deployed, a bug was fixed, or a feature is complete unless evidence exists in the context.
- Clearly mark cross-date reports: selected session reports may span multiple real dates.

### Schema-specific guards

- **今天学到的**: must contain a concrete trigger condition; otherwise the rule is not crystallized.
- **想法被推翻的**: must point to a reversal point in `user_prompts`, `compact_events`, or `assistant_segments` (user correction, benchmark contradiction, rollback). No reversal → no claim.
- **走过的弯路**: extract from `git restore`/`git reset`/`git checkout --`/`git branch -D` commands, reverse-Edit pairs in tools, and user-side mid-flight reversals like 算了/不要/回滚. Without these signals, write the empty phrase, do not invent.
- **差距空允许**: an aligned session is normal; do not manufacture a gap to fill the slot.
- **决策门槛**: a choice qualifies as a decision only if an alternative was visible in the transcript. Otherwise it is just an action and belongs to `主要过程`.

## Audience Modes

Audience changes **which fields appear, how they're worded, and how long the report runs**—not just emphasis or density. Picking the wrong audience is a category error: a self-style reflection sent to a manager reads as self-doubt; a manager-style summary sent to teammates loses all reviewable detail.

### 字段保留矩阵

| 字段 | self | team | manager |
|---|---|---|---|
| 今日一句话 | 个人视角 | 团队视角 | 业务影响视角 |
| 今天学到的 | ✓ | 并入 Session 附录 | 砍 |
| 进展与差距 | ✓ | ✓ 重点 | ✓ 重点（业务化措辞）|
| 关键决策 | ✓ | ✓ 影响他人的 | ✓ 仅业务/资源相关 |
| 想法被推翻的 | ✓ | 改名"选型变更" | 砍（除非影响进度）|
| 走过的弯路 | ✓ | 简短一行 | 砍（除非耗显著时间）|
| 验证结果 | ✓ 详细 | ✓ | ✓ 高层化 |
| 风险与阻塞 | ✓ | ✓ 重点 | ✓ 重点 |
| 明日计划 | ✓ 带验证条件 | ✓ | ✓ |
| Session 附录 | ✓ 完整 | 去 grep 命令 | 砍或极简 |

`mixed`（默认）按 self 矩阵执行，但允许在范围内自动收缩：当天没有显著弯路时"走过的弯路"段可以一行带过。

### 风格规则

| 维度 | self | team | manager |
|---|---|---|---|
| 人称 | 我 | 我 / 我们 | 我们 / 无主语 |
| 技术密度 | 高（类名、命令、grep）| 中（模块名、产品概念）| 低（业务名词为主）|
| 心理活动 | 可以写 | 少写 | 不写 |
| 字数（中文）| 1500-2500 | 800-1500 | 400-800 |

### 硬规则

**team:**
- 保留：改了什么文件、验证了什么、卡在哪里、需要谁协作
- 禁止：写"原本以为"/"我有点担心"等心理活动；夸大成果
- 笔记编号 / 内部代号：仅在确认团队共享同一系统时保留

**manager:**
- 成果优先；技术细节压缩到不影响判断的最小集
- 只保留关键风险与下一步
- **不展示 token、工具调用次数、源码路径，除非用户明确要求**
- 不写"想法被推翻的"和"走过的弯路"——业务读者会读成自我否定

### 范例

**team 模式（今日一句话）：**
> "今天补充 CrewAI 结构化输出文档，确认 response_model 在 non-streaming 路径会走 InternalInstructor，存在绕开真实工具调用的风险。已修改 S04 和 S05B 两份文档。下一步补一个最小 demo 验证真实工具调用与 response_model 的边界。"

**manager 模式（今日一句话）：**
> "今天完成了 CrewAI 结构化输出机制的源码级验证，并沉淀到教学文档中。核心风险是结构化输出格式可靠不等于事实可靠，后续会补最小验证案例，避免团队在使用 Agent 工具时误判结果可信度。"

## Script Notes

`scripts/build_report_context.py` supports:

```text
--date YYYY-MM-DD
--session SESSION_PREFIX   repeatable
--projects-root PATH       default ~/.claude/projects
--include-subagents
--timezone-offset +08:00
--limit N
--out PATH
--pretty
```

Run `python3 scripts/build_report_context.py --help` for exact flags.
