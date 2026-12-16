# agenticc benchmarks

The tasks behind the numbers on [agenticc.hoolie.io](https://agenticc.hoolie.io/), and the
raw results.

Every agent got the same tasks, the same model, the same account and the same harness. Each
task is graded by a test the agent never sees, run after it exits; a task passes only if that
test passes. Cost is computed from the tokens each agent reported, at the model's list price.
Time is the agent process from start to exit.

There are two task sets, run on Opus 5.5, GPT 6.2 Sol, GPT 6.2 Astra and, since December,
Gemini 4 Neon through Antigravity CLI. The seven own tasks are Go repairs from agenticc's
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

## Latest results (4-8 Dec 2026)

The build being released, measured in five rounds from 4 to 8 Dec 2026 with the same
harness, tasks and settings as before: medium effort, three runs per task, both task sets,
graded in an offline container, one job at a time on an otherwise idle machine. The table
takes agenticc from round 4 (7 Dec, commit `61306e66`) and, where it was run, from round 5
(7-8 Dec, commit `d5e5a0e3`, the same agent code as round 4), in which the provider's own
agent ran in the same suite as agenticc, so both saw the same provider speed. Claude Code,
Codex CLI on Astra and Hermes were last measured in round 1 (4-5 Dec). Hermes ran on Nous's
default configuration, without its owner's skills, memories or MCP servers.

**gemini-4-neon** runs through Google's Antigravity CLI (agy) in both arms: agenticc drives
it as a model transport (`agy:acp`, agy's own tools off, every read, edit and command an
agenticc tool), against `agy -p` itself on its default configuration. Antigravity is a
subscription and reports no price, so its costs are the reported tokens at the API list
price of `gemini-4-neon` on Google's pricing page of 8 Dec 2026 ($3.00 a million input
tokens, $0.15 cached input, $15.00 output). Both agents are priced by the same rule.

Each cell is passed runs · sum of per-task median times · sum of per-task median costs.

| Model | Task set | agenticc | Other agent | When the other agent ran | Cost | Time |
| --- | --- | --- | --- | --- | --- | --- |
| Opus 5.5 | 7 own | 20/21 · 738 s · $2.56 | Claude Code 21/21 · 1159 s · $2.87 | round 1 | −11% | −36% |
| Opus 5.5 | 6 held-out | 18/18 · 178 s · $0.68 | Claude Code 18/18 · 186 s · $0.78 | round 1 | −13% | −4% |
| GPT 6.2 Sol | 7 own | 21/21 · 1319 s · $1.35 | Codex CLI 19/21 · 1837 s · $2.55 | same run | −47% | −28% |
| GPT 6.2 Sol | 6 held-out | 18/18 · 247 s · $0.29 | Codex CLI 18/18 · 298 s · $0.45 | same run | −35% | −17% |
| GPT 6.2 Astra | 7 own | 21/21 · 837 s · $2.62 | Codex CLI 21/21 · 1555 s · $6.61 | round 1 | −60% | −46% |
| GPT 6.2 Astra | 6 held-out | 18/18 · 198 s · $0.69 | Codex CLI 18/18 · 271 s · $1.37 | round 1 | −50% | −27% |
| gemini-4-neon (agy) | 7 own | 21/21 · 1631 s · $4.11 | agy 21/21 · 2050 s · $5.84 | same run | −30% | −20% |
| gemini-4-neon (agy) | 6 held-out | 18/18 · 635 s · $1.68 | agy 18/18 · 728 s · $2.20 | same run | −24% | −13% |

Hermes, round 1, on Nous's defaults:

| Model | Task set | Hermes |
| --- | --- | --- |
| GPT 6.2 Sol | 7 own | 18/21 · 2426 s · $14.57 |
| GPT 6.2 Sol | 6 held-out | 18/18 · 303 s · $2.36 |
| GPT 6.2 Astra | 7 own | 21/21 · 1992 s · $40.19 |
| GPT 6.2 Astra | 6 held-out | 18/18 · 269 s · $6.45 |

### By model, all 13 tasks

