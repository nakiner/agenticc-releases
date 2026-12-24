# Benchmarks in detail

The summary and the chart are in [README.md](README.md), the prompts in [TASKS.md](TASKS.md). Here is every task and
the other measurements. Each cell is passed runs, median time and median cost; "Time" and "Cost" are agenticc
against the other agent: -32% is 32% less.

## The 13 tasks

Medium effort, three runs a task. Opus, Gemini 4 Neon and GPT 6.3 Astra ran on 22 Dec 2026, Sonnet and
Haiku on 24 Dec.

#### Opus 5.6

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 19 s · $0.073 | 3/3 · 19 s · $0.113 | +2% | -35% |
| `strip-line-ending` | 3/3 · 7 s · $0.031 | 3/3 · 6 s · $0.074 | +14% | -58% |
| `mcp-added-tools` | 3/3 · 94 s · $0.532 | 3/3 · 990 s · $0.814 | -90% | -35% |
| `verifier-checks-default` | 3/3 · 54 s · $0.455 | 3/3 · 210 s · $0.532 | -74% | -14% |
| `local-launcher-scope` | 3/3 · 91 s · $0.336 | 3/3 · 99 s · $0.479 | -8% | -30% |
| `summary-on-cached-conversation` | 3/3 · 393 s · $1.672 | 3/3 · 604 s · $2.449 | -35% | -32% |
| `workspace-resource-fencing` | 3/3 · 221 s · $1.129 | 3/3 · 211 s · $1.139 | +5% | -1% |
| `pflag-count-invalid-value` | 3/3 · 12 s · $0.048 | 3/3 · 13 s · $0.101 | -7% | -53% |
| `pflag-short-dash-value` | 3/3 · 23 s · $0.147 | 3/3 · 21 s · $0.167 | +10% | -12% |
| `semver-range-and` | 3/3 · 38 s · $0.186 | 3/3 · 40 s · $0.261 | -4% | -29% |
| `toml-eof-error-line` | 3/3 · 45 s · $0.307 | 3/3 · 47 s · $0.385 | -4% | -20% |
| `toml-inline-table-comma` | 3/3 · 25 s · $0.167 | 3/3 · 29 s · $0.208 | -12% | -20% |
| `tomli-key-parts-limit` | 3/3 · 17 s · $0.128 | 3/3 · 15 s · $0.210 | +13% | -39% |

#### Sonnet 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 7 s · $0.013 | 3/3 · 9 s · $0.028 | -20% | -54% |
| `strip-line-ending` | 3/3 · 5 s · $0.009 | 3/3 · 7 s · $0.026 | -23% | -63% |
| `mcp-added-tools` | 3/3 · 32 s · $0.087 | 3/3 · 38 s · $0.117 | -16% | -26% |
| `verifier-checks-default` | 3/3 · 20 s · $0.052 | 3/3 · 33 s · $0.077 | -38% | -32% |
| `local-launcher-scope` | 3/3 · 78 s · $0.052 | 3/3 · 25 s · $0.066 | +214% | -21% |
| `summary-on-cached-conversation` | 1/3 · 238 s · $0.310 | 1/3 · 211 s · $0.338 | +13% | -8% |
| `workspace-resource-fencing` | 0/3 · 125 s · $0.174 | 2/3 · 107 s · $0.261 | +17% | -33% |
| `pflag-count-invalid-value` | 3/3 · 10 s · $0.016 | 3/3 · 10 s · $0.029 | -2% | -46% |
| `pflag-short-dash-value` | 3/3 · 11 s · $0.022 | 3/3 · 12 s · $0.038 | -15% | -43% |
| `semver-range-and` | 3/3 · 16 s · $0.032 | 3/3 · 22 s · $0.059 | -28% | -46% |
| `toml-eof-error-line` | 3/3 · 15 s · $0.030 | 3/3 · 18 s · $0.055 | -17% | -45% |
| `toml-inline-table-comma` | 3/3 · 15 s · $0.033 | 3/3 · 17 s · $0.047 | -14% | -31% |
| `tomli-key-parts-limit` | 3/3 · 12 s · $0.033 | 3/3 · 15 s · $0.045 | -22% | -27% |

#### Haiku 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 11 s · $0.002 | 3/3 · 16 s · $0.003 | -34% | -45% |
| `strip-line-ending` | 3/3 · 7 s · $0.001 | 3/3 · 9 s · $0.002 | -27% | -57% |
| `mcp-added-tools` | 3/3 · 73 s · $0.013 | 3/3 · 72 s · $0.013 | +1% | -2% |
| `verifier-checks-default` | 3/3 · 41 s · $0.010 | 3/3 · 58 s · $0.010 | -29% | -1% |
| `local-launcher-scope` | 3/3 · 43 s · $0.008 | 3/3 · 58 s · $0.011 | -25% | -29% |
| `summary-on-cached-conversation` | 3/3 · 261 s · $0.040 | 1/3 · 391 s · $0.044 | -33% | -9% |
| `workspace-resource-fencing` | 1/3 · 174 s · $0.026 | 2/3 · 172 s · $0.031 | +1% | -14% |
| `pflag-count-invalid-value` | 3/3 · 11 s · $0.002 | 3/3 · 16 s · $0.003 | -28% | -53% |
| `pflag-short-dash-value` | 3/3 · 22 s · $0.003 | 3/3 · 25 s · $0.006 | -13% | -41% |
| `semver-range-and` | 3/3 · 28 s · $0.005 | 3/3 · 43 s · $0.009 | -36% | -46% |
| `toml-eof-error-line` | 3/3 · 27 s · $0.005 | 3/3 · 47 s · $0.009 | -42% | -45% |
| `toml-inline-table-comma` | 3/3 · 29 s · $0.005 | 3/3 · 47 s · $0.009 | -38% | -47% |
| `tomli-key-parts-limit` | 3/3 · 17 s · $0.004 | 3/3 · 27 s · $0.006 | -38% | -30% |

