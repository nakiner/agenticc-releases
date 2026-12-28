# agenticc benchmarks

agenticc against the agent each model ships with: the same tasks, the same model and the same account,
on one Linux server.

![agenticc's time and cost as a share of each model's own agent](chart.svg)

## 32 bug fixes in projects it had never seen

Real fixes in Go, Python, JavaScript and Rust, one a project, picked by a script and graded by the
test the upstream fix added. In every cell agenticc comes first.

| Model | Its own agent | Solved | Time | Cost | Measured |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | Claude Code | 47/73 · 46/73 | 2,282 s · 3,386 s · **-33%** | $7.84 · $12.33 · **-36%** | 27-28 Dec |
| Sonnet 5.5 | Claude Code | 49/94 · 50/94 | 1,506 s · 2,296 s · **-34%** | $1.60 · $3.60 · **-55%** | 27-28 Dec |
| Haiku 5.5 | Claude Code | 52/85 · 50/85 | 2,248 s · 3,296 s · **-32%** | $0.27 · $0.48 · **-44%** | 27-28 Dec |
| Gemini 4 Neon | agy | 27/35 · 27/35 | 5,402 s · 7,000 s · **-23%** | $13.85 · $20.33 · **-32%** | 27-28 Dec |
| GPT 6.3 Astra | Codex CLI | 47/64 · 46/64 | 1,827 s · 3,085 s · **-41%** | $5.46 · $11.17 · **-51%** | 27-28 Dec |

## 13 repair tasks

Seven from agenticc's own repository and six from other projects, at least three runs each.

| Model | Its own agent | Solved | Time | Cost | Measured |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | Claude Code | 45/45 · 45/45 | 913 s · 2,369 s · **-61%** | $4.43 · $7.43 · **-40%** | 27-28 Dec |
| Sonnet 5.5 | Claude Code | 41/42 · 39/42 | 394 s · 556 s · **-29%** | $0.84 · $1.51 · **-44%** | 27-28 Dec |
| Haiku 5.5 | Claude Code | 43/48 · 43/48 | 777 s · 899 s · **-14%** | $0.12 · $0.20 · **-38%** | 27-28 Dec |
| Gemini 4 Neon | agy | 39/39 · 39/39 | 1,887 s · 2,502 s · **-25%** | $5.39 · $7.85 · **-31%** | 27-28 Dec |
| GPT 6.3 Astra | Codex CLI | 39/39 · 39/39 | 761 s · 1,675 s · **-55%** | $2.29 · $5.55 · **-59%** | 27-28 Dec |

## What to know

- **Runs.** Two a task on the 32 projects (one on Gemini 4 Neon) and three on the 13 tasks. 27 pairs of task and
  model ran three more times on the evening of 28 Dec, both agents side by side: the 25 where agenticc had taken
  over 10% more time or money, and two with one odd run. Every run counts. Without that round agenticc's time on the 32
  projects was 28% under the other agents', with it 30%; the cost stays at 39% less.
- **Solved.** As many as the model's own agent, give or take two runs: 222 of 351 on the 32 projects against 219.
  A difference that small is within noise; seven of the projects no agent solved.
- **Cost** is what the tokens cost at the API list price. Claude Code keeps its cache for an hour at a
  higher price; at one cache price agenticc is 14% cheaper on Opus, 44% on Sonnet and 35% on Haiku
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
