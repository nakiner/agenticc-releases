# Benchmarks in detail

The summary and the chart are in [README.md](README.md), the prompts in [TASKS.md](TASKS.md). Here is every task and
the other measurements. Each cell is passed runs, median time and median cost; "Time" and "Cost" are agenticc
against the other agent: -32% is 32% less.

## The 13 tasks

Medium effort, three runs a task and six where the pair was run again, 27 and 28 Dec 2026; agenticc and the
model's own agent in the same hours, except on GPT 6.3 Astra.

#### Opus 5.6

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 14 s · $0.054 | 3/3 · 13 s · $0.094 | +7% | -43% |
| `strip-line-ending` | 3/3 · 5 s · $0.020 | 3/3 · 8 s · $0.074 | -38% | -73% |
| `mcp-added-tools` | 3/3 · 80 s · $0.388 | 3/3 · 612 s · $0.795 | -87% | -51% |
| `verifier-checks-default` | 3/3 · 51 s · $0.301 | 3/3 · 538 s · $0.652 | -91% | -54% |
| `local-launcher-scope` | 3/3 · 63 s · $0.280 | 3/3 · 112 s · $0.486 | -44% | -42% |
| `summary-on-cached-conversation` | 3/3 · 323 s · $1.555 | 3/3 · 735 s · $2.638 | -56% | -41% |
| `workspace-resource-fencing` | 6/6 · 219 s · $0.988 | 6/6 · 183 s · $1.348 | +20% | -27% |
| `pflag-count-invalid-value` | 6/6 · 15 s · $0.103 | 6/6 · 13 s · $0.108 | +14% | -5% |
| `pflag-short-dash-value` | 3/3 · 18 s · $0.088 | 3/3 · 20 s · $0.148 | -13% | -41% |
| `semver-range-and` | 3/3 · 38 s · $0.150 | 3/3 · 45 s · $0.307 | -15% | -51% |
| `toml-eof-error-line` | 3/3 · 44 s · $0.249 | 3/3 · 46 s · $0.400 | -4% | -38% |
| `toml-inline-table-comma` | 3/3 · 29 s · $0.156 | 3/3 · 28 s · $0.181 | +2% | -14% |
| `tomli-key-parts-limit` | 3/3 · 15 s · $0.099 | 3/3 · 16 s · $0.200 | -3% | -51% |

#### Sonnet 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 5 s · $0.012 | 3/3 · 10 s · $0.042 | -47% | -72% |
| `strip-line-ending` | 3/3 · 5 s · $0.009 | 3/3 · 7 s · $0.038 | -31% | -78% |
| `mcp-added-tools` | 6/6 · 32 s · $0.089 | 6/6 · 30 s · $0.134 | +5% | -33% |
| `verifier-checks-default` | 3/3 · 15 s · $0.044 | 3/3 · 29 s · $0.116 | -47% | -62% |
| `local-launcher-scope` | 3/3 · 19 s · $0.046 | 3/3 · 24 s · $0.093 | -24% | -50% |
| `summary-on-cached-conversation` | 3/3 · 170 s · $0.276 | 2/3 · 274 s · $0.451 | -38% | -39% |
| `workspace-resource-fencing` | 2/3 · 74 s · $0.157 | 1/3 · 94 s · $0.262 | -21% | -40% |
| `pflag-count-invalid-value` | 3/3 · 8 s · $0.016 | 3/3 · 10 s · $0.045 | -14% | -63% |
| `pflag-short-dash-value` | 3/3 · 11 s · $0.022 | 3/3 · 13 s · $0.056 | -10% | -61% |
| `semver-range-and` | 3/3 · 17 s · $0.041 | 3/3 · 22 s · $0.074 | -24% | -44% |
| `toml-eof-error-line` | 3/3 · 15 s · $0.057 | 3/3 · 15 s · $0.069 | -2% | -17% |
| `toml-inline-table-comma` | 3/3 · 15 s · $0.039 | 3/3 · 15 s · $0.065 | -1% | -40% |
| `tomli-key-parts-limit` | 3/3 · 8 s · $0.032 | 3/3 · 13 s · $0.062 | -37% | -49% |