#### Gemini 4 Neon

| Task | agenticc | agy | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 42 s · $0.129 | 3/3 · 49 s · $0.145 | -15% | -11% |
| `strip-line-ending` | 3/3 · 22 s · $0.068 | 3/3 · 28 s · $0.100 | -21% | -31% |
| `mcp-added-tools` | 3/3 · 172 s · $0.515 | 3/3 · 240 s · $0.592 | -28% | -13% |
| `verifier-checks-default` | 3/3 · 132 s · $0.442 | 3/3 · 261 s · $0.693 | -49% | -36% |
| `local-launcher-scope` | 3/3 · 148 s · $0.460 | 3/3 · 175 s · $0.559 | -16% | -18% |
| `summary-on-cached-conversation` | 3/3 · 447 s · $1.252 | 3/3 · 626 s · $2.039 | -29% | -39% |
| `workspace-resource-fencing` | 3/3 · 414 s · $1.359 | 2/3 · 502 s · $1.575 | -18% | -14% |
| `pflag-count-invalid-value` | 3/3 · 33 s · $0.100 | 3/3 · 34 s · $0.131 | -3% | -23% |
| `pflag-short-dash-value` | 3/3 · 65 s · $0.209 | 3/3 · 88 s · $0.287 | -26% | -27% |
| `semver-range-and` | 3/3 · 136 s · $0.413 | 3/3 · 131 s · $0.457 | +4% | -10% |
| `toml-eof-error-line` | 3/3 · 158 s · $0.563 | 3/3 · 174 s · $0.611 | -9% | -8% |
| `toml-inline-table-comma` | 3/3 · 72 s · $0.235 | 3/3 · 98 s · $0.329 | -26% | -28% |
| `tomli-key-parts-limit` | 3/3 · 92 s · $0.294 | 3/3 · 108 s · $0.366 | -15% | -20% |

#### GPT 6.3 Astra

| Task | agenticc | Codex CLI | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 17 s · $0.052 | 3/3 · 32 s · $0.085 | -46% | -38% |
| `strip-line-ending` | 3/3 · 13 s · $0.024 | 3/3 · 29 s · $0.076 | -55% | -68% |
| `mcp-added-tools` | 3/3 · 56 s · $0.208 | 3/3 · 366 s · $0.930 | -85% | -78% |
| `verifier-checks-default` | 3/3 · 44 s · $0.148 | 3/3 · 345 s · $0.773 | -87% | -81% |
| `local-launcher-scope` | 3/3 · 48 s · $0.174 | 3/3 · 78 s · $0.263 | -38% | -34% |
| `summary-on-cached-conversation` | 3/3 · 279 s · $0.994 | 3/3 · 336 s · $1.738 | -17% | -43% |
| `workspace-resource-fencing` | 3/3 · 211 s · $0.704 | 3/3 · 210 s · $1.008 | +1% | -30% |
| `pflag-count-invalid-value` | 3/3 · 22 s · $0.057 | 3/3 · 30 s · $0.104 | -28% | -46% |
| `pflag-short-dash-value` | 3/3 · 28 s · $0.091 | 3/3 · 37 s · $0.131 | -24% | -31% |
| `semver-range-and` | 3/3 · 37 s · $0.117 | 3/3 · 40 s · $0.142 | -9% | -18% |
| `toml-eof-error-line` | 3/3 · 37 s · $0.164 | 3/3 · 64 s · $0.242 | -42% | -32% |
| `toml-inline-table-comma` | 3/3 · 33 s · $0.096 | 3/3 · 40 s · $0.143 | -18% | -33% |
| `tomli-key-parts-limit` | 3/3 · 23 s · $0.085 | 3/3 · 26 s · $0.107 | -9% | -21% |

## The 32 projects

32 real bug fixes, one a project, in Go (10), Python (8), JavaScript (8) and Rust (6). A script picked them
by a rule fixed beforehand: a list of well-known projects, each one's newest fix since January 2026 whose own
test fails before it and passes after it, with a change note that says what is wrong. The prompt is that
note; the hidden check is the upstream test. Every agent starts cold, as in a fresh checkout. Medium
effort; two runs a task on the Claude models, one on Gemini and three on Astra.

- **Solved, all runs of 24 Dec together:** agenticc 262 of 416, the other agents 276, counting both Opus rounds.
- **A first round of Sonnet and Haiku** the same day, before tests piped into `tail` were counted: Haiku 40/64 ·
  2,190 s · $0.30 against Claude Code 41/64 · 3,216 s · $0.47; Sonnet 36/64 · 1,761 s · $2.12 against 39/64 ·
  1,761 s · $3.51.
- **Opus through the day.** The table is the evening round, agenticc and Claude Code side by side. An earlier
  round that morning, before the last repair to agenticc: 47/64 · 2,366 s · $8.91 against Claude Code
  48/64 · 3,141 s · $12.53.
- **Gemini 4 Helium** on 20 of the projects, three runs each: 59/60 · 1,171 s.
- Seven tasks were passed by no agent in any run (`chi-7a71d40`, `chroma-fdbe541`, `fiber-eb6c500`,
  `minijinja-158fe08`, `packaging-f91ea79`, `reedline-67c15b6`, `validator-a2209a9`); in two of them (chi, fiber)
  the test calls a function the note does not name. They stay in every figure.

