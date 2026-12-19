# agenticc benchmarks

The tasks behind the numbers on [agenticc.hoolie.io](https://agenticc.hoolie.io/), and the
raw results.

Every agent got the same tasks, the same model, the same account and the same harness. Each
task is graded by a test the agent never sees, run after it exits; a task passes only if that
test passes. Cost is computed from the tokens each agent reported, at the model's list price.
Time is the agent process from start to exit.

There are two task sets, run on Opus 5.5, GPT 6.3 Astra and Gemini 4 Neon for 0.9.3, with
Hermes on all three. Earlier rounds are in the git history of this page. The seven own tasks are Go repairs from agenticc's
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

## 0.9.3 scores (18 Dec 2026, Linux)

The full cohort for 0.9.3, run on Linux (Ubuntu, 96 processors) against the agent each model
ships with: Claude Code on Opus 5.5, Codex CLI on GPT 6.3 Astra, agy on Gemini 4 Neon, plus
Hermes 1.0.7 on all three and agenticc alone on two API keys. Each figure is the sum of
per-task medians of three runs (seven own tasks, six held-out); passed runs are out of the
runs that were graded. "Time" and "Cost" are agenticc against the other agent: -32% is 32%
less. Every pair ran on the same day. Astra and Codex CLI ran in one suite run, and agy and
agenticc on agy side by side; Claude Code ran in the morning and agenticc's `claude:sdk` lane
in the afternoon, not side by side.

- **Builds.** agenticc `a6f9fd67` for Astra, agy and the Opus API key, `7035b4c7` for Opus
  through the `claude` binary. All are on the 0.9.3 branch. The cells the final review's fixes
  could move were run again on the shipping code (`e07cf789`); see "Final reruns" below. On
  19 Dec the Gemini API-key lane ran again on `78f839f8`, with the Gemini 4 thinking-level
  fix, and Opus `workspace-resource-fencing` on `17cefc24`; see "After 0.9.3" below.
- **Settings.** Medium effort everywhere, each provider's own context window.
- **Cost.** Opus and Astra: what the agent reported for the run (Claude Code: what the
  `claude` CLI reported). agy and Hermes on Gemini report no price, so every Gemini figure,
  agenticc's included, is priced from the reported tokens at Gemini 4 Neon's API list price:
  $3.00 a million new input tokens, $0.15 cached input, $15.00 output. Tokens are given
  next to the dollars, so another price can be applied.
- **Shared cores.** From 07:34 some lane pairs shared one 32-core set: stock Claude Code with
  agenticc on the Opus API key (cores 64-95), and stock agy with agenticc on agy (cores
  32-63). They were not run again, so their times are a little high on both sides.
- **Cold-verifier runs** (the extra run per lane whose check starts without a warm cache) are
  not in these tables.
- **The other agents' misses.** Claude Code failed one run of `workspace-resource-fencing`;
  agy failed two runs of it.
- **Where agenticc is behind**, of 39 task cells: time on Opus `strip-line-ending` (+12%,
  10 s against 9 s), `workspace-resource-fencing` (+11%), `tomli-key-parts-limit` (+5%),
  `semver-range-and` (+3%), `toml-eof-error-line` (+2%) and `toml-inline-table-comma` (level);
  Astra `summary-on-cached-conversation` (+14%) and `semver-range-and` (+3%); Gemini
  `semver-range-and` (+1%). Cost only on Opus `workspace-resource-fencing` (+5%), where Claude
  Code passed 2 of 3. agenticc passes every run; no cell has fewer passes than the other agent.
  The Astra `summary-on-cached-conversation` gap is agenticc's own final check, a fresh
  `go test` of the task's `internal/loop` (66-68 s in every run), which Codex CLI does not run;
  it stays. Opus `workspace-resource-fencing` after the 19 Dec fixes: see "After 0.9.3".
- Tables are made from [`results/runs-18dec-0.9.3.csv`](results/runs-18dec-0.9.3.csv), one row per run.

### By task set

| Model | Task set | agenticc | Other agent | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| Opus 5.5, `claude` login | 7 own | 21/21 · 757 s · $2.49 | Claude Code 20/21 · 984 s · $3.11 | -23% | -20% |
| Opus 5.5, `claude` login | 6 held-out | 18/18 · 194 s · $0.57 | Claude Code 18/18 · 202 s · $0.84 | -4% | -33% |
| GPT 6.3 Astra | 7 own | 21/21 · 712 s · $2.20 | Codex CLI 21/21 · 1459 s · $4.53 | -51% | -51% |
| GPT 6.3 Astra | 6 held-out | 18/18 · 185 s · $0.60 | Codex CLI 18/18 · 238 s · $0.86 | -22% | -29% |
| Gemini 4 Neon, agy plan | 7 own | 21/21 · 1390 s · $4.51 | agy 19/21 · 2048 s · $6.67 | -32% | -32% |
| Gemini 4 Neon, agy plan | 6 held-out | 18/18 · 546 s · $1.75 | agy 18/18 · 629 s · $2.25 | -13% | -22% |

### By model, all 13 tasks

| Model | agenticc | Other agent | Time | Cost | New input | Cached input | Output |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Opus 5.5, `claude` login | 39/39 · 950 s · $3.06 | Claude Code 38/39 · 1186 s · $3.95 | -20% | -23% | -12% | -33% | -11% |
| GPT 6.3 Astra | 39/39 · 897 s · $2.81 | Codex CLI 39/39 · 1697 s · $5.38 | -47% | -48% | -24% | -79% | -19% |
| Gemini 4 Neon, agy plan | 39/39 · 1936 s · $6.25 | agy 37/39 · 2677 s · $8.92 | -28% | -30% | -33% | -61% | -8% |
| **All three** | 117/117 · 3784 s · $12.11 | the three 114/117 · 5560 s · $18.26 | -32% | -34% | -28% | -60% | -10% |

Tokens, sum of per-task medians (new input / cached input / output):

| Model | agenticc | Other agent |
| --- | --- | --- |
| Opus 5.5, `claude` login | 246k / 3,183k / 70k | 279k / 4,734k / 79k |
| GPT 6.3 Astra | 178k / 1,203k / 25k | 233k / 5,865k / 31k |
| Gemini 4 Neon, agy plan | 703k / 5,775k / 209k | 1,045k / 14,907k / 227k |

### Every task

| Model | Task | agenticc | Other agent | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| Opus 5.5 | `config-port` | 3/3 · 14 s · $0.035 | Claude Code 3/3 · 15 s · $0.058 | -6% | -41% |
| Opus 5.5 | `strip-line-ending` | 3/3 · 10 s · $0.026 | Claude Code 3/3 · 9 s · $0.050 | +12% | -48% |
| Opus 5.5 | `mcp-added-tools` | 3/3 · 75 s · $0.239 | Claude Code 3/3 · 206 s · $0.326 | -64% | -27% |
| Opus 5.5 | `verifier-checks-default` | 3/3 · 50 s · $0.185 | Claude Code 3/3 · 59 s · $0.253 | -15% | -27% |
| Opus 5.5 | `local-launcher-scope` | 3/3 · 57 s · $0.172 | Claude Code 3/3 · 91 s · $0.222 | -37% | -23% |
| Opus 5.5 | `summary-on-cached-conversation` | 3/3 · 314 s · $0.956 | Claude Code 3/3 · 391 s · $1.369 | -20% | -30% |
| Opus 5.5 | `workspace-resource-fencing` | 3/3 · 236 s · $0.877 | Claude Code 2/3 · 212 s · $0.835 | +11% | +5% |
| Opus 5.5 | `pflag-count-invalid-value` | 3/3 · 16 s · $0.041 | Claude Code 3/3 · 19 s · $0.082 | -14% | -50% |
| Opus 5.5 | `pflag-short-dash-value` | 3/3 · 20 s · $0.061 | Claude Code 3/3 · 29 s · $0.125 | -32% | -51% |
| Opus 5.5 | `semver-range-and` | 3/3 · 49 s · $0.134 | Claude Code 3/3 · 47 s · $0.188 | +3% | -29% |
| Opus 5.5 | `toml-eof-error-line` | 3/3 · 49 s · $0.150 | Claude Code 3/3 · 48 s · $0.200 | +2% | -25% |
| Opus 5.5 | `toml-inline-table-comma` | 3/3 · 33 s · $0.101 | Claude Code 3/3 · 33 s · $0.135 | +0% | -25% |
| Opus 5.5 | `tomli-key-parts-limit` | 3/3 · 26 s · $0.079 | Claude Code 3/3 · 25 s · $0.111 | +5% | -28% |
| GPT 6.3 Astra | `config-port` | 3/3 · 15 s · $0.027 | Codex CLI 3/3 · 28 s · $0.080 | -47% | -66% |
| GPT 6.3 Astra | `strip-line-ending` | 3/3 · 13 s · $0.025 | Codex CLI 3/3 · 27 s · $0.075 | -52% | -67% |
| GPT 6.3 Astra | `mcp-added-tools` | 3/3 · 54 s · $0.220 | Codex CLI 3/3 · 418 s · $0.950 | -87% | -77% |
| GPT 6.3 Astra | `verifier-checks-default` | 3/3 · 42 s · $0.141 | Codex CLI 3/3 · 364 s · $0.788 | -89% | -82% |
| GPT 6.3 Astra | `local-launcher-scope` | 3/3 · 57 s · $0.202 | Codex CLI 3/3 · 105 s · $0.304 | -45% | -34% |
| GPT 6.3 Astra | `summary-on-cached-conversation` | 3/3 · 304 s · $0.885 | Codex CLI 3/3 · 266 s · $1.262 | +14% | -30% |
| GPT 6.3 Astra | `workspace-resource-fencing` | 3/3 · 227 s · $0.701 | Codex CLI 3/3 · 251 s · $1.068 | -10% | -34% |
| GPT 6.3 Astra | `pflag-count-invalid-value` | 3/3 · 21 s · $0.054 | Codex CLI 3/3 · 33 s · $0.105 | -36% | -48% |
| GPT 6.3 Astra | `pflag-short-dash-value` | 3/3 · 28 s · $0.085 | Codex CLI 3/3 · 37 s · $0.128 | -25% | -34% |
| GPT 6.3 Astra | `semver-range-and` | 3/3 · 41 s · $0.127 | Codex CLI 3/3 · 40 s · $0.143 | +3% | -11% |
| GPT 6.3 Astra | `toml-eof-error-line` | 3/3 · 38 s · $0.151 | Codex CLI 3/3 · 61 s · $0.232 | -39% | -35% |
| GPT 6.3 Astra | `toml-inline-table-comma` | 3/3 · 34 s · $0.097 | Codex CLI 3/3 · 39 s · $0.139 | -13% | -30% |
| GPT 6.3 Astra | `tomli-key-parts-limit` | 3/3 · 24 s · $0.089 | Codex CLI 3/3 · 28 s · $0.108 | -13% | -18% |
| Gemini 4 Neon | `config-port` | 3/3 · 42 s · $0.130 | agy 3/3 · 49 s · $0.146 | -13% | -11% |
| Gemini 4 Neon | `strip-line-ending` | 3/3 · 19 s · $0.064 | agy 3/3 · 27 s · $0.088 | -30% | -28% |
| Gemini 4 Neon | `mcp-added-tools` | 3/3 · 150 s · $0.480 | agy 3/3 · 224 s · $0.638 | -33% | -25% |
| Gemini 4 Neon | `verifier-checks-default` | 3/3 · 126 s · $0.440 | agy 3/3 · 253 s · $0.644 | -50% | -32% |
| Gemini 4 Neon | `local-launcher-scope` | 3/3 · 123 s · $0.406 | agy 3/3 · 164 s · $0.549 | -25% | -26% |
| Gemini 4 Neon | `summary-on-cached-conversation` | 3/3 · 448 s · $1.378 | agy 3/3 · 734 s · $2.337 | -39% | -41% |
| Gemini 4 Neon | `workspace-resource-fencing` | 3/3 · 482 s · $1.608 | agy 1/3 · 597 s · $2.269 | -19% | -29% |
| Gemini 4 Neon | `pflag-count-invalid-value` | 3/3 · 36 s · $0.093 | agy 3/3 · 45 s · $0.143 | -21% | -35% |
| Gemini 4 Neon | `pflag-short-dash-value` | 3/3 · 72 s · $0.219 | agy 3/3 · 88 s · $0.280 | -18% | -22% |
| Gemini 4 Neon | `semver-range-and` | 3/3 · 128 s · $0.434 | agy 3/3 · 127 s · $0.501 | +1% | -13% |
| Gemini 4 Neon | `toml-eof-error-line` | 3/3 · 143 s · $0.502 | agy 3/3 · 174 s · $0.599 | -18% | -16% |
| Gemini 4 Neon | `toml-inline-table-comma` | 3/3 · 84 s · $0.247 | agy 3/3 · 91 s · $0.368 | -8% | -33% |
| Gemini 4 Neon | `tomli-key-parts-limit` | 3/3 · 83 s · $0.250 | agy 3/3 · 104 s · $0.359 | -20% | -30% |

### agenticc on API keys

| Lane | Task set | Passed | Clean exit | Time | Requests | Tokens (new / cached / out) | Reasoning | $ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Opus 5.5, API key (`anthropic:env`) | 7 own | 25/27 | 23/27 | 650 s | 65 | 185k / 2,196k / 52k | 16k | $2.23 (1 run unpriced) |
| Opus 5.5, API key (`anthropic:env`) | 6 held-out | 18/18 | 15/18 | 161 s | 27 | 40k / 293k / 16k | 2k | $0.55 |
| Gemini 4 Neon, API key (`gemini:env`), 19 Dec | 7 own | 21/21 | 18/21 | 1751 s (1270 s without cap waits) | 88 | 432k / 3,721k / 126k | 81k | $3.76 |
| Gemini 4 Neon, API key (`gemini:env`), 19 Dec | 6 held-out | 7/7, 1 run a task | 6/7 | 1137 s (545 s without cap waits) | 58 | 207k / 698k / 62k | 50k | $1.66 |

### Hermes 1.0.7

| Model (Hermes route) | Task set | Hermes | agenticc on the same model | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| GPT 6.3 Astra (`openai-codex`) | 7 own | 21/21 · 1461 s · 82 req · $4.23 | 21/21 · 712 s · 48 req · $2.20 | -51% | -48% |
| GPT 6.3 Astra (`openai-codex`) | 6 held-out | 18/18 · 347 s · 54 req · $1.58 | 18/18 · 185 s · 24 req · $0.60 | -47% | -62% |
| Opus 5.5 (`claude` plugin) | 7 own | 20/21 · 1799 s · 106 req · $3.78 | `claude:sdk` 21/21 · 757 s · 71 req · $2.49 | -58% | -34% |
| Opus 5.5 (`claude` plugin) | 6 held-out | 18/18 · 320 s · 46 req · $1.04 | `claude:sdk` 18/18 · 194 s · 30 req · $0.57 | -39% | -45% |
| Gemini 4 Neon (`google-ai-ultra`) | 7 own | 21/21 · 2005 s · 121 req · $5.91 | `agy:acp` 21/21 · 1390 s · 224 req · $4.51 | -31% | -24% |
| Gemini 4 Neon (`google-ai-ultra`) | 6 held-out | 18/18 · 680 s · 56 req · $2.25 | `agy:acp` 18/18 · 546 s · 71 req · $1.75 | -20% | -22% |

- **API-key lanes** have no other agent beside them: they measure agenticc's own Anthropic
  and Gemini clients on the owner's keys. "Clean exit" is how many runs agenticc itself ended
  with its own checks green. The Opus own-task row includes the rerun of the cells cut on
  the first pass. Its two misses: 1 run of `summary-on-cached-conversation`, and 1 run of
  `verifier-checks-default` whose suite exited 1 before the run was priced, so it is
  unpriced; at least $7.13 was spent over all runs of that lane.
- **Gemini API key** rows are the 19 Dec lane; see "After 0.9.3" below for what ended some of
  its runs. The 18 Dec lane (own tasks $7.88, 2380 s; held-out $3.16, 1018 s) is in the git
  history.
- **Hermes 1.0.7** uses its own provider routes: `openai-codex` for Astra, the official
  `claude` plugin provider for Opus (it drives the `claude` CLI, like agenticc's
  `claude:sdk`), and `google-ai-ultra` for Gemini. It ran in suites of its own on the same
  day, so read its rows as indicative, not paired. It runs no checks of its own.

### Final reruns on the shipping build (`e07cf789`, 18 Dec 2026 22:08-23:03 UTC)

Only the cells the last fixes could move. Among them: Gemini on medium effort now sends no
thinking budget, so the model's own default applies.

| Lane | Task | Runs | Graded pass | Wall | Requests | Input / cached / output tokens | Reasoning | $ |
|---|---|---|---|---|---|---|---|---|
| Opus 5.5, API key | workspace-resource-fencing | 2 | 2/2 | 169 s (median) | 21 | 48 / 942,839 (+73,024 written) / 13,850 | – | $0.98 for both |
| Gemini 4 Neon, API key | config-port | 1 | 1/1 | 52 s (was 34) | 4 | 16,617 / 20,269 / 6,244 | 3,178 (was ~2,670) | $0.147 |
| | strip-line-ending | 2 | 2/2 | 17 s, 27 s (was 29) | 3-4 | 10,983 / 8,368 / 1,714 | 1,338 / 1,618 (was ~1,950) | $0.060 |
| | mcp-added-tools | 1 | 1/1 | 324 s (was 390) | 13 | 98,537 / 571,117 / 42,858 | 37,137 (was ~45,700) | $1.024 |
| | verifier-checks-default | 1 | 1/1 | 239 s (was 236) | 17 | 102,680 / 913,696 / 27,201 | 21,632 (was ~20,300) | $0.853 |
| | local-launcher-scope | 1 | 1/1 | 336 s (was 338) | 13 | 88,046 / 525,123 / 42,030 | 32,304 (was ~35,300) | $0.973 |
| | summary-on-cached-conversation | 1 | 1/1 | 696 s (was 696) | 34 | 205,322 / 3,913,983 / 75,259 | 56,071 (was ~50,300) | $2.332 |
| | workspace-resource-fencing | 1 | 1/1 | 662 s (was 656) | 32 | 230,220 / 3,902,189 / 75,922 | 51,555 (was ~56,100) | $2.415 |
| | semver-range-and (held-out) | 2 | 2/2 | 335 s | 8 | 84,470 / 260,656 / 54,124 | – | $1.104 |

"was" is the median of the 18 Dec Gemini API-key lane. Gemini's $ is priced from the row's
tokens as above. Reasoning fell 5-15% on most tasks: this model's own default thinks nearly
as much as the 16k budget did. Times are about even. The Gemini rows are superseded by the
19 Dec lane below, which found why.

### After 0.9.3 (19 Dec 2026, master)

Two gaps were fixed after the release and their cells run again.

- **Gemini on an API key** (`78f839f8`). Gemini 4 takes a named thinking level and answers a
  thinking budget with HTTP 400. agenticc treated it like Gemini 2.5: at medium it sent
  nothing, so Gemini 4 Neon thought at its own default, HIGH, while agy runs it at medium.
  Each effort now sends a level the model takes. Own tasks against 18 Dec: cost $7.88 to
  $3.76 (-52%), reasoning 212k to 81k tokens (-62%), time 2380 s to 1751 s as measured (-26%),
  1270 s (-47%) without the waits below. On all 13 tasks, $5.42 against agy's $8.92 and
  agenticc on agy's $6.25.
- **What ended or slowed runs on the key.** Its project reached its monthly spending cap
  during the lane. Before the cap, Google throttled it for about five minutes at a time
  (HTTP 429, "temporarily rate-limited to prevent exceeding its monthly spending cap"); five
  runs waited 294-526 s each, 1,904 s in all, measured from each run's journal, and the refused
  requests cost nothing. After the cap every request was refused (HTTP 429, "exceeded its
  monthly spending cap"): 11 held-out runs ended on it and are not counted, so the held-out
  row has one run per task (two for `toml-inline-table-comma`). One own-task run never started
  (the harness's warm-up check timed out on the loaded host) and was run again. Each run and
  what ended it is in `runs-19dec.csv`.
- **Opus `workspace-resource-fencing`** (`17cefc24`). Two fixes: the host no longer sends the
  model back with a check failure it already sent back unchanged, and when the model's last
  check run left a check out because an earlier failure ran first, the final verification
  runs only that check (about 3 s) instead of all of them again (15-19 s). Three runs:
  3/3 · 219 s · $0.869 against Claude Code's 2/3 · 212 s · $0.835 on 18 Dec (+3% time, +4%
  cost), inside the spread of Claude Code's own runs (187-218 s, $0.742-0.860). A first rerun
  with only the first fix gave 227 s and $0.805. The rest of the time is the model's.

| Lane | Task set | Passed | Clean exit | Time | Requests | Tokens (new / cached / out) | Reasoning | $ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Opus 5.5, `claude` login | `workspace-resource-fencing` | 3/3 | 0/3 | 219 s | 20 | 79k / 1,135k / 16.6k | 6.6k | $0.869 |

### `workspace-resource-fencing` and the nested sandbox

This task's checks start agenticc's own sandbox inside the sandbox the check runs in, which
the VM's AppArmor refuses. A test whose failure names the refusal is listed apart as blocked
("not judged"), never as a pass. The check still ends "failed" because of
`TestKilledShellJournalsUnknownOutcome`, a test in the task's older agenticc that fails at
once without naming the refusal; a failure that does not name the refusal is never softened.
So on every lane agenticc's own verification of this task says "failed" while the grader
passes it, and most "clean exit" gaps above are this test. On the Gemini API key all 3 runs
of `local-launcher-scope` also end "failed": there the model added a test to
`internal/loop`, so that package's nested-sandbox test ran in the check.

## Raw results

[`results/`](results/) holds the 0.9.3 cohort: one JSON file per model and task set, with
every agent's cells (runs, passed runs, median time with its low and high, requests, tokens,
and median cost with its low and high; Gemini cells have no dollar figure, see "Cost"
above), and `runs-18dec-0.9.3.csv` with every single run and its tokens: fresh input, cache
read, cache write, output and reasoning, the cost the agent reported, and for Gemini the
token price in `priced_usd`. `runs-19dec.csv` holds the 19 Dec reruns after 0.9.3 (Gemini on
its API key, Opus `workspace-resource-fencing`), with what ended a run and how long it waited
on HTTP 429; the Gemini API-key JSON files are from that lane.

## Limits

- Thirteen tasks, all repairs graded by a hidden test: seven from agenticc's own history,
  which agenticc may have been tuned against, and six from other projects (five Go, one
  Python). Nothing here measures greenfield work, TypeScript or very long sessions.
- Three runs per task, on one Linux server, the models side by side on separate CPUs. Astra
  and Gemini ran both agents in the same run; on Opus, Claude Code ran in the morning and
  agenticc in the afternoon; Hermes ran in runs of its own. Times move with the
  provider's speed through the day and with the machine's load, so compare time only within
  one table; costs are steadier.
- Cost is what each agent reported. A subscription login is not billed this way. The Gemini
  prices are computed from reported tokens at the API list price, since Antigravity reports
  none; the tokens are given so another price can be applied.
