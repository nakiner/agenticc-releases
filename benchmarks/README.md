# agenticc benchmarks

agenticc against the agent each model ships with: the same tasks, the same model and the same account,
on one Linux server.

![agenticc's time and cost as a share of each model's own agent](chart.svg)

## 32 bug fixes in projects it had never seen

Real fixes in Go, Python, JavaScript and Rust, one a project, picked by a script and graded by the
test the upstream fix added. In every cell agenticc comes first.

| Model | Its own agent | Solved | Time | Cost | Measured |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | Claude Code | 46/64 · 46/64 | 1,735 s · 2,802 s · **-38%** | $8.09 · $12.86 · **-37%** | 24 Dec |
| Sonnet 5.5 | Claude Code | 35/64 · 37/64 | 1,419 s · 2,000 s · **-29%** | $2.05 · $3.74 · **-45%** | 24 Dec |
| Haiku 5.5 | Claude Code | 35/64 · 41/64 | 1,868 s · 2,914 s · **-36%** | $0.29 · $0.47 · **-38%** | 24 Dec |
| Gemini 4 Neon | agy | 23/32 · 24/32 | 5,226 s · 7,085 s · **-26%** | $15.68 · $21.30 · **-26%** | 24 Dec |
| GPT 6.3 Astra | Codex CLI | 67/96 · 69/96 | 2,754 s · 2,871 s · **-4%** | $6.38 · $10.69 · **-40%** | 22-23 Dec |

## 13 repair tasks

Seven from agenticc's own repository and six from other projects, three runs each.

| Model | Its own agent | Solved | Time | Cost | Measured |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | Claude Code | 39/39 · 39/39 | 1,041 s · 2,304 s · **-55%** | $5.21 · $6.93 · **-25%** | 22 Dec |
| Sonnet 5.5 | Claude Code | 34/39 · 36/39 | 583 s · 524 s · **+11%** | $0.86 · $1.19 · **-27%** | 24 Dec |
| Haiku 5.5 | Claude Code | 37/39 · 36/39 | 745 s · 982 s · **-24%** | $0.12 · $0.16 · **-21%** | 24 Dec |
| Gemini 4 Neon | agy | 39/39 · 38/39 | 1,933 s · 2,514 s · **-23%** | $6.04 · $7.88 · **-23%** | 22 Dec |
| GPT 6.3 Astra | Codex CLI | 39/39 · 39/39 | 848 s · 1,633 s · **-48%** | $2.91 · $5.74 · **-49%** | 22 Dec |

## What to know

- **Solved.** On the 32 projects agenticc solves as many tasks as Claude Code on Opus and slightly fewer than
  the other agents elsewhere, most visibly on Haiku.
- **Cost** is what the tokens cost at the API list price. Claude Code keeps its cache for an hour at a
  higher price; at one cache price agenticc is 16% cheaper on Opus, 31% on Sonnet and 28% on Haiku
  on the 32 projects.
- **Time and cost** are sums of each task's median, at medium effort. Speed changes with the
  hour and the day, so compare within a row, not between rows.

## More

- [DETAILS.md](DETAILS.md): every task, Terminal-Bench, Hermes, API keys, a local model, long unattended work
- [TASKS.md](TASKS.md): the prompts of the 13 tasks and how each was graded
- [results/](results/): every single run, with its time, tokens and cost