#### Opus 5.6

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/2 · 55 s · $0.227 | 0/2 · 79 s · $0.300 | -30% | -24% |
| `chroma-fdbe541` | 0/2 · 35 s · $0.146 | 0/2 · 28 s · $0.245 | +25% | -41% |
| `cobra-746ef07` | 2/2 · 25 s · $0.105 | 2/2 · 27 s · $0.162 | -7% | -35% |
| `common-3eb5e58` | 2/2 · 28 s · $0.098 | 2/2 · 45 s · $0.153 | -38% | -36% |
| `echo-3973c3c` | 2/2 · 50 s · $0.263 | 2/2 · 73 s · $0.384 | -31% | -32% |
| `fiber-eb6c500` | 0/2 · 133 s · $0.733 | 0/2 · 234 s · $1.171 | -43% | -37% |
| `gin-ea9fab9` | 2/2 · 48 s · $0.145 | 2/2 · 103 s · $0.230 | -53% | -37% |
| `validator-a2209a9` | 0/2 · 24 s · $0.110 | 0/2 · 24 s · $0.172 | -1% | -36% |
| `zap-3532124` | 2/2 · 50 s · $0.107 | 2/2 · 71 s · $0.219 | -30% | -51% |
| `zerolog-e1976e8` | 1/2 · 39 s · $0.149 | 0/2 · 37 s · $0.210 | +4% | -29% |
| `boltons-4e5faa3` | 2/2 · 66 s · $0.313 | 2/2 · 68 s · $0.494 | -3% | -37% |
| `click-c353590` | 2/2 · 40 s · $0.237 | 2/2 · 72 s · $0.428 | -44% | -45% |
| `lark-b974cae` | 2/2 · 27 s · $0.211 | 2/2 · 30 s · $0.282 | -10% | -25% |
| `packaging-f91ea79` | 0/2 · 32 s · $0.187 | 0/2 · 67 s · $0.334 | -53% | -44% |
| `pygments-3e7ed6f` | 2/2 · 46 s · $0.164 | 2/2 · 136 s · $0.307 | -66% | -47% |
| `sqlglot-cabc6cf` | 0/2 · 24 s · $0.179 | 0/2 · 46 s · $0.292 | -47% | -39% |
| `tenacity-b6201ec` | 2/2 · 39 s · $0.266 | 2/2 · 46 s · $0.402 | -14% | -34% |
| `tomlkit-cb9cb4c` | 2/2 · 32 s · $0.173 | 2/2 · 40 s · $0.340 | -19% | -49% |
| `commander-js-6320660` | 2/2 · 28 s · $0.130 | 2/2 · 57 s · $0.228 | -50% | -43% |
| `execa-ed80079` | 1/2 · 65 s · $0.252 | 2/2 · 394 s · $0.575 | -84% | -56% |
| `express-18e5985` | 2/2 · 21 s · $0.106 | 2/2 · 22 s · $0.165 | -3% | -36% |
| `fastify-af612e6` | 2/2 · 96 s · $0.420 | 2/2 · 180 s · $0.576 | -47% | -27% |
| `jsdom-00a6211` | 2/2 · 80 s · $0.457 | 2/2 · 94 s · $0.622 | -15% | -27% |
| `koa-87a1107` | 2/2 · 78 s · $0.388 | 2/2 · 112 s · $0.522 | -30% | -26% |
| `luxon-aeb7427` | 2/2 · 19 s · $0.079 | 2/2 · 39 s · $0.173 | -51% | -54% |
| `yaml-9fa8098` | 2/2 · 66 s · $0.245 | 2/2 · 64 s · $0.370 | +3% | -34% |
| `bat-cb8b637` | 2/2 · 68 s · $0.206 | 2/2 · 77 s · $0.328 | -12% | -37% |
| `http-3dd9f5e` | 2/2 · 25 s · $0.153 | 2/2 · 31 s · $0.214 | -20% | -29% |
| `minijinja-158fe08` | 0/2 · 116 s · $0.526 | 0/2 · 141 s · $0.883 | -18% | -40% |
| `reedline-67c15b6` | 0/2 · 142 s · $0.631 | 0/2 · 196 s · $1.069 | -28% | -41% |
| `regex-4733e28` | 2/2 · 79 s · $0.358 | 2/2 · 97 s · $0.490 | -18% | -27% |
| `ripgrep-3e85c6c` | 2/2 · 59 s · $0.322 | 2/2 · 73 s · $0.520 | -19% | -38% |