| Model | agenticc | Other agent | Time | Cost | New input tokens | Cached input tokens | Output tokens |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Opus 5.5 | 38/39 · 916 s · $3.24 | Claude Code 39/39 · 1345 s · $3.65 | -32% | -11% | -4% | -31% | -6% |
| GPT 6.2 Sol | 39/39 · 1567 s · $1.63 | Codex CLI 37/39 · 2135 s · $2.99 | -27% | -45% | -18% | -71% | -27% |
| GPT 6.2 Astra | 39/39 · 1035 s · $3.30 | Codex CLI 39/39 · 1827 s · $7.99 | -43% | -59% | -43% | -79% | -41% |
| gemini-4-neon | 39/39 · 2266 s · $5.79 | agy 39/39 · 2778 s · $8.04 | -18% | -28% | -35% | -59% | -8% |
| **All four** | 155/156 · 5784 s · $13.96 | the four 154/156 · 8084 s · $22.67 | -28% | -38% | -28% | -64% | -14% |

### Every task

Task medians of three runs. Dates are as in the table by task set above.

| Model | Task | agenticc | Other agent | Time | Cost |
| --- | --- | --- | --- | --- | --- |
| Opus 5.5 | `config-port` | 3/3 · 10 s · $0.033 | Claude Code 3/3 · 12 s · $0.056 | -12% | -42% |
| Opus 5.5 | `local-launcher-scope` | 3/3 · 43 s · $0.155 | Claude Code 3/3 · 131 s · $0.271 | -68% | -43% |
| Opus 5.5 | `mcp-added-tools` | 3/3 · 61 s · $0.242 | Claude Code 3/3 · 125 s · $0.264 | -51% | -8% |
| Opus 5.5 | `strip-line-ending` | 3/3 · 8 s · $0.027 | Claude Code 3/3 · 8 s · $0.047 | -2% | -43% |
| Opus 5.5 | `summary-on-cached-conversation` | 2/3 · 362 s · $1.161 | Claude Code 3/3 · 580 s · $1.257 | -38% | -8% |
| Opus 5.5 | `verifier-checks-default` | 3/3 · 53 s · $0.213 | Claude Code 3/3 · 73 s · $0.242 | -27% | -12% |
| Opus 5.5 | `workspace-resource-fencing` | 3/3 · 201 s · $0.734 | Claude Code 3/3 · 231 s · $0.730 | -13% | +1% |
| Opus 5.5 | `pflag-count-invalid-value` | 3/3 · 16 s · $0.049 | Claude Code 3/3 · 17 s · $0.073 | -9% | -34% |
| Opus 5.5 | `pflag-short-dash-value` | 3/3 · 24 s · $0.082 | Claude Code 3/3 · 28 s · $0.112 | -15% | -27% |
| Opus 5.5 | `semver-range-and` | 3/3 · 40 s · $0.138 | Claude Code 3/3 · 46 s · $0.179 | -13% | -23% |
| Opus 5.5 | `toml-eof-error-line` | 3/3 · 41 s · $0.189 | Claude Code 3/3 · 34 s · $0.161 | +22% | +18% |
| Opus 5.5 | `toml-inline-table-comma` | 3/3 · 33 s · $0.123 | Claude Code 3/3 · 34 s · $0.138 | -3% | -11% |
| Opus 5.5 | `tomli-key-parts-limit` | 3/3 · 25 s · $0.095 | Claude Code 3/3 · 26 s · $0.116 | -6% | -18% |
| GPT 6.2 Sol | `config-port` | 3/3 · 18 s · $0.026 | Codex CLI 3/3 · 48 s · $0.055 | -62% | -53% |
| GPT 6.2 Sol | `local-launcher-scope` | 3/3 · 152 s · $0.095 | Codex CLI 1/3 · 133 s · $0.145 | +14% | -35% |
| GPT 6.2 Sol | `mcp-added-tools` | 3/3 · 142 s · $0.142 | Codex CLI 3/3 · 495 s · $0.576 | -71% | -75% |
| GPT 6.2 Sol | `strip-line-ending` | 3/3 · 12 s · $0.011 | Codex CLI 3/3 · 18 s · $0.030 | -34% | -65% |
| GPT 6.2 Sol | `summary-on-cached-conversation` | 3/3 · 578 s · $0.625 | Codex CLI 3/3 · 566 s · $0.914 | +2% | -32% |
| GPT 6.2 Sol | `verifier-checks-default` | 3/3 · 79 s · $0.090 | Codex CLI 3/3 · 232 s · $0.357 | -66% | -75% |
| GPT 6.2 Sol | `workspace-resource-fencing` | 3/3 · 337 s · $0.358 | Codex CLI 3/3 · 344 s · $0.471 | -2% | -24% |
| GPT 6.2 Sol | `pflag-count-invalid-value` | 3/3 · 29 s · $0.021 | Codex CLI 3/3 · 34 s · $0.048 | -16% | -56% |
| GPT 6.2 Sol | `pflag-short-dash-value` | 3/3 · 41 s · $0.049 | Codex CLI 3/3 · 56 s · $0.059 | -26% | -18% |
| GPT 6.2 Sol | `semver-range-and` | 3/3 · 39 s · $0.043 | Codex CLI 3/3 · 50 s · $0.074 | -22% | -42% |
| GPT 6.2 Sol | `toml-eof-error-line` | 3/3 · 60 s · $0.085 | Codex CLI 3/3 · 66 s · $0.122 | -8% | -31% |
| GPT 6.2 Sol | `toml-inline-table-comma` | 3/3 · 45 s · $0.061 | Codex CLI 3/3 · 47 s · $0.084 | -4% | -27% |
| GPT 6.2 Sol | `tomli-key-parts-limit` | 3/3 · 33 s · $0.029 | Codex CLI 3/3 · 45 s · $0.059 | -28% | -51% |
| GPT 6.2 Astra | `config-port` | 3/3 · 17 s · $0.043 | Codex CLI 3/3 · 22 s · $0.081 | -21% | -47% |
| GPT 6.2 Astra | `local-launcher-scope` | 3/3 · 58 s · $0.155 | Codex CLI 3/3 · 68 s · $0.254 | -15% | -39% |
| GPT 6.2 Astra | `mcp-added-tools` | 3/3 · 63 s · $0.256 | Codex CLI 3/3 · 367 s · $1.355 | -83% | -81% |
| GPT 6.2 Astra | `strip-line-ending` | 3/3 · 14 s · $0.038 | Codex CLI 3/3 · 20 s · $0.108 | -29% | -65% |
| GPT 6.2 Astra | `summary-on-cached-conversation` | 3/3 · 377 s · $1.179 | Codex CLI 3/3 · 497 s · $2.671 | -24% | -56% |
| GPT 6.2 Astra | `verifier-checks-default` | 3/3 · 61 s · $0.169 | Codex CLI 3/3 · 306 s · $0.939 | -80% | -82% |
| GPT 6.2 Astra | `workspace-resource-fencing` | 3/3 · 246 s · $0.776 | Codex CLI 3/3 · 275 s · $1.206 | -11% | -36% |
| GPT 6.2 Astra | `pflag-count-invalid-value` | 3/3 · 25 s · $0.065 | Codex CLI 3/3 · 39 s · $0.171 | -36% | -62% |
| GPT 6.2 Astra | `pflag-short-dash-value` | 3/3 · 27 s · $0.086 | Codex CLI 3/3 · 48 s · $0.196 | -43% | -56% |
| GPT 6.2 Astra | `semver-range-and` | 3/3 · 36 s · $0.146 | Codex CLI 3/3 · 51 s · $0.302 | -30% | -52% |
| GPT 6.2 Astra | `toml-eof-error-line` | 3/3 · 50 s · $0.181 | Codex CLI 3/3 · 56 s · $0.340 | -11% | -47% |
| GPT 6.2 Astra | `toml-inline-table-comma` | 3/3 · 31 s · $0.099 | Codex CLI 3/3 · 44 s · $0.179 | -30% | -45% |
| GPT 6.2 Astra | `tomli-key-parts-limit` | 3/3 · 30 s · $0.111 | Codex CLI 3/3 · 34 s · $0.185 | -11% | -40% |
| gemini-4-neon | `config-port` | 3/3 · 58 s · $0.114 | agy 3/3 · 56 s · $0.119 | +4% | -5% |
| gemini-4-neon | `local-launcher-scope` | 3/3 · 142 s · $0.368 | agy 3/3 · 177 s · $0.506 | -20% | -27% |
| gemini-4-neon | `mcp-added-tools` | 3/3 · 177 s · $0.463 | agy 3/3 · 228 s · $0.621 | -22% | -25% |
| gemini-4-neon | `strip-line-ending` | 3/3 · 32 s · $0.053 | agy 3/3 · 31 s · $0.067 | +5% | -21% |
| gemini-4-neon | `summary-on-cached-conversation` | 3/3 · 553 s · $1.395 | agy 3/3 · 784 s · $2.063 | -29% | -32% |
| gemini-4-neon | `verifier-checks-default` | 3/3 · 144 s · $0.379 | agy 3/3 · 201 s · $0.567 | -28% | -33% |
| gemini-4-neon | `workspace-resource-fencing` | 3/3 · 525 s · $1.336 | agy 3/3 · 574 s · $1.899 | -9% | -30% |
| gemini-4-neon | `pflag-count-invalid-value` | 3/3 · 42 s · $0.102 | agy 3/3 · 47 s · $0.120 | -12% | -15% |
| gemini-4-neon | `pflag-short-dash-value` | 3/3 · 77 s · $0.201 | agy 3/3 · 101 s · $0.266 | -23% | -25% |
| gemini-4-neon | `semver-range-and` | 3/3 · 127 s · $0.361 | agy 3/3 · 164 s · $0.479 | -23% | -24% |
| gemini-4-neon | `toml-eof-error-line` | 3/3 · 182 s · $0.486 | agy 3/3 · 201 s · $0.663 | -10% | -27% |
| gemini-4-neon | `toml-inline-table-comma` | 3/3 · 116 s · $0.270 | agy 3/3 · 105 s · $0.335 | +10% | -19% |
| gemini-4-neon | `tomli-key-parts-limit` | 3/3 · 91 s · $0.258 | agy 3/3 · 110 s · $0.339 | -17% | -24% |

