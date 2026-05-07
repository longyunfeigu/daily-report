# daily-session-report

一个 Claude Code skill，把本地会话记录（`~/.claude/projects/**/*.jsonl`）整理成一份可追溯的每日工作报告。

整个 skill 分成两段：先用 Python 做确定性处理，再让 LLM 做语义合成。

```text
原始 JSONL 记录
  → Python 解析（scripts/build_report_context.py）
  → 压缩后的证据 JSON（工具调用、文件、命令、用户提问、助手段落）
  → LLM Session Card（8 个字段）
  → LLM Daily Report（10 个部分）
```

Python 负责解析、降噪、提取证据；LLM 只负责命名片段、做差距分析、把当天的经验沉淀成可复用的规则。

## 为什么是这种结构

这套 schema 是把每日报告当成"认知工具"来设计的，而不是一张待填写的表格。三个核心承诺：

- **意图 vs 现实是一等公民。** 每个 Session Card 和整份 Daily Report 都要明确给出"原本想做什么"和"实际发生了什么"之间的差距。
- **单环学习和双环学习分开。** 动作层的改进（`下次怎么做`）和信念层的改变（`想法被推翻的`）各占一栏，不混在一起。
- **情景记忆和语义沉淀同时保留。** `今日一句话` 是时间序的叙事快照，便于快速回忆；`今天学到的` 是脱离当天具体情境后仍然成立的规则。前者给后者喂料，不要合并。

## 目录结构

```text
.
├── SKILL.md                          # Skill 主规格，是事实源
├── references/
│   └── report-prompts.md             # LLM 输出契约
└── scripts/
    ├── build_report_context.py       # JSONL → 压缩 JSON 的解析器
    └── test_build_report_context.py  # 单元测试
```

## 快速开始

按本地日期生成上下文 JSON：

```bash
python3 scripts/build_report_context.py --date 2026-05-07 --pretty --out /tmp/claude-report-context.json
```

按 session id 前缀挑选会话：

```bash
python3 scripts/build_report_context.py --session f66e2252 --session 55e3ff9b --pretty --out /tmp/claude-report-context.json
```

之后把生成的 JSON 喂给 Claude（或在 Claude Code 里直接调用本 skill），按照 `references/report-prompts.md` 的契约输出两段内容：

```text
Session Cards
Daily Report
```

不要用自由发挥的总结、纯表格或纯时间线替代 Daily Report；缺少 `# Daily Report` 段的报告视为不完整。

## 命令行参数

```text
--date YYYY-MM-DD          按本地日期过滤
--session PREFIX           session id 或前缀，可重复
--projects-root PATH       默认 ~/.claude/projects
--include-subagents        把 subagent 记录也纳入证据
--timezone-offset +08:00   --date 的时区偏移
--limit N                  过滤后限制会话数量
--out PATH                 输出 JSON 路径
--pretty                   美化 JSON 输出
```

完整参数以 `python3 scripts/build_report_context.py --help` 为准。

## Schema

**Session Card** — 8 个必填字段，顺序固定：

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

**Daily Report** — 10 个必填部分，顺序固定：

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

每个字段的硬约束、证据规则、以及四种受众模式（`self` / `team` / `manager` / `mixed`）写在 `SKILL.md` 里。LLM 必须逐行对齐的输出契约写在 `references/report-prompts.md` 里。

## 几条关键证据规则

- 顶层会话作为报告主线，subagent 记录默认仅作辅助证据。
- 字段缺乏证据时，写明确的"未发现明确证据"句式，不要编造内容。
- 不能仅凭助手文本就声称测试通过、代码已部署、bug 已修复，必须有文件、命令或工具调用作为证据。
- "决策"必须有可见的备选项；没有备选项的选择只是动作，归到 `主要过程`。
- "走过的弯路"必须能从 `git restore` / `git reset` / 反向 Edit / 用户的"算了/回滚"等信号中找到证据，否则就写空句式。

## 运行测试

```bash
cd scripts
python3 -m unittest test_build_report_context.py
```

## 环境要求

- Python 3.7 及以上
- 本地存在 `~/.claude/projects/` 下的 Claude Code 会话记录