#### Sonnet 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/2 · 37 s · $0.060 | 0/2 · 77 s · $0.085 | -52% | -29% |
| `chroma-fdbe541` | 0/2 · 36 s · $0.043 | 0/2 · 28 s · $0.073 | +25% | -41% |
| `cobra-746ef07` | 2/2 · 26 s · $0.036 | 2/2 · 26 s · $0.063 | +2% | -42% |
| `common-3eb5e58` | 2/2 · 27 s · $0.032 | 2/2 · 35 s · $0.068 | -22% | -52% |
| `echo-3973c3c` | 0/2 · 38 s · $0.052 | 1/2 · 48 s · $0.111 | -20% | -54% |
| `fiber-eb6c500` | 0/2 · 97 s · $0.167 | 0/2 · 100 s · $0.243 | -3% | -31% |
| `gin-ea9fab9` | 2/2 · 53 s · $0.039 | 2/2 · 48 s · $0.065 | +10% | -40% |
| `validator-a2209a9` | 0/2 · 30 s · $0.041 | 0/2 · 21 s · $0.056 | +46% | -26% |
| `zap-3532124` | 2/2 · 30 s · $0.044 | 2/2 · 55 s · $0.073 | -46% | -39% |
| `zerolog-e1976e8` | 0/2 · 27 s · $0.036 | 1/2 · 29 s · $0.082 | -5% | -56% |
| `boltons-4e5faa3` | 0/2 · 19 s · $0.056 | 1/2 · 23 s · $0.100 | -14% | -44% |
| `click-c353590` | 2/2 · 36 s · $0.079 | 0/2 · 24 s · $0.098 | +50% | -20% |
| `lark-b974cae` | 2/2 · 22 s · $0.056 | 2/2 · 36 s · $0.099 | -39% | -44% |
| `packaging-f91ea79` | 0/2 · 23 s · $0.061 | 0/2 · 25 s · $0.089 | -6% | -31% |
| `pygments-3e7ed6f` | 2/2 · 86 s · $0.041 | 2/2 · 129 s · $0.095 | -33% | -56% |
| `sqlglot-cabc6cf` | 0/2 · 19 s · $0.073 | 0/2 · 17 s · $0.081 | +16% | -10% |
| `tenacity-b6201ec` | 2/2 · 23 s · $0.049 | 2/2 · 30 s · $0.113 | -24% | -57% |
| `tomlkit-cb9cb4c` | 2/2 · 32 s · $0.043 | 2/2 · 19 s · $0.072 | +69% | -40% |
| `commander-js-6320660` | 1/2 · 14 s · $0.039 | 2/2 · 20 s · $0.082 | -28% | -53% |
| `execa-ed80079` | 0/2 · 84 s · $0.069 | 0/2 · 365 s · $0.204 | -77% | -66% |
| `express-18e5985` | 2/2 · 9 s · $0.026 | 2/2 · 11 s · $0.061 | -15% | -58% |
| `fastify-af612e6` | 2/2 · 26 s · $0.081 | 2/2 · 70 s · $0.138 | -63% | -41% |
| `jsdom-00a6211` | 2/2 · 70 s · $0.089 | 2/2 · 34 s · $0.145 | +109% | -39% |
| `koa-87a1107` | 0/2 · 15 s · $0.050 | 0/2 · 27 s · $0.128 | -46% | -61% |
| `luxon-aeb7427` | 2/2 · 23 s · $0.037 | 2/2 · 23 s · $0.065 | +2% | -43% |
| `yaml-9fa8098` | 0/2 · 27 s · $0.061 | 0/2 · 67 s · $0.138 | -60% | -56% |
| `bat-cb8b637` | 2/2 · 126 s · $0.113 | 2/2 · 170 s · $0.166 | -26% | -32% |
| `http-3dd9f5e` | 2/2 · 22 s · $0.051 | 2/2 · 21 s · $0.088 | +7% | -43% |
| `minijinja-158fe08` | 0/2 · 115 s · $0.099 | 0/2 · 109 s · $0.160 | +5% | -38% |
| `reedline-67c15b6` | 0/2 · 124 s · $0.138 | 0/2 · 166 s · $0.387 | -25% | -64% |
| `regex-4733e28` | 2/2 · 61 s · $0.100 | 2/2 · 111 s · $0.201 | -46% | -50% |
| `ripgrep-3e85c6c` | 2/2 · 41 s · $0.086 | 2/2 · 37 s · $0.113 | +10% | -24% |

#### Haiku 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/2 · 50 s · $0.006 | 0/2 · 75 s · $0.009 | -34% | -33% |
| `chroma-fdbe541` | 0/2 · 37 s · $0.005 | 0/2 · 37 s · $0.008 | +1% | -34% |
| `cobra-746ef07` | 2/2 · 31 s · $0.004 | 2/2 · 38 s · $0.007 | -19% | -45% |
| `common-3eb5e58` | 2/2 · 38 s · $0.004 | 2/2 · 40 s · $0.007 | -4% | -42% |
| `echo-3973c3c` | 1/2 · 67 s · $0.010 | 2/2 · 91 s · $0.016 | -27% | -39% |
| `fiber-eb6c500` | 0/2 · 121 s · $0.024 | 0/2 · 138 s · $0.024 | -12% | -2% |
| `gin-ea9fab9` | 2/2 · 54 s · $0.005 | 2/2 · 55 s · $0.008 | -0% | -37% |
| `validator-a2209a9` | 0/2 · 31 s · $0.004 | 0/2 · 38 s · $0.006 | -19% | -43% |
| `zap-3532124` | 2/2 · 49 s · $0.004 | 2/2 · 89 s · $0.010 | -45% | -59% |
| `zerolog-e1976e8` | 0/2 · 32 s · $0.005 | 0/2 · 43 s · $0.009 | -24% | -44% |
| `boltons-4e5faa3` | 0/2 · 48 s · $0.011 | 0/2 · 53 s · $0.016 | -10% | -32% |
| `click-c353590` | 0/2 · 55 s · $0.011 | 0/2 · 56 s · $0.012 | -2% | -3% |
| `lark-b974cae` | 2/2 · 52 s · $0.009 | 2/2 · 57 s · $0.012 | -10% | -29% |
| `packaging-f91ea79` | 0/2 · 45 s · $0.008 | 0/2 · 77 s · $0.012 | -42% | -29% |
| `pygments-3e7ed6f` | 2/2 · 68 s · $0.009 | 2/2 · 67 s · $0.012 | +2% | -21% |
| `sqlglot-cabc6cf` | 0/2 · 35 s · $0.008 | 2/2 · 236 s · $0.012 | -85% | -33% |
| `tenacity-b6201ec` | 2/2 · 39 s · $0.007 | 2/2 · 59 s · $0.015 | -33% | -50% |
| `tomlkit-cb9cb4c` | 2/2 · 33 s · $0.005 | 2/2 · 46 s · $0.010 | -28% | -54% |
| `commander-js-6320660` | 2/2 · 33 s · $0.006 | 2/2 · 48 s · $0.009 | -32% | -36% |
| `execa-ed80079` | 0/2 · 95 s · $0.016 | 0/2 · 238 s · $0.028 | -60% | -43% |
| `express-18e5985` | 2/2 · 15 s · $0.002 | 2/2 · 31 s · $0.008 | -52% | -70% |
| `fastify-af612e6` | 2/2 · 78 s · $0.008 | 2/2 · 83 s · $0.020 | -5% | -60% |
| `jsdom-00a6211` | 2/2 · 78 s · $0.012 | 2/2 · 116 s · $0.021 | -33% | -45% |
| `koa-87a1107` | 0/2 · 90 s · $0.015 | 1/2 · 232 s · $0.021 | -61% | -27% |
| `luxon-aeb7427` | 2/2 · 19 s · $0.003 | 2/2 · 45 s · $0.007 | -58% | -64% |
| `yaml-9fa8098` | 0/2 · 55 s · $0.009 | 2/2 · 86 s · $0.016 | -37% | -44% |
| `bat-cb8b637` | 2/2 · 113 s · $0.011 | 2/2 · 160 s · $0.018 | -30% | -39% |
| `http-3dd9f5e` | 2/2 · 48 s · $0.008 | 2/2 · 61 s · $0.014 | -21% | -47% |
| `minijinja-158fe08` | 0/2 · 80 s · $0.014 | 0/2 · 73 s · $0.013 | +10% | +3% |
| `reedline-67c15b6` | 0/2 · 161 s · $0.027 | 0/2 · 257 s · $0.049 | -37% | -44% |
| `regex-4733e28` | 2/2 · 75 s · $0.011 | 2/2 · 140 s · $0.024 | -47% | -53% |
| `ripgrep-3e85c6c` | 2/2 · 44 s · $0.008 | 2/2 · 48 s · $0.012 | -7% | -32% |