Token columns are as each agent reports them. Of the 52 model-and-task cells agenticc took
longer in six and cost more in two:

- Time: Opus `toml-eof-error-line`; Sol `local-launcher-scope` and
  `summary-on-cached-conversation` (2%); agy `config-port`, `strip-line-ending` (2 s and
  1 s) and `toml-inline-table-comma`.
- Cost: Opus `toml-eof-error-line` and `workspace-resource-fencing` (under 1%).
- Run again on the same day (round 6, three runs), the Sol and agy tasks were ahead
  (`summary-on-cached-conversation` was not run again), and the two Opus tasks were level
  with Claude Code: 49 s · $0.195 against 43 s · $0.191, and 203 s · $0.775 against
  205 s · $0.735, with the runs of the two agents overlapping.

### Round 6 (8 Dec): the tasks where agenticc was behind, again on the same day

The six tasks where agenticc was slower or dearer in the table above (except Sol's
`summary-on-cached-conversation`, 2% slower and cheaper), three runs each, agenticc at
`ab6cbde2` and the other agent in the same suite run. Task medians; agy prices computed as
above.

| Model | Task | agenticc | Other agent |
| --- | --- | --- | --- |
| GPT 6.2 Sol | `local-launcher-scope` | 2/3 · 142 s · $0.142 | Codex CLI 1/3 · 157 s · $0.215 |
| gemini-4-neon (agy) | `toml-inline-table-comma` | 3/3 · 106 s · $0.28 | agy 3/3 · 123 s · $0.36 |
| gemini-4-neon (agy) | `config-port` | 3/3 · 40 s · $0.10 | agy 3/3 · 56 s · $0.14 |
| gemini-4-neon (agy) | `strip-line-ending` | 3/3 · 27 s · $0.05 | agy 3/3 · 32 s · $0.07 |
| Opus 5.5 | `toml-eof-error-line` | 3/3 · 49 s · $0.195 | Claude Code 3/3 · 43 s · $0.191 |
| Opus 5.5 | `workspace-resource-fencing` | 3/3 · 203 s · $0.775 | Claude Code 3/3 · 205 s · $0.735 |