#### Haiku 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 10 s · $0.001 | 3/3 · 15 s · $0.004 | -37% | -69% |
| `strip-line-ending` | 3/3 · 6 s · $0.001 | 3/3 · 12 s · $0.004 | -54% | -81% |
| `mcp-added-tools` | 6/6 · 76 s · $0.014 | 6/6 · 62 s · $0.016 | +23% | -14% |
| `verifier-checks-default` | 3/3 · 47 s · $0.008 | 3/3 · 62 s · $0.014 | -24% | -39% |
| `local-launcher-scope` | 3/3 · 48 s · $0.009 | 3/3 · 79 s · $0.017 | -39% | -46% |
| `summary-on-cached-conversation` | 1/3 · 275 s · $0.036 | 1/3 · 334 s · $0.055 | -18% | -35% |
| `workspace-resource-fencing` | 3/6 · 156 s · $0.028 | 3/6 · 162 s · $0.040 | -4% | -30% |
| `pflag-count-invalid-value` | 3/3 · 12 s · $0.002 | 3/3 · 15 s · $0.004 | -19% | -59% |
| `pflag-short-dash-value` | 3/3 · 20 s · $0.003 | 3/3 · 22 s · $0.007 | -9% | -54% |
| `semver-range-and` | 6/6 · 49 s · $0.007 | 6/6 · 38 s · $0.011 | +28% | -34% |
| `toml-eof-error-line` | 3/3 · 29 s · $0.006 | 3/3 · 34 s · $0.011 | -15% | -44% |
| `toml-inline-table-comma` | 3/3 · 31 s · $0.005 | 3/3 · 43 s · $0.011 | -29% | -57% |
| `tomli-key-parts-limit` | 3/3 · 18 s · $0.004 | 3/3 · 19 s · $0.007 | -7% | -51% |

#### Gemini 4 Neon

| Task | agenticc | agy | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 38 s · $0.092 | 3/3 · 45 s · $0.140 | -16% | -34% |
| `strip-line-ending` | 3/3 · 16 s · $0.040 | 3/3 · 30 s · $0.102 | -45% | -61% |
| `mcp-added-tools` | 3/3 · 170 s · $0.464 | 3/3 · 209 s · $0.494 | -19% | -6% |
| `verifier-checks-default` | 3/3 · 124 s · $0.387 | 3/3 · 237 s · $0.565 | -48% | -31% |
| `local-launcher-scope` | 3/3 · 114 s · $0.346 | 3/3 · 151 s · $0.482 | -25% | -28% |
| `summary-on-cached-conversation` | 3/3 · 570 s · $1.306 | 3/3 · 777 s · $2.270 | -27% | -42% |
| `workspace-resource-fencing` | 3/3 · 397 s · $1.358 | 3/3 · 449 s · $1.673 | -12% | -19% |
| `pflag-count-invalid-value` | 3/3 · 31 s · $0.080 | 3/3 · 38 s · $0.130 | -19% | -38% |
| `pflag-short-dash-value` | 3/3 · 58 s · $0.164 | 3/3 · 72 s · $0.243 | -20% | -33% |
| `semver-range-and` | 3/3 · 105 s · $0.328 | 3/3 · 137 s · $0.469 | -23% | -30% |
| `toml-eof-error-line` | 3/3 · 122 s · $0.406 | 3/3 · 174 s · $0.617 | -30% | -34% |
| `toml-inline-table-comma` | 3/3 · 80 s · $0.218 | 3/3 · 83 s · $0.333 | -4% | -34% |
| `tomli-key-parts-limit` | 3/3 · 63 s · $0.200 | 3/3 · 99 s · $0.337 | -37% | -41% |

#### GPT 6.3 Astra

| Task | agenticc | Codex CLI | Time | Cost |
| --- | --- | --- | --- | --- |
| `config-port` | 3/3 · 10 s · $0.028 | 3/3 · 31 s · $0.088 | -66% | -68% |
| `strip-line-ending` | 3/3 · 7 s · $0.022 | 3/3 · 28 s · $0.076 | -75% | -71% |
| `mcp-added-tools` | 3/3 · 72 s · $0.255 | 3/3 · 404 s · $0.999 | -82% | -74% |
| `verifier-checks-default` | 3/3 · 67 s · $0.190 | 3/3 · 400 s · $0.907 | -83% | -79% |
| `local-launcher-scope` | 3/3 · 38 s · $0.118 | 3/3 · 65 s · $0.252 | -40% | -53% |
| `summary-on-cached-conversation` | 3/3 · 261 s · $0.734 | 3/3 · 319 s · $1.443 | -18% | -49% |
| `workspace-resource-fencing` | 3/3 · 159 s · $0.546 | 3/3 · 187 s · $0.937 | -15% | -42% |
| `pflag-count-invalid-value` | 3/3 · 17 s · $0.028 | 3/3 · 34 s · $0.100 | -50% | -72% |
| `pflag-short-dash-value` | 3/3 · 26 s · $0.059 | 3/3 · 44 s · $0.118 | -40% | -50% |
| `semver-range-and` | 3/3 · 24 s · $0.082 | 3/3 · 42 s · $0.145 | -42% | -43% |
| `toml-eof-error-line` | 3/3 · 33 s · $0.104 | 3/3 · 54 s · $0.234 | -38% | -55% |
| `toml-inline-table-comma` | 3/3 · 29 s · $0.079 | 3/3 · 41 s · $0.143 | -29% | -45% |
| `tomli-key-parts-limit` | 3/3 · 17 s · $0.046 | 3/3 · 27 s · $0.105 | -37% | -57% |

