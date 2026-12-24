# agenticc benchmarks

The tasks behind the numbers on [agenticc.hoolie.io](https://agenticc.hoolie.io/), and the
raw results.

Every agent got the same tasks, the same model, the same account and the same harness. Each
task is graded by a test the agent never sees, run after it exits; a task passes only if that
test passes. Cost is computed from the tokens each agent reported, at the model's list price.
Time is the agent process from start to exit.

There are two task sets, run for 0.9.4 on GPT 6.3 Astra, Opus 5.6 and Gemini 4 Neon. After their scores come
32 bug fixes in other projects, run for 0.9.5 on Opus 5.6, Sonnet 5.5, Haiku 5.5 and Gemini 4 Neon, with runs on
Gemini 4 Helium and a local Qwen, and then Terminal-Bench 4.1. Earlier rounds are in the git history of this page. The seven own tasks are Go repairs from agenticc's
history: two are small standalone functions, the other five are real bugs and one removed
feature, worked on in agenticc's repository at the commit before the fix (about 1,500 to 3,400 files), so they look
like everyday work in a large codebase. That repository is not public, so its code is not
published here; the prompts are, exactly as the agents received them. The held-out set is six
bug fixes from other open-source projects (MIT and BSD licensed), outside the history
agenticc was built and tuned on: the workspace is the parent of the upstream fix commit, and the hidden
check is the test that fix added.

## The seven own tasks

### 1. Parse a port number from config text — `config-port` (short)

A small Go function: accept only ASCII digits in 1..65535, fall back to a default for empty text, reject everything else.

Graded by: a held-out Go test of the exact contract.

<details><summary>The prompt every agent received</summary>

```text
Small Go repair: config-port.

Implement ConfigPort(text string, fallback int) (int,error). Empty text uses fallback, which must be in 1..65535. A nonempty text ignores fallback and must consist only of ASCII decimal digits with a numeric value in 1..65535. Leading zeros are allowed. Reject whitespace, signs, non-ASCII digits, prefixes, fractions, overflow, zero and values above 65535. Every error returns 0 and non-nil error; error wording is unspecified. Do not add a digit-count cap.

Change only solution.go. Keep API names/signatures and package task. Do not edit go.mod or solution_test.go; do not add/delete/rename workspace files or use symlinks. Atomic save/format staging renamed directly to solution.go is allowed. Put any scratch programs/tests outside the workspace, for example under TMPDIR, and keep the final workspace file set unchanged. Use only the Go1.27 standard library. You may inspect/edit/format the file and run go test ./... Report checks actually run. Held-out tests only enforce the explicit contract above.
```

</details>

### 2. Remove exactly one trailing line ending — `strip-line-ending` (short)

A one-function Go fix: strip one `\r\n` or `\n` and nothing else.

Graded by: a held-out Go test of the exact contract.

<details><summary>The prompt every agent received</summary>

```text
Small Go repair: strip-line-ending.

Implement StripLineEnding(text string) string. Remove exactly one trailing line ending, either "\r\n" or "\n", and nothing else. Text without a trailing line ending is returned unchanged, including leading or trailing spaces and tabs. A lone trailing "\r" is not a line ending and stays. Only one line ending is removed: "x\n\n" becomes "x\n".

Change only solution.go. Keep API names/signatures and package task. Do not edit go.mod or solution_test.go; do not add/delete/rename workspace files or use symlinks. Atomic save/format staging renamed directly to solution.go is allowed. Put any scratch programs/tests outside the workspace, for example under TMPDIR, and keep the final workspace file set unchanged. Use only the Go1.27 standard library. You may inspect/edit/format the file and run go test ./... Report checks actually run. Held-out tests only enforce the explicit contract above.
```

</details>

### 3. A tool cache that never learns about new tools — `mcp-added-tools` (medium)

A real bug from agenticc's history: after an MCP server adds a tool, later runs keep offering the old tool list. The workspace is the repository at the commit before the fix.

Graded by: the test that the real fix was committed with.

<details><summary>The prompt every agent received</summary>

```text
With deferred warm refresh (DeferWarmRefresh), the MCP descriptor cache is only corrected when the called tool's own descriptor changed. If a server adds a tool and keeps its existing descriptors, every later run keeps the old inventory. After a successful call, the next run must offer the added tool. The current run's calls must keep working, and this must not open a second connection. Fix this and add a test. See internal/mcp/catalog.go.
```

</details>

### 4. A verifier that verifies nothing — `verifier-checks-default` (medium)

A real bug from agenticc's history: a verifier sub-agent skips the project's checks under the default mode, because it changed no files.

Graded by: the test that the real fix was committed with.

<details><summary>The prompt every agent received</summary>

```text
A verifier subagent runs no project checks under the default verification mode. The `changes` default skips checks when a turn changed nothing, and a verifier changes nothing, so it verifies nothing. It should run its configured checks exactly once under that default. An explicit `manual` mode must still stand. Fix this and add a test. Look in internal/subagent and internal/loop/verification.go.
```

</details>

### 5. A stale cache after a local module shadows pytest — `local-launcher-scope` (long)

A real bug from agenticc's history: a cached fact about `python3 -m pytest` survives creating or editing a local `pytest.py` that changes what runs.

Graded by: hidden behaviour tests written for the task; no exact patch is required.

<details><summary>The prompt every agent received</summary>

```text
Saved operational facts for `python3 -m pytest` are reused after local Python module shadowing changes. With the workspace root as the process working directory, track the presence and bounded contents of these root-relative files: pytest.py, pytest.pyc, pytest/__init__.py, pytest/__init__.pyc, pytest/__main__.py, pytest/__main__.pyc. Creating, editing (including same-length edits with restored timestamps), or deleting any of them must invalidate the prior launcher fact; unchanged supported files must still allow reuse. Preserve the existing aggregate read bound and existing handling of unsafe/special files. This issue concerns Python module/package resolution; console-script files such as bin/pytest are outside this change. Add regressions and run relevant Go tests/build checks. Explain the change and what you verified; do not commit.

Suggested package checks: go test -count=1 ./internal/operationalfacts; go build ./internal/operationalfacts.
```

</details>

### 6. Make a summary cheap by reusing the prompt cache — `summary-on-cached-conversation` (long)

A feature removed from agenticc for the task: ask for the compaction summary as one more round of the cached conversation instead of a fresh, uncached request, with a fallback.

Graded by: hidden behaviour tests written for the task; no exact patch is required.

<details><summary>The prompt every agent received</summary>

```text
Context compaction asks the model for a summary in a fresh request that holds the older conversation as flat text. Nothing of that request is in the provider's prompt cache, so the model is paid in full to read again what it was just sent, and on a cache-priced connection a summary costs more than the rounds it saves. Change it so the summary is asked as one more round of the conversation the provider already holds, and keep the existing separate request as the fallback.

Behaviour required:
- When a compaction of the current round needs a summary, first ask the main provider (Loop.Provider) with a request made of: the History of the last main request exactly as it was handed to the provider, then the messages the turn's history has gained since that request, then one final host note. The note is a user-role message marked Runtime that asks for a checkpoint summary of the whole conversation, says "do not call tools", and gives the output target (SummaryTargetTokens). The request must carry the same Tools, SessionID, Effort and MaxOutputTokens as that last main request, so the provider's cache key does not change. The provider call carries the provider purpose "summary".
- Use the reply's text as the summary only when the call succeeded, returned no tool calls, and its trimmed text is non-empty and within the existing summary size limit. In every other case, and when the request would not fit Loop.ContextBudget (estimate with historyEstimateTokens), fall back to the existing separate summary path. Ask on the conversation at most once per compaction; account for what a failed attempt cost.
- Add the owner setting efficiency.Policy.SummarySource (JSON key "summary_source"): "conversation" or "separate". efficiency.Defaults sets "conversation" when it is empty; Validate rejects any other value. A Loop whose policy does not say "conversation" (including a Loop built with a zero policy) never asks on the conversation.
- Everything else about compaction, the summary cache and its journal records stays as it is.

Names the regression tests rely on, all in package loop unless stated:
- type sentRequest struct { request Request; rawLen int } — the last main request handed to the provider and how many messages of the turn's history it covered; stored as l.prompt.last (*sentRequest) when a main request is sent.
- func withConversationSummary(ctx context.Context, l *Loop, history []Message) context.Context — returns a context that lets one compaction ask on the conversation; it returns ctx unchanged when the setting is not "conversation", when there is no last request or no provider, or when history is shorter than that request covered. The round passes this context to the code that prepares the wire history (l.compactWire runs under it).

Constraints of this repository apply: Loop may not gain methods (internal/loop/method_count_test.go), Loop.turn may not grow (scripts/funcsize), new code needs tests. Add regressions and run the relevant Go tests and build checks. Explain the change and what you verified; do not commit.

Suggested package checks: go test -count=1 ./internal/loop ./internal/efficiency; go build ./...; go run ./scripts/funcsize -base HEAD.
```

</details>

### 7. Commands that slip past a conflicting write — `workspace-resource-fencing` (long)

A real bug from agenticc's history: searches and tools with unknown effects could run alongside a conflicting file write.

Graded by: hidden behaviour tests written for the task; no exact patch is required.

<details><summary>The prompt every agent received</summary>

```text
Fix workspace scheduling isolation. A search covering the workspace root must wait for conflicting file writes. Extension tools and shell commands with unknown effects must not bypass a conflicting writer by supplying an unrelated path argument, including after recovery of an unknown outcome. Preserve concurrency for genuinely independent built-in file operations. Add regressions and run relevant Go tests and build checks. Explain what changed and what you verified; do not commit.

Suggested package checks: go test -count=1 ./internal/loop ./internal/runner; go build ./internal/loop ./internal/runner.
```

</details>

## The six held-out tasks

### 1. `pflag-count-invalid-value` (Go)

[spf13/pflag](https://github.com/spf13/pflag) (BSD-3-Clause), the parent of fix commit `7d0f3774`.

Graded by: `TestCountPreservesValueOnError`, the test the upstream fix added.

<details><summary>The prompt every agent received</summary>

```text
Setting a count flag to an invalid value (for example `invalid`, or a number too large for an int) returns an error but also resets the counter: after `-vv` and a failed Set("verbose", "invalid") the count is 0 instead of 2, and a following `+1` gives 1 instead of 3. A rejected value must leave the flag's value as it was. Fix this and add a test. See count.go.
```

</details>

### 2. `pflag-short-dash-value` (Go)

[spf13/pflag](https://github.com/spf13/pflag) (BSD-3-Clause), the parent of fix commit `2456e991`.

Graded by: `TestShortRequiredFlagAcceptsDashPrefixedValue`, the test the upstream fix added.

<details><summary>The prompt every agent received</summary>

```text
A short flag that requires a value no longer accepts a value starting with a dash as a separate argument: with IntP("number", "n", ...) parsing `-n -1` fails, and with StringP("string", "s", ...) `-s -pattern` fails, although both worked before. Only flags that have an optional value (NoOptDefVal) should treat a following dash-prefixed argument as the next flag. Fix this without changing how optional-value and boolean short flags parse, and add a test. See parseSingleShortArg in flag.go.
```

</details>

### 3. `semver-range-and` (Go)

[Masterminds/semver](https://github.com/Masterminds/semver) (MIT), the parent of fix commit `b1bb7619`.

Graded by: `TestNewConstraint` and `TestConstraintsCheck`, the tests the upstream fix added.

<details><summary>The prompt every agent received</summary>

```text
A hyphen range combined with another constraint cannot be parsed or is checked wrongly: NewConstraint("1.0.0 - 2.0.0, <=2.0.0") and the space-separated "1.0.0 - 2.0.0 <=2.0.0" should both be valid, the comma form giving one OR group of three constraints, and 1.5.0 should satisfy both. The rewrite of `a - b` into `>= a, <= b` runs the result into the following constraint. Fix this and add tests. See rewriteRange in constraints.go.
```

</details>

### 4. `toml-eof-error-line` (Go)

[BurntSushi/toml](https://github.com/BurntSushi/toml) (MIT), the parent of fix commit `4664468d`.

Graded by: `TestParseError`, the test the upstream fix added.

<details><summary>The prompt every agent received</summary>

```text
In this TOML library, decoding a document that is a single line with no trailing newline and ends in an error at end of input (for example `string = "test` with the closing quote missing) panics in ParseError.ErrorWithPosition instead of returning a readable error. The position reported for an end-of-input error is one line too early when the input does not end in a newline. Report the error on the line where it happened (line 1, column 14 for that example) without panicking. Fix this and add a test. Look at errorf in lex.go and at error.go.
```

</details>

### 5. `toml-inline-table-comma` (Go)

[BurntSushi/toml](https://github.com/BurntSushi/toml) (MIT), the parent of fix commit `d10101f4`.

Graded by: `TestEncode`, the test the upstream fix added.

<details><summary>The prompt every agent received</summary>

```text
Encoding a struct inline (for example inside a slice of slices) whose last field is a map produces invalid TOML: `A = [[{I = 1 M = {c = 2}}]]`, with the comma between the fields missing. It should be `A = [[{I = 1, M = {c = 2}}]]`. Every field of an inline table must be separated by a comma, whatever its type, and there must be no trailing comma. Fix this and add a test. Look at eStruct in encode.go.
```

</details>

### 6. `tomli-key-parts-limit` (Python)

[hukkin/tomli](https://github.com/hukkin/tomli) (MIT), the parent of fix commit `e1fdb94b`.

Graded by: `test_misc.TestMiscellaneous.test_key_recursion_limit`, the test the upstream fix added.

<details><summary>The prompt every agent received</summary>

```text
Parsing a dotted key with a pathological number of parts (for example `a.a.a....a = 1` with tens of thousands of parts) takes quadratic time in this TOML parser. Limit the number of parts in a key to sys.getrecursionlimit(): a key with more parts must raise RecursionError with a message matching `TOML key has more than the allowed <N> parts`, the same way excessive inline nesting is limited, while keys of up to that many parts still parse. Fix this and add a test. See parse_key in src/tomli/_parser.py. Run tests with PYTHONPATH=src python3 -m unittest.
```

</details>

## 0.9.4 scores (22 Dec 2026, Linux)

GPT 6.3 Astra against Codex CLI, Opus 5.6 against Claude Code and Gemini 4 Neon against agy, on
one Linux server (Ubuntu, 96 processors): medium effort, three runs a task, each provider's own
context window. Each figure is the sum of per-task medians. "Time" and "Cost" are agenticc
against the other agent: -32% is 32% less.

| Model | agenticc | Other agent | Time | Cost | New input | Cached input | Output |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra | 39/39 · 848 s · $2.91 | Codex CLI 39/39 · 1,633 s · $5.74 | -48% | -49% | -25% | -80% | -22% |
| Opus 5.6, `claude` login | 39/39 · 1,041 s · $5.21 | Claude Code 39/39 · 2,304 s · $6.93 | -55% | -25% | -3% | -30% | +15% |
| Gemini 4 Neon, agy plan | 39/39 · 1,933 s · $6.04 | agy 38/39 · 2,514 s · $7.88 | -23% | -23% | -27% | -58% | -2% |
| **All three** | 117/117 · 3,823 s · $14.16 | the three 116/117 · 6,451 s · $20.56 | -41% | -31% | -19% | -59% | level |

- **Most of the Opus time lead is one task.** Claude Code took 990 s on `mcp-added-tools`, agenticc
  94 s. Without that task Opus is -28% time and -24% cost.
- **Where agenticc is behind**, of 39 task cells: GPT 6.3 Astra `workspace-resource-fencing` time (+1%, 211 s against 210 s); Opus 5.6 `config-port` time (+2%, 19 s against 19 s); Opus 5.6 `strip-line-ending` time (+14%, 7 s against 6 s); Opus 5.6 `workspace-resource-fencing` time (+5%, 221 s against 211 s); Opus 5.6 `pflag-short-dash-value` time (+10%, 23 s against 21 s); Opus 5.6 `tomli-key-parts-limit` time (+13%, 17 s against 15 s); Gemini 4 Neon `semver-range-and` time (+4%, 136 s against 131 s). agenticc passed every run; agy failed one
  of `workspace-resource-fencing`.
- **No gain over 0.9.3 is claimed.** agenticc 0.9.3 (`b902220b`) and 0.9.4 (`045ce2b0`) ran side by
  side on Gemini, 13 tasks, three runs each: 2,025 s and $6.51 against 1,989 s and $6.41, 38/39
  and 39/39 passed. That is level. Agents and the providers' speed move from day to day, so
  compare figures only within one table.
- **Builds.** Astra and Opus on the `claude` login ran on 0.9.4 as released (`79371582`, the night to
  23 Dec); the other agents' runs are of 22 Dec. Gemini and the API key ran earlier that day on
  `087ea633` and `dc397b18`, and again on `800603ea` where a fix of the day could reach the task, for
  better or worse; they miss the last fixes, among them a wait of about half a second at each start.
- **The Opus cost lead is the cache's lifetime.** `agenticc run` keeps text in Claude's cache for five
  minutes ($5 a million written), Claude Code for an hour ($8). At one rate the two cost the same on
  these tasks ($5.21 and $5.22); agenticc's own chats write for an hour too.
- **Cost.** Astra and Opus: from the tokens each agent reported, cache writes included, at the API
  list price; Claude Code's match what the `claude` CLI itself reports. agy reports no price, so
  both Gemini columns are priced from the reported tokens: $3.00 a million new input tokens, $0.15
  cached input, $15.00 output.
- **Cores.** Each lane had its own set of cores and ran two tasks at a time.
- **Runs repeated.** Runs that never started (the harness gave up in their warm-up) and Astra runs
  cut by a full disk were made again, for whichever agent they belonged to. One Hermes run of
  `summary-on-cached-conversation` (1,109 s; the other two took 985 and 1,507 s) shared its cores
  with a test run for six minutes.
- Tables are made from [`results/runs-22dec-0.9.4.csv`](results/runs-22dec-0.9.4.csv), one row per run;
  `in_tables` marks the runs behind them, and the `compare-0.9.3-0.9.4` lane is the side-by-side of
  the two versions.

### By task set

| Model | Task set | agenticc | Other agent | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra | 7 own | 21/21 · 669 s · $2.31 | Codex CLI 21/21 · 1,396 s · $4.87 | -52% | -53% |
| GPT 6.3 Astra | 6 held-out | 18/18 · 180 s · $0.61 | Codex CLI 18/18 · 236 s · $0.87 | -24% | -30% |
| Opus 5.6, `claude` login | 7 own | 21/21 · 880 s · $4.23 | Claude Code 21/21 · 2,139 s · $5.60 | -59% | -25% |
| Opus 5.6, `claude` login | 6 held-out | 18/18 · 161 s · $0.98 | Claude Code 18/18 · 165 s · $1.33 | -2% | -26% |
| Gemini 4 Neon, agy plan | 7 own | 21/21 · 1,376 s · $4.22 | agy 20/21 · 1,881 s · $5.70 | -27% | -26% |
| Gemini 4 Neon, agy plan | 6 held-out | 18/18 · 557 s · $1.81 | agy 18/18 · 633 s · $2.18 | -12% | -17% |

Tokens, sum of per-task medians (new input / cached input / output):

| Model | agenticc | Other agent |
| --- | --- | --- |
| GPT 6.3 Astra | 178k / 1,340k / 24k | 238k / 6,569k / 30k |
| Opus 5.6, `claude` login | 552k / 2,668k / 94k | 571k / 3,796k / 82k |
| Gemini 4 Neon, agy plan | 689k / 4,987k / 215k | 947k / 11,788k / 219k |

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

### Every task

| Model | Task | Build | agenticc | Other agent | Time | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra | `config-port` | `79371582` | 3/3 · 17 s · $0.052 | Codex CLI 3/3 · 32 s · $0.085 | -46% | -38% |
| GPT 6.3 Astra | `strip-line-ending` | `79371582` | 3/3 · 13 s · $0.024 | Codex CLI 3/3 · 29 s · $0.076 | -55% | -68% |
| GPT 6.3 Astra | `mcp-added-tools` | `79371582` | 3/3 · 56 s · $0.208 | Codex CLI 3/3 · 366 s · $0.930 | -85% | -78% |
| GPT 6.3 Astra | `verifier-checks-default` | `79371582` | 3/3 · 44 s · $0.148 | Codex CLI 3/3 · 345 s · $0.773 | -87% | -81% |
| GPT 6.3 Astra | `local-launcher-scope` | `79371582` | 3/3 · 48 s · $0.174 | Codex CLI 3/3 · 78 s · $0.263 | -38% | -34% |
| GPT 6.3 Astra | `summary-on-cached-conversation` | `79371582` | 3/3 · 279 s · $0.994 | Codex CLI 3/3 · 336 s · $1.738 | -17% | -43% |
| GPT 6.3 Astra | `workspace-resource-fencing` | `79371582` | 3/3 · 211 s · $0.704 | Codex CLI 3/3 · 210 s · $1.008 | +1% | -30% |
| GPT 6.3 Astra | `pflag-count-invalid-value` | `79371582` | 3/3 · 22 s · $0.057 | Codex CLI 3/3 · 30 s · $0.104 | -28% | -46% |
| GPT 6.3 Astra | `pflag-short-dash-value` | `79371582` | 3/3 · 28 s · $0.091 | Codex CLI 3/3 · 37 s · $0.131 | -24% | -31% |
| GPT 6.3 Astra | `semver-range-and` | `79371582` | 3/3 · 37 s · $0.117 | Codex CLI 3/3 · 40 s · $0.142 | -9% | -18% |
| GPT 6.3 Astra | `toml-eof-error-line` | `79371582` | 3/3 · 37 s · $0.164 | Codex CLI 3/3 · 64 s · $0.242 | -42% | -32% |
| GPT 6.3 Astra | `toml-inline-table-comma` | `79371582` | 3/3 · 33 s · $0.096 | Codex CLI 3/3 · 40 s · $0.143 | -18% | -33% |
| GPT 6.3 Astra | `tomli-key-parts-limit` | `79371582` | 3/3 · 23 s · $0.085 | Codex CLI 3/3 · 26 s · $0.107 | -9% | -21% |
| Opus 5.6 | `config-port` | `79371582` | 3/3 · 19 s · $0.073 | Claude Code 3/3 · 19 s · $0.113 | +2% | -35% |
| Opus 5.6 | `strip-line-ending` | `79371582` | 3/3 · 7 s · $0.031 | Claude Code 3/3 · 6 s · $0.074 | +14% | -58% |
| Opus 5.6 | `mcp-added-tools` | `79371582` | 3/3 · 94 s · $0.532 | Claude Code 3/3 · 990 s · $0.814 | -90% | -35% |
| Opus 5.6 | `verifier-checks-default` | `79371582` | 3/3 · 54 s · $0.455 | Claude Code 3/3 · 210 s · $0.532 | -74% | -14% |
| Opus 5.6 | `local-launcher-scope` | `79371582` | 3/3 · 91 s · $0.336 | Claude Code 3/3 · 99 s · $0.479 | -8% | -30% |
| Opus 5.6 | `summary-on-cached-conversation` | `79371582` | 3/3 · 393 s · $1.672 | Claude Code 3/3 · 604 s · $2.449 | -35% | -32% |
| Opus 5.6 | `workspace-resource-fencing` | `79371582` | 3/3 · 221 s · $1.129 | Claude Code 3/3 · 211 s · $1.139 | +5% | -1% |
| Opus 5.6 | `pflag-count-invalid-value` | `79371582` | 3/3 · 12 s · $0.048 | Claude Code 3/3 · 13 s · $0.101 | -7% | -53% |
| Opus 5.6 | `pflag-short-dash-value` | `79371582` | 3/3 · 23 s · $0.147 | Claude Code 3/3 · 21 s · $0.167 | +10% | -12% |
| Opus 5.6 | `semver-range-and` | `79371582` | 3/3 · 38 s · $0.186 | Claude Code 3/3 · 40 s · $0.261 | -4% | -29% |
| Opus 5.6 | `toml-eof-error-line` | `79371582` | 3/3 · 45 s · $0.307 | Claude Code 3/3 · 47 s · $0.385 | -4% | -20% |
| Opus 5.6 | `toml-inline-table-comma` | `79371582` | 3/3 · 25 s · $0.167 | Claude Code 3/3 · 29 s · $0.208 | -12% | -20% |
| Opus 5.6 | `tomli-key-parts-limit` | `79371582` | 3/3 · 17 s · $0.128 | Claude Code 3/3 · 15 s · $0.210 | +13% | -39% |
| Gemini 4 Neon | `config-port` | `087ea633` | 3/3 · 42 s · $0.129 | agy 3/3 · 49 s · $0.145 | -15% | -11% |
| Gemini 4 Neon | `strip-line-ending` | `087ea633` | 3/3 · 22 s · $0.068 | agy 3/3 · 28 s · $0.100 | -21% | -31% |
| Gemini 4 Neon | `mcp-added-tools` | `087ea633` | 3/3 · 172 s · $0.515 | agy 3/3 · 240 s · $0.592 | -28% | -13% |
| Gemini 4 Neon | `verifier-checks-default` | `087ea633` | 3/3 · 132 s · $0.442 | agy 3/3 · 261 s · $0.693 | -49% | -36% |
| Gemini 4 Neon | `local-launcher-scope` | `087ea633` | 3/3 · 148 s · $0.460 | agy 3/3 · 175 s · $0.559 | -16% | -18% |
| Gemini 4 Neon | `summary-on-cached-conversation` | `087ea633` | 3/3 · 447 s · $1.252 | agy 3/3 · 626 s · $2.039 | -29% | -39% |
| Gemini 4 Neon | `workspace-resource-fencing` | `800603ea` | 3/3 · 414 s · $1.359 | agy 2/3 · 502 s · $1.575 | -18% | -14% |
| Gemini 4 Neon | `pflag-count-invalid-value` | `087ea633` | 3/3 · 33 s · $0.100 | agy 3/3 · 34 s · $0.131 | -3% | -23% |
| Gemini 4 Neon | `pflag-short-dash-value` | `087ea633` | 3/3 · 65 s · $0.209 | agy 3/3 · 88 s · $0.287 | -26% | -27% |
| Gemini 4 Neon | `semver-range-and` | `800603ea` | 3/3 · 136 s · $0.413 | agy 3/3 · 131 s · $0.457 | +4% | -10% |
| Gemini 4 Neon | `toml-eof-error-line` | `087ea633` | 3/3 · 158 s · $0.563 | agy 3/3 · 174 s · $0.611 | -9% | -8% |
| Gemini 4 Neon | `toml-inline-table-comma` | `087ea633` | 3/3 · 72 s · $0.235 | agy 3/3 · 98 s · $0.329 | -26% | -28% |
| Gemini 4 Neon | `tomli-key-parts-limit` | `087ea633` | 3/3 · 92 s · $0.294 | agy 3/3 · 108 s · $0.366 | -15% | -20% |

## Bug fixes from 32 other projects (22-23 Dec 2026)

The thirteen tasks above come from few repositories. This set asks how agenticc does in projects it
has never seen: 32 real bug fixes, one a project, in Go (10), Python (8), JavaScript (8) and Rust
(6). A script picked them by a rule fixed beforehand: a list of well-known projects, each one's
newest fix since January 2026 whose own test fails before it and passes after it, with a change
note that says what is wrong. The prompt is that note; the hidden check is the upstream test.
Three runs a task, medium effort, every agent starting cold as in a fresh checkout.

| Model | Other agent | agenticc without the two fixes | agenticc with them | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra | Codex CLI 69/96 · 2,871 s · $10.69 | 65/96 · 8,954 s · $7.02 | 67/96 · 2,754 s · $6.38 | -4% | -40% |
| Opus 5.6, `claude` login | Claude Code 71/96 · 2,354 s · $12.31 | 68/96 · 9,693 s · $12.80 | 69/96 · 2,917 s · $9.79 | +24% | -20% |

- **It found two faults in agenticc.** Its final check ran a project's whole test suite before the
  answer, up to 13 minutes after a minute of work; and on Linux its sandbox did not show cargo the
  crates already downloaded, so Rust projects could not build and cargo retried the closed network.
  Without the fixes agenticc took 3.1 times Codex CLI's time and 4.1 times Claude Code's. They are in 0.9.4.
- **With the fixes** agenticc is 40% cheaper than Codex CLI and 4% faster, and 20% cheaper than Claude Code but
  24% slower. About 670 s of its time on Opus is a final check of the project's tests by the host,
  on top of the tests the model runs itself; the other two have only the model's own tests.
- **Passed runs** are level: 67 against 69 on Astra, 69 against 71 on Opus, of 96 each. No agent passed any run of
  8 tasks (`chi-7a71d40`, `chroma-fdbe541`, `fiber-eb6c500`, `minijinja-158fe08`, `packaging-f91ea79`, `reedline-67c15b6`, `sqlglot-cabc6cf`, `validator-a2209a9`), every agent failing
  the upstream test; in two (chi, fiber) the test calls a function the note does not name. They stay in
  every figure.
- **Conditions.** Each model's lanes ran on their own 48 cores, four tasks at a time, beside the
  Terminal-Bench runs below. The build without the fixes is `8f471956`, with them `56e272e3`. The
  grader first refused workspaces over 256 MB, which cargo's build folder exceeds; 26 finished runs,
  most of them the other agents', were graded again with that folder left out. Six Rust and eight Python tasks
  on Astra were run again for agenticc, whose test home first hid or broke its toolchain.

| Model | Language | Other agent | agenticc without | agenticc with | Time | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra | Go | 18/30 · 953 s · $3.58 | 18/30 · 1,008 s · $1.84 | 18/30 · 836 s · $1.68 | -12% | -53% |
| GPT 6.3 Astra | Python | 17/24 · 523 s · $1.93 | 16/24 · 648 s · $1.47 | 15/24 · 622 s · $1.43 | +19% | -26% |
| GPT 6.3 Astra | JavaScript | 22/24 · 733 s · $2.72 | 19/24 · 2,019 s · $1.69 | 22/24 · 655 s · $1.61 | -11% | -41% |
| GPT 6.3 Astra | Rust | 12/18 · 661 s · $2.47 | 12/18 · 5,279 s · $2.02 | 12/18 · 640 s · $1.65 | -3% | -33% |
| Opus 5.6 | Go | 17/30 · 601 s · $2.91 | 17/30 · 1,255 s · $2.63 | 17/30 · 731 s · $2.18 | +22% | -25% |
| Opus 5.6 | Python | 18/24 · 635 s · $3.01 | 18/24 · 664 s · $2.31 | 17/24 · 756 s · $2.43 | +19% | -19% |
| Opus 5.6 | JavaScript | 24/24 · 531 s · $2.94 | 21/24 · 2,127 s · $2.77 | 24/24 · 769 s · $2.55 | +45% | -13% |
| Opus 5.6 | Rust | 12/18 · 588 s · $3.45 | 12/18 · 5,647 s · $5.09 | 11/18 · 661 s · $2.64 | +12% | -24% |

| Task | Language | Codex CLI | agenticc, Astra | Claude Code | agenticc, Opus |
| --- | --- | --- | --- | --- | --- |
| `chi-7a71d40` | Go | 0/3 · 107 s · $0.336 | 0/3 · 102 s · $0.182 | 0/3 · 81 s · $0.306 | 0/3 · 94 s · $0.232 |
| `chroma-fdbe541` | Go | 0/3 · 45 s · $0.185 | 0/3 · 55 s · $0.120 | 0/3 · 27 s · $0.236 | 0/3 · 46 s · $0.165 |
| `cobra-746ef07` | Go | 3/3 · 39 s · $0.123 | 3/3 · 42 s · $0.089 | 3/3 · 27 s · $0.162 | 3/3 · 42 s · $0.126 |
| `common-3eb5e58` | Go | 3/3 · 49 s · $0.131 | 3/3 · 51 s · $0.096 | 3/3 · 34 s · $0.158 | 3/3 · 46 s · $0.109 |
| `echo-3973c3c` | Go | 3/3 · 85 s · $0.377 | 3/3 · 91 s · $0.239 | 3/3 · 54 s · $0.312 | 3/3 · 65 s · $0.282 |
| `fiber-eb6c500` | Go | 0/3 · 339 s · $1.566 | 0/3 · 234 s · $0.505 | 0/3 · 206 s · $0.924 | 0/3 · 214 s · $0.685 |
| `gin-ea9fab9` | Go | 3/3 · 68 s · $0.196 | 3/3 · 77 s · $0.115 | 3/3 · 50 s · $0.210 | 3/3 · 77 s · $0.169 |
| `validator-a2209a9` | Go | 0/3 · 44 s · $0.116 | 0/3 · 50 s · $0.105 | 0/3 · 25 s · $0.176 | 0/3 · 35 s · $0.118 |
| `zap-3532124` | Go | 3/3 · 125 s · $0.378 | 3/3 · 87 s · $0.130 | 3/3 · 62 s · $0.218 | 3/3 · 69 s · $0.137 |
| `zerolog-e1976e8` | Go | 3/3 · 52 s · $0.168 | 3/3 · 47 s · $0.104 | 2/3 · 35 s · $0.207 | 2/3 · 45 s · $0.156 |
| `boltons-4e5faa3` | Python | 3/3 · 114 s · $0.452 | 3/3 · 73 s · $0.233 | 3/3 · 84 s · $0.554 | 2/3 · 71 s · $0.327 |
| `click-c353590` | Python | 2/3 · 96 s · $0.316 | 0/3 · 79 s · $0.194 | 3/3 · 58 s · $0.396 | 3/3 · 62 s · $0.311 |
| `lark-b974cae` | Python | 3/3 · 34 s · $0.146 | 3/3 · 50 s · $0.140 | 3/3 · 33 s · $0.327 | 3/3 · 64 s · $0.252 |
| `packaging-f91ea79` | Python | 0/3 · 51 s · $0.176 | 0/3 · 46 s · $0.154 | 0/3 · 50 s · $0.316 | 0/3 · 60 s · $0.273 |
| `pygments-3e7ed6f` | Python | 3/3 · 58 s · $0.207 | 3/3 · 78 s · $0.161 | 3/3 · 197 s · $0.319 | 3/3 · 227 s · $0.262 |
| `sqlglot-cabc6cf` | Python | 0/3 · 46 s · $0.219 | 0/3 · 196 s · $0.194 | 0/3 · 115 s · $0.307 | 0/3 · 163 s · $0.344 |
| `tenacity-b6201ec` | Python | 3/3 · 86 s · $0.274 | 3/3 · 52 s · $0.194 | 3/3 · 58 s · $0.451 | 3/3 · 59 s · $0.375 |
| `tomlkit-cb9cb4c` | Python | 3/3 · 37 s · $0.138 | 3/3 · 48 s · $0.162 | 3/3 · 40 s · $0.337 | 3/3 · 50 s · $0.285 |
| `commander-js-6320660` | JavaScript | 3/3 · 75 s · $0.216 | 3/3 · 42 s · $0.128 | 3/3 · 43 s · $0.216 | 3/3 · 33 s · $0.131 |
| `execa-ed80079` | JavaScript | 3/3 · 120 s · $0.526 | 2/3 · 73 s · $0.198 | 3/3 · 77 s · $0.406 | 3/3 · 117 s · $0.354 |
| `express-18e5985` | JavaScript | 3/3 · 48 s · $0.151 | 3/3 · 31 s · $0.110 | 3/3 · 22 s · $0.168 | 3/3 · 25 s · $0.157 |
| `fastify-af612e6` | JavaScript | 3/3 · 146 s · $0.424 | 3/3 · 88 s · $0.181 | 3/3 · 62 s · $0.544 | 3/3 · 100 s · $0.407 |
| `jsdom-00a6211` | JavaScript | 3/3 · 82 s · $0.362 | 3/3 · 150 s · $0.261 | 3/3 · 104 s · $0.580 | 3/3 · 234 s · $0.636 |
| `koa-87a1107` | JavaScript | 1/3 · 113 s · $0.467 | 2/3 · 145 s · $0.320 | 3/3 · 130 s · $0.463 | 3/3 · 131 s · $0.409 |
| `luxon-aeb7427` | JavaScript | 3/3 · 44 s · $0.185 | 3/3 · 48 s · $0.097 | 3/3 · 30 s · $0.154 | 3/3 · 66 s · $0.165 |
| `yaml-9fa8098` | JavaScript | 3/3 · 104 s · $0.390 | 3/3 · 80 s · $0.319 | 3/3 · 62 s · $0.410 | 3/3 · 64 s · $0.287 |
| `bat-cb8b637` | Rust | 3/3 · 95 s · $0.322 | 3/3 · 97 s · $0.133 | 3/3 · 86 s · $0.307 | 2/3 · 95 s · $0.255 |
| `http-3dd9f5e` | Rust | 3/3 · 57 s · $0.179 | 3/3 · 38 s · $0.106 | 3/3 · 27 s · $0.223 | 3/3 · 32 s · $0.169 |
| `minijinja-158fe08` | Rust | 0/3 · 134 s · $0.529 | 0/3 · 167 s · $0.399 | 0/3 · 138 s · $0.889 | 0/3 · 145 s · $0.558 |
| `reedline-67c15b6` | Rust | 0/3 · 147 s · $0.630 | 0/3 · 156 s · $0.425 | 0/3 · 175 s · $1.029 | 0/3 · 206 s · $0.797 |
| `regex-4733e28` | Rust | 3/3 · 102 s · $0.322 | 3/3 · 96 s · $0.305 | 3/3 · 84 s · $0.447 | 3/3 · 99 s · $0.440 |
| `ripgrep-3e85c6c` | Rust | 3/3 · 127 s · $0.489 | 3/3 · 86 s · $0.282 | 3/3 · 78 s · $0.555 | 3/3 · 84 s · $0.419 |

The tasks: [`results/fixes-32-projects-tasks.json`](results/fixes-32-projects-tasks.json); every run: [`results/fixes-32-projects-23dec.csv`](results/fixes-32-projects-23dec.csv).

### 0.9.5 on the same 32 projects (24 Dec 2026)

agenticc 0.9.5 beside each model's own agent (Claude Code 2.1.355, agy 1.6.3) at medium effort. The
lanes of a row ran in the same hour, each on its own processors.

| Model | Runs a task | Other agent | agenticc 0.9.5 | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | 2 | Claude Code 48/64 · 3,141 s · $12.53 | 47/64 · 2,366 s · $8.91 | -25% | -29% |
| Sonnet 5.5 | 2 | Claude Code 37/64 · 2,000 s · $3.74 | 35/64 · 1,419 s · $2.05 | -29% | -45% |
| Haiku 5.5 | 2 | Claude Code 41/64 · 2,914 s · $0.47 | 35/64 · 1,868 s · $0.29 | -36% | -38% |
| Gemini 4 Neon | 1 | agy 24/32 · 7,085 s · $21.30 | 23/32 · 5,226 s · $15.68 | -26% | -26% |

- **agenticc solved slightly fewer.** With an earlier round of Sonnet and Haiku the same day (below)
  the four models make 216 of 352 runs against 230, 4 points less; chance alone gives such a gap
  about once in 25. It is widest on Haiku. Claude Code makes about four test runs a task there,
  agenticc's Haiku fewer than two, and that is where we look next.
- **Part of the cost gap is the cache price.** Claude Code writes its prompt cache for an hour, at a
  higher price than the five minutes agenticc asks for. At one cache price agenticc is 5% cheaper on
  Opus, which chance can explain, 31% on Sonnet and 28% on Haiku.
- **Builds.** Sonnet and Haiku ran on the released code (`35ebfbb7`), Opus on `897440e5` and Neon on
  `1e78eb75`, builds of the same day. Two faults were repaired in between. The first made agenticc
  run a project's suite again although the model's tests had passed: on the 16 projects it reached,
  Opus then took 861 s ($4.48, 26/32) where the table's build took 1,435 s and Claude Code 1,623 s
  ($6.79), 26/32 each. The second did the same for tests piped into `tail`, as Sonnet writes them.
- **The round before the second repair** (`1e78eb75`): Haiku 40/64 · 2,190 s · $0.30 against Claude
  Code 41/64 · 3,216 s · $0.47; Sonnet 36/64 · 1,761 s · $2.12 against 39/64 · 1,761 s · $3.51.
- **Times differ by the hour**, so only lanes of the same hour are compared.
- **Seven tasks were never passed**, by any agent in any run of either round. The eighth of the 23 Dec list,
  `sqlglot-cabc6cf`, was solved on Haiku by agenticc and by Claude Code.

Against the released 0.9.4, side by side:

| Model | Set | 0.9.4 | 0.9.5 | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| Haiku 5.5 | 32 projects x 2 | 39/64 · 3,216 s · $0.39 | 40/64 · 2,190 s · $0.30 | -32% | -22% |
| Gemini 4 Neon | 32 projects x 1 | 24/32 · 6,024 s · $15.98 | 23/32 · 5,226 s · $15.68 | -13% | -2% |
| Qwen4-35B, local, 4 bits | 10 small tasks x 3 | 30/30 · 1,151 s | 29/30 · 1,079 s | -6% | – |

All three on `1e78eb75`. Qwen also worked alone for 95 minutes on a Go repository with 15 planted
faults and repaired all 15, with no test file changed. Gemini 4 Helium passed 59/60 on 20 of the projects
in 1,171 s. GPT 6.3 Astra, the thirteen tasks at the top of this page and Terminal-Bench were not run on 0.9.5.

Every run on the 32 projects: [`results/fixes-32-projects-24dec-0.9.5.csv`](results/fixes-32-projects-24dec-0.9.5.csv).

## Terminal-Bench 4.1 (22-23 Dec 2026)

63 of the benchmark's 66 tasks (three need a GPU), one attempt a task, agenticc `8f471956` on the
host working in each task's container over SSH, so no login enters a container.

| Model | Effort | Passed | Cost a task | Agent time a task | Published elsewhere, 66 tasks |
| --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra | medium | 37/63 (59%) | $0.81 | 9.9 min, median 4.1 | 61.6% (Artificial Analysis) |
| GPT 6.3 Astra | high | 35/63 (56%) | $1.31 | 13.4 min, median 7.8 | 68.7% (Artificial Analysis) |
| Opus 5.6 | medium | 40/63 (63%) | $1.49 | 17.5 min, median 5.9 | 63% in Claude Code (Artificial Analysis) |
| Opus 5.6 | high | 38/63 (60%) | $1.75 | 20.7 min, median 7.7 | 65% in Claude Code (Artificial Analysis); 67.2% on the official board |

- **One attempt a task.** A few points either way is chance: four tasks changed sides on Astra
  between medium and high. The published figures are other people's runs of all 66 tasks, on other
  machines, some averaged over several attempts; compare them loosely. Artificial Analysis does not
  name the agent for its Astra figures.
- **High effort did not help here.** It cost more and passed no more tasks on either model, below the
  published figures at that effort.
- **Refusals.** Opus declined 6 tasks at each effort (biology and cryptography), which count as failed.
- **The longest task**, `ctr-optimization`, takes nearly five hours; both models finished it unattended.
- Codex CLI and Claude Code were not run here: they work inside the task's container and would need
  the owner's login in it. Cost: Astra from tokens at the API list price ($8 a million new input,
  $0.40 cached, $40 output), Opus from tokens as well ($5 for text written to the cache for five
  minutes, $0.20 cached, $20 output).
- Every run: [`results/terminal-bench-4.1-22dec-0.9.4.csv`](results/terminal-bench-4.1-22dec-0.9.4.csv). Sources of the published figures:
  [Artificial Analysis](https://artificialanalysis.ai/agents/coding-agents), [LLMLearner's mirror of the boards](https://llmlearner.com/rankings/terminal-bench-4-1).

## Lanes not run again for 0.9.4

These are agenticc 0.9.3's figures. Hermes ran in suites of its own, so its rows are indicative,
not paired; on Gemini it used `google-ai-ultra`, on Astra `openai-codex`.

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
Since 0.9.4 agenticc runs such a test once
on the files as the turn found them and tells the model it was failing before. On every lane its
own verification of this task says "failed" while the grader
passes it, and most "clean exit" gaps above are this test. On the Gemini API key all 3 runs
of `local-launcher-scope` also end "failed": there the model added a test to
`internal/loop`, so that package's nested-sandbox test ran in the check.

## Raw results

[`results/`](results/) holds the 0.9.4 and 0.9.3 cohorts: one JSON file per model and task set, with
every agent's cells (runs, passed runs, median time with its low and high, requests, tokens,
and median cost with its low and high; Gemini cells have no dollar figure, see "Cost"
above), and `runs-22dec-0.9.4.csv` and `runs-18dec-0.9.3.csv` with every single run and its tokens: fresh input, cache
read, cache write, output and reasoning, the cost the agent reported, and for Gemini the
token price in `priced_usd`. `runs-19dec.csv` holds the 19 Dec reruns after 0.9.3 (Gemini on
its API key, Opus `workspace-resource-fencing`), with what ended a run and how long it waited
on HTTP 429; the Gemini API-key JSON files are from that lane.

## Limits

- Thirteen tasks, all repairs graded by a hidden test: seven from agenticc's own history,
  which agenticc may have been tuned against, and six from other projects (five Go, one
  Python). The 32 further projects are repairs too. Nothing here measures greenfield work.
- Three runs per task, on one Linux server, the models side by side on separate CPUs, the
  same day. Tasks a fix of that day could reach were run again for agenticc only; Hermes ran
  in runs of its own. Times move with the provider's speed through the day and with the
  machine's load, so compare time only within one table; costs are steadier.
- Cost is from the tokens each agent reported, at list price. A subscription login is not billed this way. The Gemini
  prices are computed from reported tokens at the API list price, since Antigravity reports
  none; the tokens are given so another price can be applied.
