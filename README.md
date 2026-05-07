# daily-session-report

A Claude Code skill that turns local session transcripts (`~/.claude/projects/**/*.jsonl`) into a traceable daily work report.

The skill is split into a deterministic Python stage and an LLM synthesis stage:

```text
Raw JSONL transcript
  → Python parser (scripts/build_report_context.py)
  → Compact evidence JSON (tools, files, commands, prompts, segments)
  → LLM Session Cards (8 fields)
  → LLM Daily Report (10 sections)
```

Python is responsible for parsing, noise filtering, and evidence extraction. The LLM is only responsible for naming episodes, gap analysis, and rule crystallization.

## Why this layout

The schema is designed so a daily report functions as a cognitive instrument, not a fill-in form:

- **Intent vs Reality is first-class.** Every Session Card and the Daily Report surface gaps between what was attempted and what actually happened.
- **Single-loop and double-loop are separated.** Action-level improvements (`下次怎么做`) live apart from belief-level shifts (`想法被推翻的`).
- **Episodic recall and semantic crystallization are both kept.** `今日一句话` is the time-ordered narrative; `今天学到的` is the detached rule. The first feeds the second; do not collapse them.

## Project layout

```text
.
├── SKILL.md                          # Skill spec; the source of truth
├── references/
│   └── report-prompts.md             # Output contract followed by the LLM
└── scripts/
    ├── build_report_context.py       # JSONL parser → compact JSON context
    └── test_build_report_context.py  # Unit tests
```

## Quick start

Build a context JSON for a given local date:

```bash
python3 scripts/build_report_context.py --date 2026-05-07 --pretty --out /tmp/claude-report-context.json
```

Build a context JSON for selected sessions:

```bash
python3 scripts/build_report_context.py --session f66e2252 --session 55e3ff9b --pretty --out /tmp/claude-report-context.json
```

Then feed the resulting JSON to Claude (or invoke this skill from Claude Code) and follow `references/report-prompts.md` to produce the final two-part output:

```text
Session Cards
Daily Report
```

## CLI flags

```text
--date YYYY-MM-DD          filter by local date
--session PREFIX           session id or prefix; repeatable
--projects-root PATH       default ~/.claude/projects
--include-subagents        include subagent transcripts as evidence
--timezone-offset +08:00   local-date offset for --date
--limit N                  cap session count after filtering
--out PATH                 output JSON path
--pretty                   pretty-print JSON
```

Run `python3 scripts/build_report_context.py --help` for the canonical list.

## Schemas

**Session Card** — 8 required fields, in order:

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

**Daily Report** — 10 required sections, in order:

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

Field-level constraints, evidence rules, and audience modes (`self` / `team` / `manager` / `mixed`) are defined in `SKILL.md`. The output contract that the LLM must match line-for-line is in `references/report-prompts.md`.

## Tests

```bash
cd scripts
python3 -m unittest test_build_report_context.py
```

## Requirements

- Python 3.7+
- Local Claude Code transcripts under `~/.claude/projects/`