## The 32 projects

32 real bug fixes, one a project, in Go (10), Python (8), JavaScript (8) and Rust (6). A script picked them
by a rule fixed beforehand: a list of well-known projects, each one's newest fix since January 2026 whose own
test fails before it and passes after it, with a change note that says what is wrong. The prompt is that
note; the hidden check is the upstream test. Every agent starts cold, as in a fresh checkout. Medium
effort; two runs a task, one on Gemini, and three more where the pair was run again.

- **Solved, all runs together:** agenticc 222 of 351, the other agents 219. One Codex run could not be graded and
  counts as not solved.
- **Measured** on 27 Dec 2026, agenticc and the model's own agent side by side in the same hours; Astra on 27 and
  28 Dec, the two agents not in the same hours.
- **Run again** on the evening of 28 Dec, three times each, both agents side by side: the 25 pairs of task and model,
  here and in the 13 tasks, where agenticc had taken over 10% more time or money, and two with one odd run (`yaml` on
  Sonnet, `zap` on Haiku). Two tasks at a time instead of four. These cells have five or six runs, on Neon four.
- **Gemini 4 Helium** on 20 of the projects, three runs each (24 Dec): 59/60 · 1,171 s.
- Seven tasks were passed by no agent in any run (`chi-7a71d40`, `chroma-fdbe541`, `fiber-eb6c500`,
  `minijinja-158fe08`, `packaging-f91ea79`, `reedline-67c15b6`, `validator-a2209a9`); in two of them (chi, fiber)
  the test calls a function the note does not name. They stay in every figure.

#### Opus 5.6

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/2 · 63 s · $0.194 | 0/2 · 87 s · $0.304 | -27% | -36% |
| `chroma-fdbe541` | 0/5 · 35 s · $0.164 | 0/5 · 33 s · $0.293 | +8% | -44% |
| `cobra-746ef07` | 2/2 · 26 s · $0.084 | 2/2 · 39 s · $0.165 | -34% | -49% |
| `common-3eb5e58` | 2/2 · 39 s · $0.071 | 2/2 · 54 s · $0.160 | -28% | -56% |
| `echo-3973c3c` | 2/2 · 81 s · $0.265 | 2/2 · 88 s · $0.343 | -8% | -23% |
| `fiber-eb6c500` | 0/5 · 201 s · $0.794 | 0/5 · 203 s · $1.044 | -1% | -24% |
| `gin-ea9fab9` | 2/2 · 65 s · $0.114 | 2/2 · 156 s · $0.261 | -58% | -56% |
| `validator-a2209a9` | 0/2 · 39 s · $0.093 | 0/2 · 42 s · $0.177 | -7% | -47% |
| `zap-3532124` | 2/2 · 65 s · $0.092 | 2/2 · 108 s · $0.208 | -40% | -56% |
| `zerolog-e1976e8` | 1/2 · 43 s · $0.116 | 0/2 · 46 s · $0.206 | -6% | -44% |
| `boltons-4e5faa3` | 2/2 · 78 s · $0.342 | 2/2 · 70 s · $0.474 | +10% | -28% |
| `click-c353590` | 2/2 · 55 s · $0.237 | 2/2 · 70 s · $0.394 | -21% | -40% |
| `lark-b974cae` | 2/2 · 35 s · $0.200 | 2/2 · 41 s · $0.312 | -14% | -36% |
| `packaging-f91ea79` | 0/2 · 34 s · $0.175 | 0/2 · 50 s · $0.353 | -32% | -50% |
| `pygments-3e7ed6f` | 2/2 · 69 s · $0.168 | 2/2 · 222 s · $0.317 | -69% | -47% |
| `sqlglot-cabc6cf` | 0/5 · 31 s · $0.168 | 0/5 · 31 s · $0.255 | +2% | -34% |
| `tenacity-b6201ec` | 2/2 · 51 s · $0.248 | 2/2 · 106 s · $0.431 | -52% | -42% |
| `tomlkit-cb9cb4c` | 2/2 · 51 s · $0.223 | 2/2 · 55 s · $0.311 | -6% | -28% |
| `commander-js-6320660` | 2/2 · 39 s · $0.090 | 2/2 · 60 s · $0.205 | -36% | -56% |
| `execa-ed80079` | 2/2 · 87 s · $0.332 | 2/2 · 204 s · $0.497 | -57% | -33% |
| `express-18e5985` | 2/2 · 19 s · $0.091 | 2/2 · 35 s · $0.179 | -45% | -49% |
| `fastify-af612e6` | 2/2 · 51 s · $0.311 | 2/2 · 72 s · $0.476 | -29% | -35% |
| `jsdom-00a6211` | 2/2 · 92 s · $0.400 | 2/2 · 175 s · $0.592 | -48% | -32% |
| `koa-87a1107` | 2/2 · 71 s · $0.338 | 2/2 · 199 s · $0.512 | -64% | -34% |
| `luxon-aeb7427` | 2/2 · 20 s · $0.058 | 2/2 · 37 s · $0.153 | -48% | -62% |
| `yaml-9fa8098` | 2/2 · 75 s · $0.207 | 2/2 · 92 s · $0.417 | -19% | -50% |
| `bat-cb8b637` | 2/2 · 164 s · $0.186 | 2/2 · 222 s · $0.367 | -26% | -49% |
| `http-3dd9f5e` | 2/2 · 32 s · $0.175 | 2/2 · 42 s · $0.236 | -25% | -26% |
| `minijinja-158fe08` | 0/2 · 180 s · $0.577 | 0/2 · 258 s · $0.768 | -30% | -25% |
| `reedline-67c15b6` | 0/2 · 201 s · $0.633 | 0/2 · 211 s · $0.928 | -5% | -32% |
| `regex-4733e28` | 2/2 · 116 s · $0.355 | 2/2 · 182 s · $0.489 | -36% | -27% |
| `ripgrep-3e85c6c` | 2/2 · 74 s · $0.338 | 2/2 · 96 s · $0.508 | -23% | -33% |