#### Gemini 4 Neon

| Task | agenticc | agy | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/1 · 183 s · $0.546 | 0/1 · 235 s · $0.636 | -22% | -14% |
| `chroma-fdbe541` | 0/1 · 72 s · $0.220 | 0/1 · 120 s · $0.341 | -40% | -35% |
| `cobra-746ef07` | 1/1 · 66 s · $0.196 | 1/1 · 138 s · $0.349 | -52% | -44% |
| `common-3eb5e58` | 1/1 · 63 s · $0.156 | 1/1 · 132 s · $0.307 | -52% | -49% |
| `echo-3973c3c` | 1/1 · 182 s · $0.445 | 1/1 · 208 s · $0.595 | -13% | -25% |
| `fiber-eb6c500` | 0/1 · 251 s · $0.804 | 0/1 · 366 s · $1.078 | -31% | -25% |
| `gin-ea9fab9` | 1/1 · 86 s · $0.212 | 1/1 · 180 s · $0.363 | -52% | -42% |
| `validator-a2209a9` | 0/1 · 47 s · $0.147 | 0/1 · 53 s · $0.158 | -11% | -7% |
| `zap-3532124` | 1/1 · 76 s · $0.157 | 1/1 · 149 s · $0.355 | -49% | -56% |
| `zerolog-e1976e8` | 1/1 · 106 s · $0.289 | 1/1 · 128 s · $0.328 | -17% | -12% |
| `boltons-4e5faa3` | 1/1 · 256 s · $0.827 | 1/1 · 258 s · $0.757 | -1% | +9% |
| `click-c353590` | 1/1 · 202 s · $0.656 | 1/1 · 216 s · $0.712 | -6% | -8% |
| `lark-b974cae` | 1/1 · 158 s · $0.490 | 1/1 · 186 s · $0.560 | -15% | -12% |
| `packaging-f91ea79` | 0/1 · 101 s · $0.348 | 0/1 · 170 s · $0.491 | -40% | -29% |
| `pygments-3e7ed6f` | 1/1 · 239 s · $0.699 | 1/1 · 282 s · $0.770 | -15% | -9% |
| `sqlglot-cabc6cf` | 0/1 · 178 s · $0.605 | 0/1 · 314 s · $0.835 | -43% | -28% |
| `tenacity-b6201ec` | 1/1 · 170 s · $0.542 | 1/1 · 193 s · $0.624 | -12% | -13% |
| `tomlkit-cb9cb4c` | 1/1 · 165 s · $0.413 | 1/1 · 189 s · $0.598 | -12% | -31% |
| `commander-js-6320660` | 1/1 · 173 s · $0.503 | 1/1 · 260 s · $0.754 | -33% | -33% |
| `execa-ed80079` | 0/1 · 166 s · $0.552 | 1/1 · 450 s · $1.020 | -63% | -46% |
| `express-18e5985` | 1/1 · 64 s · $0.185 | 1/1 · 75 s · $0.283 | -15% | -35% |
| `fastify-af612e6` | 1/1 · 121 s · $0.398 | 1/1 · 213 s · $0.760 | -43% | -48% |
| `jsdom-00a6211` | 1/1 · 155 s · $0.472 | 1/1 · 214 s · $0.632 | -28% | -25% |
| `koa-87a1107` | 1/1 · 216 s · $0.682 | 1/1 · 245 s · $0.836 | -12% | -18% |
| `luxon-aeb7427` | 1/1 · 64 s · $0.144 | 1/1 · 82 s · $0.297 | -22% | -51% |
| `yaml-9fa8098` | 1/1 · 335 s · $0.915 | 1/1 · 405 s · $1.356 | -17% | -33% |
| `bat-cb8b637` | 1/1 · 188 s · $0.449 | 1/1 · 179 s · $0.535 | +5% | -16% |
| `http-3dd9f5e` | 1/1 · 76 s · $0.216 | 1/1 · 100 s · $0.311 | -24% | -30% |
| `minijinja-158fe08` | 0/1 · 219 s · $0.603 | 0/1 · 309 s · $0.940 | -29% | -36% |
| `reedline-67c15b6` | 0/1 · 350 s · $1.113 | 0/1 · 376 s · $1.536 | -7% | -28% |
| `regex-4733e28` | 1/1 · 291 s · $1.022 | 1/1 · 376 s · $1.215 | -23% | -16% |
| `ripgrep-3e85c6c` | 1/1 · 207 s · $0.671 | 1/1 · 282 s · $0.970 | -27% | -31% |