- The Sol and agy tasks are ahead on the same day; they had been behind by run-to-run spread.
- The two Opus tasks are level with Claude Code: within 6 s, and 2% and 5% dearer, with the
  three runs of each agent overlapping ($0.71 to $0.87 against $0.66 to $0.80 on the long
  task). agenticc wrote more new tokens there (62k to 68k against 50k to 57k) and read
  fewer cached ones.
- `local-launcher-scope` fails for both agents on Sol (a hidden test's helper signature).

### What the numbers say

- **Passes:** agenticc passed 155 of the 156 runs in the table. The one failure, on Opus,
  wrote "do not call tools" in the summary request of `summary-on-cached-conversation`,
  where the hidden test accepts only "Do not call tools". Codex CLI on Sol failed two runs
  in round 5. In round 1 Codex CLI and Hermes failed all three of their runs of
  `local-launcher-scope` on Sol: each changed the signature of a test helper the hidden
  tests call.
- **All four models, 13 tasks each:** agenticc cost 38% less than the other agents
  ($13.96 against $22.67) and took 28% less time (5784 s against 8084 s), with 28% fewer new
  input tokens and 64% fewer cached ones.
- **Cost:** agenticc was cheaper than the other agent in all eight sets: 11% and 13% below
  Claude Code on Opus, 35% to 60% below Codex CLI on GPT 6.2, and 24% to 30% below agy on
  the same model and transport. In round 5 agenticc cost more on no task.
- **Time:** agenticc took less time in all eight sets, 4% (Opus held-out) to 46% (Astra own).
  Times move with the provider's speed through the day; the Sol and agy rows were measured
  side by side, the others three days apart.
- **Tokens on agy:** with the same model and transport, agenticc sent about 40% fewer new
  input tokens and read less than half as many cached ones as agy.
- **Hermes** cost 8 to 15 times what agenticc did per task set.
- **Since 30 Nov:** on the same tasks and models agenticc's cost fell 7% and 8% on Opus,
  22% and 29% on Sol and 42% on both Astra sets.

### Rounds of 4-8 Dec, agenticc only

The same sets across the five rounds, sums of per-task medians. Rounds 2 and 3 tried
`read_file` answers with more than the range and prompt wording that asked for several reads
and searches in one call; requests grew by a third without fewer rounds, so round 4 undid
both.

| Model | Task set | Round 1 (`4effd9bd`) | Round 2 (`bc4a586b`) | Round 3 (`fd20006f`) | Round 4 (`61306e66`) | Round 5 (`d5e5a0e3`) |
| --- | --- | --- | --- | --- | --- | --- |
| Opus 5.5 | 7 own | 21/21 · 812 s · $3.09 | 21/21 · 720 s · $2.79 | 21/21 · 755 s · $2.92 | 20/21 · 738 s · $2.56 | – |
| Opus 5.5 | 6 held-out | 18/18 · 194 s · $0.77 | 18/18 · 166 s · $0.62 | 18/18 · 179 s · $0.70 | 18/18 · 178 s · $0.68 | – |
| GPT 6.2 Sol | 7 own | 21/21 · 1203 s · $1.52 | 21/21 · 1289 s · $1.43 | 21/21 · 1320 s · $1.41 | 20/21 · 1327 s · $1.37 | 21/21 · 1319 s · $1.35 |
| GPT 6.2 Sol | 6 held-out | 18/18 · 256 s · $0.32 | 18/18 · 232 s · $0.29 | 18/18 · 230 s · $0.29 | 18/18 · 295 s · $0.36 | 18/18 · 247 s · $0.29 |
| GPT 6.2 Astra | 7 own | 21/21 · 1006 s · $3.10 | 21/21 · 910 s · $2.98 | 21/21 · 947 s · $2.97 | 21/21 · 837 s · $2.62 | – |
| GPT 6.2 Astra | 6 held-out | 18/18 · 214 s · $0.98 | 18/18 · 179 s · $0.73 | 18/18 · 202 s · $0.72 | 18/18 · 198 s · $0.69 | – |
| gemini-4-neon (agy) | 7 own | 21/21 · 1738 s · $4.53 | 21/21 · 1648 s | 21/21 · 1683 s · $4.17 | 21/21 · 1940 s · $4.18 | 21/21 · 1631 s · $4.11 |
| gemini-4-neon (agy) | 6 held-out | 18/18 · 688 s · $1.78 | 18/18 · 672 s | 18/18 · 670 s · $1.79 | 18/18 · 832 s · $1.70 | 18/18 · 635 s · $1.68 |

Round 5 ran again the four sets that were slower or dearer in round 4, on the same agent
code and with the other agent beside it. They were 16% to 24% faster with about the same
number of requests a task: the round 4 times were the provider's speed that day. Round 6
(8 Dec, `ab6cbde2`) ran the six tasks still behind once more beside the other agent: the
Sol and agy tasks came out ahead, the two Opus tasks level (above).

## 11-12 Dec 2026: the 0.9.1 code, agenticc only

agenticc against itself while 0.9.1 was built: five own tasks (`strip-line-ending`,
`verifier-checks-default`, `local-launcher-scope`, `mcp-added-tools`,
`workspace-resource-fencing`), three runs each (Opus 5.5: two), medium effort. No other agent
was run, so the comparisons above stand. Sums of per-task medians; agy reports no cost.

On 11 Dec the branch that became 0.9.1 against the 0.9.0 code, the two builds of a model one
after the other:

| Model | Passed, 0.9.0 → branch | Time | Cost |
| --- | --- | --- | --- |
| GPT 6.2 Sol (Codex) | 14/15 → 15/15 | 736 → 667 s (-9%) | $0.748 → $0.639 (-15%) |
| GPT 6.2 Astra (Codex) | 15/15 → 15/15 | 413 → 402 s (-3%) | $1.429 → $1.447 (+1%) |
| gemini-4-neon (agy) | 15/15 → 15/15 | 948 → 864 s (-9%) | n/a |
| Opus 5.5 | 10/10 → 10/10 | 396 → 363 s (-8%) | $1.475 → $1.410 (-4%) |

On 12 Dec the merged branch, a day after the branch above, so a few percent either way is
the day:

| Model | Passed | Time | Cost |
| --- | --- | --- | --- |
| GPT 6.2 Sol (Codex) | 14/15 | 702 s (+5%) | $0.671 (+5%) |
| GPT 6.2 Astra (Codex) | 15/15 | 403 s | $1.502 (+4%) |
| gemini-4-neon (agy) | 15/15 | 785 s (-9%) | n/a |
| Opus 5.5 | 10/10 | 416 s (+15%) | $1.502 (+7%) |

- Sol's one failure is `local-launcher-scope`, which fails about one run in eight on any
  build (the model changes a test helper's signature).
- The merged build alone moved as much between two runs on Sol on 12 Dec (42 requests and
  $0.639, then 45 and $0.671). Every request is 230 to 410 tokens larger with 0.9.1's tool
  descriptions, cached after the first.
- A new task, `status-page-layout` (a page with three visible faults, and a look at a
  screenshot from a headless browser), passed 3/3 on Sol (61 s, $0.057), Opus 5.5 (23 s,
  $0.067) and agy (60 s). On macOS a browser cannot start inside the command sandbox and an
  unattended run has nobody to approve it outside, so every run checked the markup another
  way and said no screenshot was taken.

## 30 Nov 2026 cohort, per task

The previous cohort, with per-task cells and every run published in [`results/`](results/).

Measured on 30 Nov 2026 at medium effort, three runs per task, one at a time:
agenticc at commit `6e9eaf0c`, Claude Code 2.1.323, Codex CLI 0.168.0 and Hermes v0.23.5.
Every task was graded in an offline container. Codex CLI ran in a home of its own, without
its user's memories, skills and config. Hermes ran in its owner's default profile, with its
memories, skills, toolsets and MCP servers, so its requests are larger than a fresh
install's.

A first round that morning found two regressions in agenticc (the project suite ran twice
per turn on macOS, and GPT 6.2 had no context-window entry). After the fixes agenticc was
measured again in the afternoon. Claude Code's, Codex CLI's and Hermes's own-task rows on
Opus and Sol are from the morning round; every other row is from the afternoon. One
agenticc run on Astra (`summary-on-cached-conversation`) was rerun on 1 Dec with the same
binary, because the provider left a request unanswered and its cost was incomplete.

Each cell is passed runs · median time · median cost. **All** sums the medians.

### Opus 5.5

Seven own tasks:

| Task | agenticc | Claude Code |
| --- | --- | --- |
| `config-port` | 3/3 · 11 s · $0.035 | 3/3 · 12 s · $0.081 |
| `strip-line-ending` | 3/3 · 10 s · $0.028 | 3/3 · 9 s · $0.071 |
| `mcp-added-tools` | 3/3 · 66 s · $0.274 | 3/3 · 217 s · $0.396 |
| `verifier-checks-default` | 3/3 · 51 s · $0.217 | 3/3 · 82 s · $0.297 |
| `local-launcher-scope` | 3/3 · 52 s · $0.171 | 3/3 · 115 s · $0.333 |
| `summary-on-cached-conversation` | 3/3 · 337 s · $1.183 | 1/3 · 523 s · $1.630 |
| `workspace-resource-fencing` | 3/3 · 220 s · $0.839 | 3/3 · 336 s · $1.068 |
| **All** | **$2.75** · 21/21 · 746 s · 74 requests | **$3.88** · 19/21 · 1294 s · 106 requests |

Held-out set:

| Task | agenticc | Claude Code |
| --- | --- | --- |
| `pflag-count-invalid-value` | 3/3 · 16 s · $0.053 | 3/3 · 18 s · $0.117 |
| `pflag-short-dash-value` | 3/3 · 20 s · $0.071 | 3/3 · 33 s · $0.184 |
| `semver-range-and` | 3/3 · 52 s · $0.172 | 3/3 · 56 s · $0.277 |
| `toml-eof-error-line` | 3/3 · 44 s · $0.207 | 3/3 · 38 s · $0.232 |
| `toml-inline-table-comma` | 3/3 · 36 s · $0.133 | 3/3 · 33 s · $0.181 |
| `tomli-key-parts-limit` | 3/3 · 26 s · $0.107 | 3/3 · 24 s · $0.145 |
| **All** | **$0.74** · 18/18 · 195 s · 34 requests | **$1.14** · 18/18 · 202 s · 40 requests |

### GPT 6.2 Sol

Seven own tasks:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `config-port` | 3/3 · 19 s · $0.029 | 3/3 · 49 s · $0.055 | 3/3 · 47 s · $0.221 |
| `strip-line-ending` | 3/3 · 12 s · $0.031 | 3/3 · 21 s · $0.029 | 3/3 · 19 s · $0.140 |
| `mcp-added-tools` | 3/3 · 190 s · $0.228 | 3/3 · 548 s · $0.555 | 3/3 · 542 s · $1.998 |
| `verifier-checks-default` | 3/3 · 106 s · $0.151 | 3/3 · 468 s · $0.408 | 3/3 · 454 s · $1.294 |
| `local-launcher-scope` | 3/3 · 104 s · $0.113 | 2/3 · 155 s · $0.168 | 1/3 · 178 s · $1.134 |
| `summary-on-cached-conversation` | 3/3 · 577 s · $0.680 | 3/3 · 614 s · $0.965 | 3/3 · 740 s · $6.971 |
| `workspace-resource-fencing` | 3/3 · 412 s · $0.500 | 3/3 · 356 s · $0.591 | 3/3 · 408 s · $3.750 |
| **All** | **$1.73** · 21/21 · 1420 s · 74 requests | **$2.77** · 20/21 · 2210 s · 199 requests | **$15.51** · 19/21 · 2388 s · 122 requests |

Held-out set:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `pflag-count-invalid-value` | 3/3 · 27 s · $0.032 | 3/3 · 38 s · $0.059 | 3/3 · 33 s · $0.239 |
| `pflag-short-dash-value` | 3/3 · 33 s · $0.071 | 3/3 · 55 s · $0.087 | 3/3 · 44 s · $0.310 |
| `semver-range-and` | 3/3 · 48 s · $0.065 | 3/3 · 52 s · $0.066 | 3/3 · 52 s · $0.322 |
| `toml-eof-error-line` | 3/3 · 66 s · $0.104 | 3/3 · 53 s · $0.103 | 3/3 · 67 s · $0.638 |
| `toml-inline-table-comma` | 3/3 · 50 s · $0.077 | 3/3 · 50 s · $0.085 | 3/3 · 69 s · $0.508 |
| `tomli-key-parts-limit` | 3/3 · 38 s · $0.067 | 3/3 · 41 s · $0.069 | 3/3 · 45 s · $0.380 |
| **All** | **$0.41** · 18/18 · 261 s · 30 requests | **$0.47** · 18/18 · 290 s · 48 requests | **$2.40** · 18/18 · 311 s · 51 requests |

### GPT 6.2 Astra

Seven own tasks:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `config-port` | 3/3 · 17 s · $0.101 | 3/3 · 22 s · $0.081 | 3/3 · 23 s · $0.459 |
| `strip-line-ending` | 3/3 · 16 s · $0.094 | 3/3 · 21 s · $0.078 | 3/3 · 23 s · $0.451 |
| `mcp-added-tools` | 3/3 · 86 s · $0.455 | 3/3 · 397 s · $1.136 | 3/3 · 350 s · $4.177 |
| `verifier-checks-default` | 3/3 · 68 s · $0.323 | 3/3 · 302 s · $0.913 | 3/3 · 179 s · $3.354 |
| `local-launcher-scope` | 3/3 · 56 s · $0.254 | 3/3 · 70 s · $0.220 | 3/3 · 64 s · $1.360 |
| `summary-on-cached-conversation` | 3/3 · 447 s · $1.931 | 3/3 · 652 s · $3.286 | 3/3 · 950 s · $21.470 |
| `workspace-resource-fencing` | 3/3 · 310 s · $1.331 | 3/3 · 340 s · $1.561 | 3/3 · 395 s · $12.239 |
| **All** | **$4.49** · 21/21 · 1002 s · 73 requests | **$7.27** · 21/21 · 1804 s · 174 requests | **$43.51** · 21/21 · 1983 s · 105 requests |

Held-out set:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `pflag-count-invalid-value` | 3/3 · 27 s · $0.135 | 3/3 · 34 s · $0.130 | 3/3 · 34 s · $0.788 |
| `pflag-short-dash-value` | 3/3 · 34 s · $0.166 | 3/3 · 43 s · $0.168 | 3/3 · 36 s · $0.961 |
| `semver-range-and` | 3/3 · 48 s · $0.240 | 3/3 · 43 s · $0.209 | 3/3 · 44 s · $1.289 |
| `toml-eof-error-line` | 3/3 · 48 s · $0.272 | 3/3 · 50 s · $0.299 | 3/3 · 72 s · $2.475 |
| `toml-inline-table-comma` | 3/3 · 39 s · $0.222 | 3/3 · 41 s · $0.178 | 3/3 · 43 s · $1.159 |
| `tomli-key-parts-limit` | 3/3 · 28 s · $0.160 | 3/3 · 32 s · $0.142 | 3/3 · 38 s · $1.209 |
| **All** | **$1.19** · 18/18 · 223 s · 27 requests | **$1.13** · 18/18 · 243 s · 46 requests | **$7.88** · 18/18 · 268 s · 47 requests |

### What the numbers say

- **Passes:** agenticc passed all 117 of its runs. Claude Code failed two of its three runs
  of `summary-on-cached-conversation`: its fix added a message after the summary request,
  which the hidden test forbids. Codex CLI failed one and Hermes two of their three runs of
  `local-launcher-scope` on Sol.
- **Seven own tasks:** agenticc cost 29% less than Claude Code on Opus 5.5 and took 42% less
  time; against Codex CLI it cost 38% less on both Sol and Astra, and took 36% and 44% less
  time. Most of the gap to Codex CLI is in the two medium tasks, where Codex CLI made 31 to
  46 requests to agenticc's 6 to 10.
- **Held-out set:** the margins are smaller. agenticc cost 35% less than Claude Code and 12%
  less than Codex CLI on Sol; on Astra Codex CLI was 6% cheaper ($1.13 against $1.19), and
  agenticc took 8% less time.
- **Hermes** cost 6 to 10 times what agenticc did per task set; it ran in its owner's full profile (above).

## Raw results

[`results/`](results/) holds the 30 Nov cohort: one JSON file per model and task set, with
every agent's cells (runs, passed runs, median time, requests and median cost with its low
and high), and `runs-30nov.csv` with every single run (312 of them) and its tokens: fresh
input, cache write, cache read and output, and whether its cost is complete. The December
rounds are given above as task medians and their sums.

## Limits

- Thirteen tasks, all repairs graded by a hidden test: seven from agenticc's own history,
  which agenticc may have been tuned against, and six from other projects (five Go, one
  Python). Nothing here measures greenfield work, TypeScript or very long sessions.
- Three runs per task. In December only the Sol and agy rows ran both agents in the same
  run; Claude Code, Codex CLI on Astra and Hermes ran three days before agenticc's round 4.
  On 30 Nov the other agents' own-task rows on Opus and Sol ran in the morning and
  agenticc's in the afternoon. Times move with the provider's speed through the day and with
  the machine's load, so compare time only within one table; costs are steadier.
- Cost is at list price. A subscription login is not billed this way. The agy prices are
  computed from reported tokens, since Antigravity reports none.