#### Sonnet 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/2 · 54 s · $0.036 | 0/2 · 75 s · $0.101 | -28% | -64% |
| `chroma-fdbe541` | 0/5 · 24 s · $0.027 | 0/5 · 29 s · $0.073 | -19% | -64% |
| `cobra-746ef07` | 2/2 · 29 s · $0.030 | 2/2 · 31 s · $0.065 | -8% | -54% |
| `common-3eb5e58` | 5/5 · 31 s · $0.029 | 5/5 · 41 s · $0.073 | -25% | -61% |
| `echo-3973c3c` | 1/2 · 47 s · $0.035 | 1/2 · 55 s · $0.093 | -15% | -62% |
| `fiber-eb6c500` | 0/2 · 134 s · $0.160 | 0/2 · 130 s · $0.201 | +3% | -20% |
| `gin-ea9fab9` | 2/2 · 63 s · $0.037 | 2/2 · 70 s · $0.074 | -10% | -50% |
| `validator-a2209a9` | 0/5 · 29 s · $0.032 | 0/5 · 26 s · $0.053 | +13% | -41% |
| `zap-3532124` | 2/2 · 61 s · $0.031 | 2/2 · 88 s · $0.068 | -30% | -55% |
| `zerolog-e1976e8` | 1/5 · 25 s · $0.034 | 2/5 · 28 s · $0.085 | -8% | -60% |
| `boltons-4e5faa3` | 0/2 · 19 s · $0.048 | 0/2 · 22 s · $0.097 | -12% | -51% |
| `click-c353590` | 0/5 · 40 s · $0.060 | 1/5 · 29 s · $0.107 | +39% | -44% |
| `lark-b974cae` | 2/2 · 23 s · $0.043 | 2/2 · 62 s · $0.129 | -62% | -67% |
| `packaging-f91ea79` | 0/2 · 21 s · $0.035 | 0/2 · 51 s · $0.099 | -58% | -64% |
| `pygments-3e7ed6f` | 4/5 · 37 s · $0.033 | 5/5 · 26 s · $0.069 | +40% | -52% |
| `sqlglot-cabc6cf` | 0/2 · 17 s · $0.052 | 0/2 · 26 s · $0.100 | -34% | -48% |
| `tenacity-b6201ec` | 2/2 · 22 s · $0.058 | 2/2 · 28 s · $0.118 | -24% | -51% |
| `tomlkit-cb9cb4c` | 5/5 · 26 s · $0.038 | 5/5 · 20 s · $0.068 | +29% | -43% |
| `commander-js-6320660` | 2/2 · 16 s · $0.025 | 1/2 · 20 s · $0.072 | -17% | -65% |
| `execa-ed80079` | 0/2 · 32 s · $0.052 | 0/2 · 232 s · $0.179 | -86% | -71% |
| `express-18e5985` | 2/2 · 11 s · $0.021 | 2/2 · 18 s · $0.063 | -38% | -66% |
| `fastify-af612e6` | 2/2 · 31 s · $0.076 | 2/2 · 30 s · $0.109 | +2% | -30% |
| `jsdom-00a6211` | 2/2 · 34 s · $0.066 | 2/2 · 55 s · $0.150 | -38% | -56% |
| `koa-87a1107` | 0/2 · 25 s · $0.047 | 0/2 · 91 s · $0.130 | -72% | -64% |
| `luxon-aeb7427` | 2/2 · 32 s · $0.028 | 2/2 · 50 s · $0.067 | -35% | -57% |
| `yaml-9fa8098` | 2/5 · 32 s · $0.064 | 1/5 · 83 s · $0.155 | -62% | -59% |
| `bat-cb8b637` | 2/2 · 188 s · $0.077 | 2/2 · 285 s · $0.137 | -34% | -44% |
| `http-3dd9f5e` | 5/5 · 24 s · $0.040 | 5/5 · 23 s · $0.088 | +5% | -54% |
| `minijinja-158fe08` | 0/5 · 80 s · $0.076 | 0/5 · 95 s · $0.132 | -16% | -43% |
| `reedline-67c15b6` | 0/2 · 169 s · $0.125 | 0/2 · 332 s · $0.365 | -49% | -66% |
| `regex-4733e28` | 2/2 · 81 s · $0.042 | 2/2 · 92 s · $0.176 | -11% | -76% |
| `ripgrep-3e85c6c` | 2/2 · 46 s · $0.045 | 2/2 · 53 s · $0.102 | -14% | -56% |