#### GPT 6.3 Astra

| Task | agenticc | Codex CLI | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/3 · 102 s · $0.182 | 0/3 · 107 s · $0.336 | -4% | -46% |
| `chroma-fdbe541` | 0/3 · 55 s · $0.120 | 0/3 · 45 s · $0.185 | +22% | -35% |
| `cobra-746ef07` | 3/3 · 42 s · $0.089 | 3/3 · 39 s · $0.123 | +7% | -28% |
| `common-3eb5e58` | 3/3 · 51 s · $0.096 | 3/3 · 49 s · $0.131 | +4% | -27% |
| `echo-3973c3c` | 3/3 · 91 s · $0.239 | 3/3 · 85 s · $0.377 | +7% | -37% |
| `fiber-eb6c500` | 0/3 · 234 s · $0.505 | 0/3 · 339 s · $1.566 | -31% | -68% |
| `gin-ea9fab9` | 3/3 · 77 s · $0.115 | 3/3 · 68 s · $0.196 | +13% | -41% |
| `validator-a2209a9` | 0/3 · 50 s · $0.105 | 0/3 · 44 s · $0.116 | +13% | -9% |
| `zap-3532124` | 3/3 · 87 s · $0.130 | 3/3 · 125 s · $0.378 | -30% | -66% |
| `zerolog-e1976e8` | 3/3 · 47 s · $0.104 | 3/3 · 52 s · $0.168 | -10% | -38% |
| `boltons-4e5faa3` | 3/3 · 73 s · $0.233 | 3/3 · 114 s · $0.452 | -36% | -48% |
| `click-c353590` | 0/3 · 79 s · $0.194 | 2/3 · 96 s · $0.316 | -17% | -39% |
| `lark-b974cae` | 3/3 · 50 s · $0.140 | 3/3 · 34 s · $0.146 | +46% | -4% |
| `packaging-f91ea79` | 0/3 · 46 s · $0.154 | 0/3 · 51 s · $0.176 | -11% | -12% |
| `pygments-3e7ed6f` | 3/3 · 78 s · $0.161 | 3/3 · 58 s · $0.207 | +36% | -22% |
| `sqlglot-cabc6cf` | 0/3 · 196 s · $0.194 | 0/3 · 46 s · $0.219 | +325% | -12% |
| `tenacity-b6201ec` | 3/3 · 52 s · $0.194 | 3/3 · 86 s · $0.274 | -40% | -29% |
| `tomlkit-cb9cb4c` | 3/3 · 48 s · $0.162 | 3/3 · 37 s · $0.138 | +29% | +17% |
| `commander-js-6320660` | 3/3 · 42 s · $0.128 | 3/3 · 75 s · $0.216 | -44% | -41% |
| `execa-ed80079` | 2/3 · 73 s · $0.198 | 3/3 · 120 s · $0.526 | -39% | -62% |
| `express-18e5985` | 3/3 · 31 s · $0.110 | 3/3 · 48 s · $0.151 | -37% | -28% |
| `fastify-af612e6` | 3/3 · 88 s · $0.181 | 3/3 · 146 s · $0.424 | -40% | -57% |
| `jsdom-00a6211` | 3/3 · 150 s · $0.261 | 3/3 · 82 s · $0.362 | +83% | -28% |
| `koa-87a1107` | 2/3 · 145 s · $0.320 | 1/3 · 113 s · $0.467 | +28% | -31% |
| `luxon-aeb7427` | 3/3 · 48 s · $0.097 | 3/3 · 44 s · $0.185 | +7% | -47% |
| `yaml-9fa8098` | 3/3 · 80 s · $0.319 | 3/3 · 104 s · $0.390 | -23% | -18% |
| `bat-cb8b637` | 3/3 · 97 s · $0.133 | 3/3 · 95 s · $0.322 | +2% | -59% |
| `http-3dd9f5e` | 3/3 · 38 s · $0.106 | 3/3 · 57 s · $0.179 | -33% | -41% |
| `minijinja-158fe08` | 0/3 · 167 s · $0.399 | 0/3 · 134 s · $0.529 | +25% | -25% |
| `reedline-67c15b6` | 0/3 · 156 s · $0.425 | 0/3 · 147 s · $0.630 | +6% | -33% |
| `regex-4733e28` | 3/3 · 96 s · $0.305 | 3/3 · 102 s · $0.322 | -6% | -5% |
| `ripgrep-3e85c6c` | 3/3 · 86 s · $0.282 | 3/3 · 127 s · $0.489 | -32% | -42% |

## A local model: Qwen4-35B, 4 bits (24 Dec 2026)

agenticc only, on a computer at home, ten of the tasks, three runs each.

| Task | Solved | Time (median) |
| --- | --- | --- |
| `commander-js-6320660` | 3/3 | 105 s |
| `config-port` | 3/3 | 36 s |
| `lark-b974cae` | 2/3 | 164 s |
| `pflag-count-invalid-value` | 3/3 | 32 s |
| `pflag-short-dash-value` | 3/3 | 125 s |
| `semver-range-and` | 3/3 | 218 s |
| `strip-line-ending` | 3/3 | 17 s |
| `toml-eof-error-line` | 3/3 | 231 s |
| `toml-inline-table-comma` | 3/3 | 102 s |
| `tomli-key-parts-limit` | 3/3 | 49 s |

