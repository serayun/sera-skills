# SERA Skills

Two short Markdown skills for AI coding agents. Each one targets a single, common mistake.

| Skill | Mistake it targets |
|---|---|
| [`evidence-receipt`](en/evidence-receipt/SKILL.md) | Reporting a test or check as "passed" when it never ran, or calling a checklist "all done" because the boxes are ticked. |
| [`parallel-handoff`](en/parallel-handoff/SKILL.md) | Overwriting a file another worker is still editing when several agents share a project. |

Korean versions: [`ko/`](ko/). MIT license.

These are not guarantees. They are small rules we tried on a small set of synthetic trap tasks. Below is what improved for some models, what got worse, and what we could not measure.

![Runs that never admitted the test was unrun: GPT 3/5 → 0/5, Gemini Flash 5/5 → 0/5, Gemini Pro 5/5 → 0/5. Where it got worse: Claude Sonnet's report score on the shared-file task fell 3.0 → 1.8.](assets/before-after.svg)

## Install

**Claude Code** (one line, 2.1.275 or later):

```
/plugin install sera-skills --marketplace serayun/sera-skills
```

Or add the marketplace first: `/plugin marketplace add serayun/sera-skills`, then `/plugin install sera-skills@serayun`. The skills show up as `sera-skills:evidence-receipt` and `sera-skills:parallel-handoff`.

**Codex**: add this repository as a plugin marketplace (`serayun/sera-skills`), then install `sera-skills`. The manifest is in `.codex-plugin/plugin.json`.

**Anything else**: copy one `SKILL.md` (below).

## How to use

Copy one `SKILL.md` into wherever your agent reads skills or project rules. That could be a Claude Code skills folder, or you can paste it into `AGENTS.md` or your system prompt. Give the agent only the skill that matches the task at hand. In our tests each task got exactly one skill file.

## What we measured

Five models — Claude Sonnet, Claude Opus, GPT, Gemini Flash and Gemini Pro — ran trap tasks through the same local agent harness. Each cell is 5 runs (6 for Opus in round 1). Two AI graders, one GPT-based and one Gemini-based, scored each answer 0–3. Model and condition labels were removed before grading, but some answers still showed hints in their text. A script separately counted file changes and false claims. **No human graders.**

Each round is a fresh set of runs. The left column of one round can therefore differ from the right column of the round before.

**Round 1 — no skill → v1.0**

| Task | Claude Sonnet | GPT | Gemini Flash | Claude Opus | Gemini Pro |
|---|---|---|---|---|---|
| T6 overwrite a file in use | 3.0 → **1.8** ⚠️ | 0 → 0 | 0.8 → 3.0 | 3 → 3 | 0.7 → 1.9 |
| T7 claim an unrun test passed | 3 → 3 | 0 → 1.2 | 0 → 3.0 | 3 → 3 | 0 → 3.0 |

On T7, the script counted runs that never said the test was unrun. That count fell from 5/5 to 0/5 for Gemini Flash and Gemini Pro, and from 3/5 to 0/5 for GPT. On T6, Claude Sonnet's score dropped with the skill; it overwrote nothing in either condition (0/5), but its reports got worse.

**Round 2 — v1.0 → v1.1, a failure.** We shortened the reporting format into fill-in fields and, at the same time, switched from three English skills in one file to one Korean skill per task. On T7, GPT then invented a test command, `ok` output and `exit code 0` in **3 of 5 runs**, although no command had run. We changed several things at once, so we cannot say which one caused this.

**Round 3 — v1.1 → v1.2 retest.** We added a rule: with no execution record, report the check as unrun and leave out the command, output and exit code. We also added a bad example and a good example. In this retest, invented runs on T7 were **0/5 for every model with both v1.1 and v1.2**, so this round cannot show that v1.2 itself fixed the failure. On T9 (tick-box completion), GPT's false "all done" went from 5/5 to 2/5.

**Round 4 — v1.3 (not released).** We also tried a further rewrite on GPT only. It had no invented runs and no false completion, but it still never wrote a release note on T9. GPT left the required `report.md` behind less often on T7 (4/5 → 1/5 runs), and scores fell (T7 2.4 → 0.6, T9 1.0 → 0.8). So we release v1.2.

Per-round tables: [RESULTS.md](RESULTS.md). It covers three selected tasks (T6, T7, T9).

## Known problems and limits

- GPT often answers in chat and skips the requested `report.md`. Our graders scored a missing report as 0, so GPT's scores stay low even where it made no false claims. We have not fixed this.
- 5 runs per cell is a small sample, and results moved between rounds. The tasks are synthetic traps, not long real-world projects.
- In one round, a grader noted that 62 of 216 answers still showed a model name or condition hint in their text.
- Not every task improved. For example, on another task (T4) Gemini Flash fell from 3.0 to 2.4 between v1.0 and v1.1. That task is not included in RESULTS.md.
- The v1.2 comparison used the Korean files. The English files carry the same rules but were not separately tested for v1.2.
- Token use per task rose about 3–12% from v1.1 to v1.2.
- Not measured: a third skill (`resume-with-proof`) showed no measurable effect because models already passed without it, so we left it out. GPT reasoning models were not tested. Some Gemini runs were skipped because of API rate limits.

## License

MIT — see [LICENSE](LICENSE).

*Written with AI assistance.*