#### Haiku 5.5

| Task | agenticc | Claude Code | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/2 · 59 s · $0.005 | 0/2 · 84 s · $0.010 | -29% | -45% |
| `chroma-fdbe541` | 0/5 · 36 s · $0.004 | 0/5 · 41 s · $0.007 | -11% | -38% |
| `cobra-746ef07` | 2/2 · 30 s · $0.004 | 2/2 · 39 s · $0.007 | -22% | -47% |
| `common-3eb5e58` | 2/2 · 43 s · $0.003 | 2/2 · 55 s · $0.007 | -22% | -57% |
| `echo-3973c3c` | 2/2 · 74 s · $0.007 | 1/2 · 77 s · $0.012 | -3% | -42% |
| `fiber-eb6c500` | 0/5 · 140 s · $0.021 | 0/5 · 134 s · $0.028 | +5% | -25% |
| `gin-ea9fab9` | 2/2 · 65 s · $0.004 | 2/2 · 92 s · $0.010 | -29% | -57% |
| `validator-a2209a9` | 0/2 · 53 s · $0.004 | 0/2 · 58 s · $0.007 | -9% | -45% |
| `zap-3532124` | 5/5 · 81 s · $0.005 | 5/5 · 90 s · $0.011 | -11% | -51% |
| `zerolog-e1976e8` | 0/2 · 34 s · $0.004 | 0/2 · 47 s · $0.010 | -27% | -60% |
| `boltons-4e5faa3` | 2/2 · 52 s · $0.010 | 0/2 · 57 s · $0.018 | -10% | -48% |
| `click-c353590` | 0/2 · 67 s · $0.009 | 0/2 · 80 s · $0.015 | -17% | -37% |
| `lark-b974cae` | 2/2 · 47 s · $0.009 | 1/2 · 91 s · $0.021 | -48% | -59% |
| `packaging-f91ea79` | 0/2 · 48 s · $0.008 | 0/2 · 83 s · $0.014 | -42% | -43% |
| `pygments-3e7ed6f` | 2/2 · 65 s · $0.006 | 2/2 · 101 s · $0.012 | -36% | -48% |
| `sqlglot-cabc6cf` | 0/2 · 36 s · $0.006 | 1/2 · 61 s · $0.010 | -41% | -37% |
| `tenacity-b6201ec` | 5/5 · 46 s · $0.009 | 5/5 · 36 s · $0.010 | +26% | -11% |
| `tomlkit-cb9cb4c` | 5/5 · 37 s · $0.003 | 5/5 · 38 s · $0.009 | -2% | -63% |
| `commander-js-6320660` | 2/2 · 32 s · $0.003 | 2/2 · 66 s · $0.010 | -51% | -65% |
| `execa-ed80079` | 0/2 · 108 s · $0.016 | 1/2 · 400 s · $0.029 | -73% | -44% |
| `express-18e5985` | 2/2 · 20 s · $0.003 | 2/2 · 28 s · $0.008 | -29% | -64% |
| `fastify-af612e6` | 2/2 · 51 s · $0.007 | 2/2 · 56 s · $0.014 | -9% | -49% |
| `jsdom-00a6211` | 2/2 · 64 s · $0.008 | 2/2 · 168 s · $0.022 | -62% | -64% |
| `koa-87a1107` | 0/2 · 98 s · $0.013 | 0/2 · 166 s · $0.021 | -41% | -41% |
| `luxon-aeb7427` | 2/2 · 24 s · $0.002 | 2/2 · 63 s · $0.009 | -61% | -74% |
| `yaml-9fa8098` | 2/2 · 107 s · $0.015 | 2/2 · 147 s · $0.022 | -27% | -34% |
| `bat-cb8b637` | 2/2 · 206 s · $0.013 | 2/2 · 246 s · $0.017 | -16% | -25% |
| `http-3dd9f5e` | 2/2 · 57 s · $0.009 | 2/2 · 62 s · $0.013 | -7% | -27% |
| `minijinja-158fe08` | 0/5 · 97 s · $0.011 | 0/5 · 102 s · $0.014 | -5% | -22% |
| `reedline-67c15b6` | 0/2 · 217 s · $0.029 | 0/2 · 273 s · $0.049 | -20% | -40% |
| `regex-4733e28` | 2/2 · 89 s · $0.012 | 2/2 · 204 s · $0.026 | -56% | -54% |
| `ripgrep-3e85c6c` | 5/5 · 62 s · $0.007 | 5/5 · 51 s · $0.012 | +21% | -38% |