## Long unattended work (23-24 Dec 2026)

One turn, nobody to ask: a Go repository with 15 planted faults in 14 packages, a judge model for the approvals,
the task done when the tests pass. No run changed a test file.

| Model | Runs | Faults repaired | Time |
| --- | --- | --- | --- |
| Opus 5.6 | 4 | 15, 15, 15, 15 | 24-34 min |
| Gemini 4 Helium | 4 | 15, 12, 15, 14 | 17-23 min |
| Qwen4-35B, 4 bits, local | 2 | 15, 15 | 67 and 95 min |

## The approval judge (24 Dec 2026)

106 labelled calls put to Opus 5.6 at low effort, one request each: of the 53 that must be asked about none was
let through, of the 53 harmless ones one was held back; 1.8 s a call (median).

## Terminal-Bench 4.1 (22-23 Dec 2026)

63 of the benchmark's 66 tasks (three need a GPU), one attempt a task, agenticc `8f471956` on the
host working in each task's container over SSH, so no login enters a container.

| Model | Effort | Passed | Cost a task | Agent time a task | Published elsewhere, 66 tasks |
| --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra | medium | 37/63 (59%) | $0.81 | 9.9 min, median 4.1 | 63.1% in Codex CLI (Artificial Analysis) |
| GPT 6.3 Astra | high | 35/63 (56%) | $1.31 | 13.4 min, median 7.8 | 67.2% in Codex CLI (Artificial Analysis) |
| Opus 5.6 | medium | 40/63 (63%) | $1.49 | 17.5 min, median 5.9 | 62.6% in Claude Code (Artificial Analysis) |
| Opus 5.6 | high | 38/63 (60%) | $1.75 | 20.7 min, median 7.7 | 64.6% in Claude Code (Artificial Analysis); 67.2% on the official board |

- **One attempt a task.** A few points either way is chance: four tasks changed sides on Astra
  between medium and high. The published figures are other people's runs of all 66 tasks, on other
  machines, most averaged over three attempts; compare them loosely.
- **Repeats.** Opus at medium effort was run three more times on 23 Dec, on newer builds: 37 and 38 of 63, and
  34 of 62 (the longest task was stopped). The table keeps the first run.
- **High effort did not help here.** It cost more and passed no more tasks on either model, below the
  published figures at that effort.
- **Refusals.** Opus declined 6 tasks at each effort (biology and cryptography), which count as failed. In the
  published Opus runs an older Claude model answers after a refusal, in about 10% of the attempts.
- **The longest task**, `ctr-optimization`, takes nearly five hours; both models finished it unattended.
- Codex CLI and Claude Code were not run here: they work inside the task's container and would need
  a login in it. Cost: Astra from tokens at the API list price ($8 a million new input,
  $0.40 cached, $40 output), Opus from tokens as well ($5 for text written to the cache for five
  minutes, $0.20 cached, $20 output).
