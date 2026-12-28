# agenticc benchmarks

agenticc against the agent each model ships with: the same tasks, the same model and the same account,
on one Linux server.

![agenticc's time and cost as a share of each model's own agent](chart.svg)

## 32 bug fixes in projects it had never seen

Real fixes in Go, Python, JavaScript and Rust, one a project, picked by a script and graded by the
test the upstream fix added. In every cell agenticc comes first.

| Model | Its own agent | Solved | Time | Cost | Measured |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | Claude Code | 47/64 · 46/64 | 2,360 s · 3,419 s · **-31%** | $7.81 · $12.28 · **-36%** | 27 Dec |
| Sonnet 5.5 | Claude Code | 36/64 · 35/64 | 1,744 s · 2,391 s · **-27%** | $1.68 · $3.59 · **-53%** | 27 Dec |
| Haiku 5.5 | Claude Code | 40/64 · 38/64 | 2,413 s · 3,326 s · **-27%** | $0.27 · $0.48 · **-44%** | 27 Dec |
| Gemini 4 Neon | agy | 24/32 · 24/32 | 5,461 s · 7,003 s · **-22%** | $13.91 · $20.34 · **-32%** | 27 Dec |
| GPT 6.3 Astra | Codex CLI | 47/64 · 46/64 | 1,827 s · 3,085 s · **-41%** | $5.46 · $11.17 · **-51%** | 27-28 Dec |

## 13 repair tasks

Seven from agenticc's own repository and six from other projects, three runs each.

| Model | Its own agent | Solved | Time | Cost | Measured |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | Claude Code | 39/39 · 39/39 | 895 s · 2,349 s · **-62%** | $4.43 · $7.37 · **-40%** | 27-28 Dec |
| Sonnet 5.5 | Claude Code | 38/39 · 36/39 | 395 s · 556 s · **-29%** | $0.84 · $1.51 · **-44%** | 27-28 Dec |
| Haiku 5.5 | Claude Code | 37/39 · 35/39 | 808 s · 872 s · **-7%** | $0.13 · $0.20 · **-34%** | 27-28 Dec |
| Gemini 4 Neon | agy | 39/39 · 39/39 | 1,887 s · 2,502 s · **-25%** | $5.39 · $7.85 · **-31%** | 27-28 Dec |
| GPT 6.3 Astra | Codex CLI | 39/39 · 39/39 | 761 s · 1,675 s · **-55%** | $2.29 · $5.55 · **-59%** | 27-28 Dec |

## What to know

- **Solved.** As many as the model's own agent, or one or two more: 194 of 288 on the 32 projects against 189.
  A difference of one or two runs is within noise; seven of the projects no agent solved.
- **Cost** is what the tokens cost at the API list price. Claude Code keeps its cache for an hour at a
  higher price; at one cache price agenticc is 14% cheaper on Opus, 41% on Sonnet and 35% on Haiku
  on the 32 projects.
- **Time and cost** are sums of each task's median, at medium effort. Speed changes with the
  hour and the day, so compare within a row, not between rows.
- **One task of the 13**, `mcp-added-tools`, is long for Claude Code on Opus and for Codex CLI: they run the
  repository's whole test cycle, as its AGENTS.md asks, and agenticc runs the tests of what it changed. Without it
  agenticc takes 53% less time than Claude Code on Opus and 46% less than Codex CLI.

## More

- [DETAILS.md](DETAILS.md): every task, Terminal-Bench, Hermes, a local model, long unattended work
- [TASKS.md](TASKS.md): the prompts of the 13 tasks and how each was graded
- [results/](results/): every single run, with its time, tokens and cost