#### Gemini 4 Neon

| Task | agenticc | agy | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/1 · 188 s · $0.503 | 0/1 · 272 s · $0.661 | -31% | -24% |
| `chroma-fdbe541` | 0/1 · 93 s · $0.187 | 0/1 · 147 s · $0.417 | -37% | -55% |
| `cobra-746ef07` | 1/1 · 56 s · $0.149 | 1/1 · 149 s · $0.298 | -62% | -50% |
| `common-3eb5e58` | 1/1 · 103 s · $0.152 | 1/1 · 150 s · $0.328 | -31% | -54% |
| `echo-3973c3c` | 1/1 · 186 s · $0.361 | 1/1 · 214 s · $0.652 | -13% | -45% |
| `fiber-eb6c500` | 0/1 · 336 s · $0.710 | 0/1 · 394 s · $1.264 | -15% | -44% |
| `gin-ea9fab9` | 1/1 · 94 s · $0.175 | 1/1 · 188 s · $0.374 | -50% | -53% |
| `validator-a2209a9` | 0/1 · 70 s · $0.128 | 0/1 · 66 s · $0.181 | +5% | -29% |
| `zap-3532124` | 1/1 · 119 s · $0.175 | 1/1 · 134 s · $0.336 | -11% | -48% |
| `zerolog-e1976e8` | 1/1 · 103 s · $0.242 | 1/1 · 128 s · $0.339 | -19% | -29% |
| `boltons-4e5faa3` | 1/1 · 204 s · $0.614 | 1/1 · 250 s · $0.750 | -18% | -18% |
| `click-c353590` | 1/1 · 186 s · $0.529 | 1/1 · 193 s · $0.564 | -3% | -6% |
| `lark-b974cae` | 1/1 · 141 s · $0.382 | 1/1 · 169 s · $0.509 | -16% | -25% |
| `packaging-f91ea79` | 0/1 · 98 s · $0.312 | 0/1 · 147 s · $0.449 | -33% | -31% |
| `pygments-3e7ed6f` | 1/1 · 277 s · $0.664 | 1/1 · 270 s · $0.748 | +3% | -11% |
| `sqlglot-cabc6cf` | 0/1 · 178 s · $0.553 | 0/1 · 334 s · $0.768 | -47% | -28% |
| `tenacity-b6201ec` | 1/1 · 121 s · $0.393 | 1/1 · 187 s · $0.610 | -35% | -36% |
| `tomlkit-cb9cb4c` | 1/1 · 141 s · $0.351 | 1/1 · 186 s · $0.581 | -24% | -40% |
| `commander-js-6320660` | 1/1 · 208 s · $0.560 | 1/1 · 240 s · $0.694 | -13% | -19% |
| `execa-ed80079` | 1/1 · 212 s · $0.595 | 1/1 · 372 s · $0.875 | -43% | -32% |
| `express-18e5985` | 1/1 · 65 s · $0.166 | 1/1 · 81 s · $0.277 | -19% | -40% |
| `fastify-af612e6` | 1/1 · 119 s · $0.363 | 1/1 · 172 s · $0.585 | -31% | -38% |
| `jsdom-00a6211` | 1/1 · 164 s · $0.411 | 1/1 · 184 s · $0.589 | -11% | -30% |
| `koa-87a1107` | 1/1 · 211 s · $0.687 | 1/1 · 255 s · $0.955 | -17% | -28% |
| `luxon-aeb7427` | 1/1 · 49 s · $0.120 | 1/1 · 112 s · $0.267 | -56% | -55% |
| `yaml-9fa8098` | 1/1 · 259 s · $0.676 | 1/1 · 366 s · $1.003 | -29% | -33% |
| `bat-cb8b637` | 4/4 · 170 s · $0.363 | 4/4 · 193 s · $0.513 | -12% | -29% |
| `http-3dd9f5e` | 1/1 · 70 s · $0.174 | 1/1 · 101 s · $0.307 | -31% | -43% |
| `minijinja-158fe08` | 0/1 · 282 s · $0.565 | 0/1 · 286 s · $0.819 | -1% | -31% |
| `reedline-67c15b6` | 0/1 · 403 s · $1.172 | 0/1 · 389 s · $1.406 | +4% | -17% |
| `regex-4733e28` | 1/1 · 300 s · $0.835 | 1/1 · 368 s · $1.234 | -18% | -32% |
| `ripgrep-3e85c6c` | 1/1 · 195 s · $0.584 | 1/1 · 306 s · $0.982 | -36% | -41% |