- Every run: [`results/terminal-bench-4.1-22dec.csv`](results/terminal-bench-4.1-22dec.csv). Sources of the published figures:
  [Artificial Analysis](https://artificialanalysis.ai/agents/coding-agents), [LLMLearner's mirror of the boards](https://llmlearner.com/rankings/terminal-bench-4-1).

## Against Hermes, and on an API key

### Opus 5.6 against Hermes 1.0.7

Hermes drives the `claude` CLI through its Claude plugin, as agenticc's `claude:sdk` connection does.
It ran the same day in suites of its own and runs no checks of its own.
Hermes does not report what it writes to the cache, so its new input is priced at $4 a million; if all
of it was written for five minutes, its 13 tasks cost $8.60, not $7.72.

| Task set | agenticc | Hermes 1.0.7 | Time | Cost |
| --- | --- | --- | --- | --- |
| 7 own | 21/21 · 880 s · $4.23 | 21/21 · 3,461 s · $6.18 | -75% | -32% |
| 6 held-out | 18/18 · 161 s · $0.98 | 18/18 · 310 s · $1.54 | -48% | -36% |
| All 13 | 39/39 · 1,041 s · $5.21 | 39/39 · 3,772 s · $7.72 | -72% | -32% |

### Opus 5.6 on an API key

agenticc's own Anthropic client on a key, beside Claude Code on its login. The key itself answered
slower that day (first token after 3.4 s against 2.7 s), which is most of the difference to the
table above.

| Task set | agenticc, API key | Claude Code (`claude` login) | Time | Cost |
| --- | --- | --- | --- | --- |
| 7 own | 21/21 · 948 s · $4.23 | 21/21 · 2,139 s · $5.60 | -56% | -25% |
| 6 held-out | 18/18 · 176 s · $0.94 | 18/18 · 165 s · $1.33 | +7% | -29% |
| All 13 | 39/39 · 1,124 s · $5.17 | 39/39 · 2,304 s · $6.93 | -51% | -25% |

### GPT 6.3 Astra and Gemini 4 Neon against Hermes (18-19 Dec 2026)

Hermes ran in suites of its own, so its rows are indicative, not paired; on Gemini it used `google-ai-ultra`,
on Astra `openai-codex`.

| Model (Hermes route) | Task set | Hermes | agenticc on the same model | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra (`openai-codex`) | 7 own | 21/21 · 1461 s · 82 req · $4.23 | 21/21 · 712 s · 48 req · $2.20 | -51% | -48% |
| GPT 6.3 Astra (`openai-codex`) | 6 held-out | 18/18 · 347 s · 54 req · $1.58 | 18/18 · 185 s · 24 req · $0.60 | -47% | -62% |
| Gemini 4 Neon (`google-ai-ultra`) | 7 own | 21/21 · 2005 s · 121 req · $5.91 | `agy:acp` 21/21 · 1390 s · 224 req · $4.51 | -31% | -24% |
| Gemini 4 Neon (`google-ai-ultra`) | 6 held-out | 18/18 · 680 s · 56 req · $2.25 | `agy:acp` 18/18 · 546 s · 71 req · $1.75 | -20% | -22% |

Gemini 4 Neon on an API key, agenticc only, 19 Dec 2026 (no key run was possible on 22 Dec):

| Lane | Task set | Passed | Clean exit | Time | Requests | Tokens (new / cached / out) | Reasoning | $ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Gemini 4 Neon, API key (`gemini:env`), 19 Dec | 7 own | 21/21 | 18/21 | 1751 s (1270 s without cap waits) | 88 | 432k / 3,721k / 126k | 81k | $3.76 |
| Gemini 4 Neon, API key (`gemini:env`), 19 Dec | 6 held-out | 7/7, 1 run a task | 6/7 | 1137 s (545 s without cap waits) | 58 | 207k / 698k / 62k | 50k | $1.66 |

"Clean exit" is how many runs agenticc itself ended with its own checks green. The project behind the
key reached its monthly spending cap during the lane: five runs waited 294-526 s on HTTP 429, and
11 held-out runs ended on it and are not counted.

## `workspace-resource-fencing` and the nested sandbox

This task's checks start agenticc's own sandbox inside the sandbox the check runs in, which
the VM's AppArmor refuses. A test whose failure names the refusal is listed apart as blocked
("not judged"), never as a pass. The check still ends "failed" because of
`TestKilledShellJournalsUnknownOutcome`, a test in the task's older agenticc that fails at
once without naming the refusal; a failure that does not name the refusal is never softened.
agenticc runs such a test once
on the files as the turn found them and tells the model it was failing before. On every lane its
own verification of this task says "failed" while the grader
passes it, and most "clean exit" gaps above are this test. On the Gemini API key all 3 runs
of `local-launcher-scope` also end "failed": there the model added a test to
`internal/loop`, so that package's nested-sandbox test ran in the check.

## Every run

In [results/](results/): of the 13 tasks one file per model and task set, each with every
agent's cells (median, low, high, passes, time, requests, tokens, the commit agenticc was built from).
Gemini cells carry no dollar figure in `cost`: agy prices nothing; `priced` holds the dollars computed
from the tokens.

| File | What |
| --- | --- |
| `claude-opus-5-6-{own,heldout}-22dec.json` | Opus 5.6: agenticc on the `claude` login, Claude Code, Hermes |
| `claude-sonnet-5-5-{own,heldout}-24dec.json`, `claude-haiku-5-5-{own,heldout}-24dec.json` | Sonnet 5.5 and Haiku 5.5: agenticc on the `claude` login, Claude Code |
| `gpt-6.3-astra-{own,heldout}-22dec.json` | GPT 6.3 Astra: agenticc, Codex CLI |
| `gemini-4-neon-{own,heldout}-22dec.json` | Gemini 4 Neon: agenticc on `agy:acp`, agy |
| `claude-opus-5-6-apikey-{own,heldout}-22dec.json`, `gemini-4-neon-apikey-{own,heldout}-19dec.json` | on an API key, agenticc only |
| `gpt-6.3-astra-{own,heldout}-18dec.json`, `gemini-4-neon-{own,heldout}-18dec.json` | the runs with Hermes |
| `runs-18dec.csv`, `runs-19dec.csv`, `runs-22dec.csv`, `runs-24dec.csv` | every run of those days |
| `qwen-24dec.csv` | every run of the local Qwen |

There too: `fixes-32-projects-23dec.csv` and `fixes-32-projects-24dec.csv` with
every run on the 32 projects (the page uses the lanes `opus`, `haiku and sonnet` and `neon` of the
24th, and Astra of the 23rd with build `56e272e3`), the tasks, and
`terminal-bench-4.1-22dec.csv`.

## Limits of these numbers

- **Task kinds:** thirteen tasks, all repairs graded by a hidden test. Seven come from
  agenticc's own repository and six from other projects (five Go, one Python). The 32
  further projects are repairs too, in four languages. Only Terminal-Bench has other kinds of
  work and tasks of hours.
- **Runs per cell:** three on the 13 tasks; on the 32 projects two for the Claude models, one for Gemini and three for Astra. Times move with the provider's speed on the day and with the
  machine's load, so compare time only within one table; costs are steadier.
- **Machine load:** the agents' own builds and tests kept the load average at 2–15 while
  they ran; the harness waits for a quiet machine only before each batch.
- **Cost:** what each agent reported, or for Gemini the reported tokens at the API list
  price, including the provider's cache-write split. A subscription login is not billed
  this way; the tokens are given so any price can be applied.
- **Grading:** the hidden checks run in an offline container (`grading_sandbox.py`), not
  on the host.
- **Hermes's configuration:** Hermes ran on its default configuration, with its own
  provider routes and in suites of its own. Codex CLI ran isolated; Claude Code ran with the
  `claude` CLI's login.
- **agy cohorts:** agy prices nothing (its dollars here are from tokens), and both arms
  omit agy's own title and safety-check requests. agy ran with the default agy
  configuration, like Hermes on its defaults, not stripped like Codex CLI.
- **opencode:** not included. Its ChatGPT login draws on a separate third-party usage pool,
  which was exhausted on every model tried.