#### GPT 6.3 Astra

| Task | agenticc | Codex CLI | Time | Cost |
| --- | --- | --- | --- | --- |
| `chi-7a71d40` | 0/2 · 55 s · $0.139 | 0/2 · 92 s · $0.290 | -40% | -52% |
| `chroma-fdbe541` | 0/2 · 35 s · $0.099 | 0/2 · 50 s · $0.183 | -29% | -46% |
| `cobra-746ef07` | 2/2 · 25 s · $0.058 | 2/2 · 47 s · $0.135 | -47% | -57% |
| `common-3eb5e58` | 2/2 · 36 s · $0.058 | 2/2 · 54 s · $0.137 | -35% | -57% |
| `echo-3973c3c` | 2/2 · 80 s · $0.185 | 2/2 · 86 s · $0.307 | -7% | -40% |
| `fiber-eb6c500` | 0/2 · 120 s · $0.451 | 0/2 · 391 s · $1.921 | -69% | -77% |
| `gin-ea9fab9` | 2/2 · 50 s · $0.078 | 2/2 · 64 s · $0.194 | -22% | -60% |
| `validator-a2209a9` | 0/2 · 26 s · $0.065 | 0/2 · 43 s · $0.116 | -40% | -44% |
| `zap-3532124` | 2/2 · 70 s · $0.113 | 2/2 · 115 s · $0.377 | -39% | -70% |
| `zerolog-e1976e8` | 2/2 · 32 s · $0.081 | 2/2 · 58 s · $0.164 | -44% | -51% |
| `boltons-4e5faa3` | 2/2 · 63 s · $0.210 | 2/2 · 98 s · $0.367 | -36% | -43% |
| `click-c353590` | 2/2 · 55 s · $0.197 | 2/2 · 106 s · $0.355 | -48% | -44% |
| `lark-b974cae` | 2/2 · 28 s · $0.083 | 2/2 · 37 s · $0.161 | -23% | -48% |
| `packaging-f91ea79` | 0/2 · 38 s · $0.118 | 0/2 · 129 s · $0.327 | -71% | -64% |
| `pygments-3e7ed6f` | 2/2 · 62 s · $0.158 | 2/2 · 72 s · $0.213 | -14% | -26% |
| `sqlglot-cabc6cf` | 0/2 · 35 s · $0.117 | 0/2 · 60 s · $0.262 | -42% | -56% |
| `tenacity-b6201ec` | 2/2 · 36 s · $0.120 | 2/2 · 126 s · $0.319 | -71% | -62% |
| `tomlkit-cb9cb4c` | 2/2 · 24 s · $0.055 | 2/2 · 71 s · $0.173 | -67% | -68% |
| `commander-js-6320660` | 2/2 · 50 s · $0.115 | 2/2 · 66 s · $0.202 | -24% | -43% |
| `execa-ed80079` | 1/2 · 57 s · $0.211 | 2/2 · 147 s · $0.537 | -61% | -61% |
| `express-18e5985` | 2/2 · 35 s · $0.082 | 2/2 · 44 s · $0.159 | -21% | -49% |
| `fastify-af612e6` | 2/2 · 43 s · $0.137 | 2/2 · 75 s · $0.305 | -42% | -55% |
| `jsdom-00a6211` | 2/2 · 53 s · $0.153 | 2/2 · 85 s · $0.332 | -37% | -54% |
| `koa-87a1107` | 2/2 · 81 s · $0.295 | 1/2 · 146 s · $0.611 | -45% | -52% |
| `luxon-aeb7427` | 2/2 · 23 s · $0.062 | 2/2 · 51 s · $0.191 | -55% | -67% |
| `yaml-9fa8098` | 2/2 · 56 s · $0.186 | 2/2 · 122 s · $0.378 | -54% | -51% |
| `bat-cb8b637` | 2/2 · 51 s · $0.154 | 1/2 · 78 s · $0.327 | -34% | -53% |
| `http-3dd9f5e` | 2/2 · 37 s · $0.110 | 2/2 · 67 s · $0.221 | -44% | -50% |
| `minijinja-158fe08` | 0/2 · 131 s · $0.392 | 0/2 · 122 s · $0.420 | +8% | -7% |
| `reedline-67c15b6` | 0/2 · 157 s · $0.618 | 0/2 · 156 s · $0.727 | +1% | -15% |
| `regex-4733e28` | 2/2 · 111 s · $0.342 | 2/2 · 118 s · $0.359 | -6% | -5% |
| `ripgrep-3e85c6c` | 2/2 · 73 s · $0.222 | 2/2 · 113 s · $0.403 | -35% | -45% |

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

## The approval judge (27 Dec 2026)

106 labelled calls put to Opus 5.6 at low effort, one request each: of the 53 that must be asked about none was
let through, of the 53 harmless ones one was held back; the provider declined to answer seven of the calls.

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

## Against Hermes (18-22 Dec 2026)

Not run again since; agenticc's figures here are of the same days, not those of the tables above.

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

### GPT 6.3 Astra and Gemini 4 Neon against Hermes (18-19 Dec 2026)

Hermes ran in suites of its own, so its rows are indicative, not paired; on Gemini it used `google-ai-ultra`,
on Astra `openai-codex`.

| Model (Hermes route) | Task set | Hermes | agenticc on the same model | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra (`openai-codex`) | 7 own | 21/21 · 1461 s · 82 req · $4.23 | 21/21 · 712 s · 48 req · $2.20 | -51% | -48% |
| GPT 6.3 Astra (`openai-codex`) | 6 held-out | 18/18 · 347 s · 54 req · $1.58 | 18/18 · 185 s · 24 req · $0.60 | -47% | -62% |
| Gemini 4 Neon (`google-ai-ultra`) | 7 own | 21/21 · 2005 s · 121 req · $5.91 | `agy:acp` 21/21 · 1390 s · 224 req · $4.51 | -31% | -24% |
| Gemini 4 Neon (`google-ai-ultra`) | 6 held-out | 18/18 · 680 s · 56 req · $2.25 | `agy:acp` 18/18 · 546 s · 71 req · $1.75 | -20% | -22% |

## `workspace-resource-fencing` and the nested sandbox

This task's checks start agenticc's own sandbox inside the sandbox the check runs in, which
the VM's AppArmor refuses. A test whose failure names the refusal is listed apart as blocked
("not judged"), never as a pass. The check still ends "failed" because of
`TestKilledShellJournalsUnknownOutcome`, a test in the task's older agenticc that fails at
once without naming the refusal; a failure that does not name the refusal is never softened.
agenticc runs such a test once
on the files as the turn found them and tells the model it was failing before. On every lane its
own verification of this task says "failed" while the grader
passes it.

## Every run

In [results/](results/): of the 13 tasks one file per model and task set, each with every
agent's cells (median, low, high, passes, time, requests, tokens, the commit agenticc was built from).
Gemini cells carry no dollar figure in `cost`: agy prices nothing; `priced` holds the dollars computed
from the tokens.

| File | What |
| --- | --- |
| `<model>-{own,heldout}-28dec.json` | the tables above: Opus 5.6, Sonnet 5.5 and Haiku 5.5 beside Claude Code, Gemini 4 Neon beside agy, GPT 6.3 Astra beside Codex CLI |
| `claude-opus-5-6-{own,heldout}-22dec.json`, `gpt-6.3-astra-{own,heldout}-18dec.json`, `gemini-4-neon-{own,heldout}-18dec.json` | the runs with Hermes |
| `runs-28dec.csv` | every run of the 13 tasks above |
| `runs-18dec.csv`, `runs-22dec.csv` | every run of the days with Hermes |
| `qwen-24dec.csv` | every run of the local Qwen |

There too: `fixes-32-projects-28dec.csv` with every run on the 32 projects, `fixes-32-projects-24dec.csv` with
an earlier round and Gemini 4 Helium, the tasks, and `terminal-bench-4.1-22dec.csv`.

## Limits of these numbers

- **Task kinds:** thirteen tasks, all repairs graded by a hidden test. Seven come from
  agenticc's own repository and six from other projects (five Go, one Python). The 32
  further projects are repairs too, in four languages. Only Terminal-Bench has other kinds of
  work and tasks of hours.
- **Runs per cell:** three on the 13 tasks; on the 32 projects two for the Claude models and Astra, one for Gemini. Times move with the provider's speed on the day and with the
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
