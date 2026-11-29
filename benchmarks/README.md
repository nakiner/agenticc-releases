# agenticc benchmarks

The tasks behind the numbers on [agenticc.hoolie.io](https://agenticc.hoolie.io/), and the
raw results.

Every agent got the same tasks, the same model, the same account and the same harness. Each
task is graded by a test the agent never sees, run after it exits; a task passes only if that
test passes. Cost is computed from the tokens each agent reported, at the model's list price.
Time is the agent process from start to exit.

There are two sets. The seven own tasks are Go repairs from agenticc's history: two are small
standalone functions, the other five are real bugs and one removed feature, worked on in
agenticc's repository at the commit before the fix (about 1,500 to 3,400 files), so they look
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

## Results

Measured together on 28 Nov 2026, at medium effort, three runs per task, one at a time:
agenticc at commit `47fa2736` (0.8.4 with the fixes of the 27 Nov review), Claude Code
2.1.323, Codex CLI 0.168.0 and Hermes v0.23.4. Codex CLI ran in a home of its own, without
its user's memories, skills and config. Hermes ran in its owner's default profile, with its
memories, skills, toolsets and MCP servers, so its requests are larger than a fresh
install's.

Each cell is passed runs · median time · median cost. **All** sums the medians.

### Opus 5.5

Seven own tasks:

| Task | agenticc | Claude Code |
| --- | --- | --- |
| `config-port` | 3/3 · 10 s · $0.036 | 3/3 · 12 s · $0.082 |
| `strip-line-ending` | 3/3 · 8 s · $0.029 | 3/3 · 9 s · $0.072 |
| `mcp-added-tools` | 3/3 · 65 s · $0.316 | 3/3 · 185 s · $0.374 |
| `verifier-checks-default` | 3/3 · 49 s · $0.231 | 3/3 · 68 s · $0.313 |
| `local-launcher-scope` | 3/3 · 53 s · $0.195 | 3/3 · 182 s · $0.304 |
| `summary-on-cached-conversation` | 3/3 · 329 s · $1.322 | 3/3 · 546 s · $1.432 |
| `workspace-resource-fencing` | 3/3 · 200 s · $0.803 | 3/3 · 212 s · $0.973 |
| **All** | **$2.93** · 21/21 · 713 s · 79 requests | **$3.55** · 21/21 · 1214 s · 90 requests |

Held-out set:

| Task | agenticc | Claude Code |
| --- | --- | --- |
| `pflag-count-invalid-value` | 3/3 · 14 s · $0.054 | 3/3 · 14 s · $0.106 |
| `pflag-short-dash-value` | 3/3 · 21 s · $0.083 | 3/3 · 26 s · $0.156 |
| `semver-range-and` | 3/3 · 51 s · $0.217 | 3/3 · 53 s · $0.249 |
| `toml-eof-error-line` | 3/3 · 36 s · $0.164 | 3/3 · 39 s · $0.239 |
| `toml-inline-table-comma` | 3/3 · 41 s · $0.177 | 3/3 · 36 s · $0.203 |
| `tomli-key-parts-limit` | 3/3 · 27 s · $0.106 | 3/3 · 25 s · $0.156 |
| **All** | **$0.80** · 18/18 · 190 s · 37 requests | **$1.11** · 18/18 · 193 s · 38 requests |

### GPT 6.2 Sol

Seven own tasks:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `config-port` | 3/3 · 16 s · $0.028 | 3/3 · 26 s · $0.033 | 3/3 · 51 s · $0.258 |
| `strip-line-ending` | 3/3 · 11 s · $0.024 | 3/3 · 18 s · $0.022 | 3/3 · 21 s · $0.139 |
| `mcp-added-tools` | 3/3 · 129 s · $0.198 | 3/3 · 434 s · $0.482 | 3/3 · 506 s · $1.280 |
| `verifier-checks-default` | 3/3 · 80 s · $0.130 | 3/3 · 482 s · $0.401 | 3/3 · 485 s · $1.146 |
| `local-launcher-scope` | 3/3 · 150 s · $0.122 | 1/3 · 150 s · $0.191 | 3/3 · 128 s · $0.890 |
| `summary-on-cached-conversation` | 3/3 · 570 s · $0.886 | 3/3 · 612 s · $0.904 | 3/3 · 888 s · $7.747 |
| `workspace-resource-fencing` | 3/3 · 296 s · $0.361 | 3/3 · 364 s · $0.539 | 3/3 · 438 s · $3.838 |
| **All** | **$1.75** · 21/21 · 1252 s · 83 requests | **$2.57** · 19/21 · 2085 s · 187 requests | **$15.30** · 21/21 · 2518 s · 116 requests |

Held-out set:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `pflag-count-invalid-value` | 3/3 · 22 s · $0.031 | 3/3 · 34 s · $0.043 | 3/3 · 33 s · $0.246 |
| `pflag-short-dash-value` | 3/3 · 34 s · $0.057 | 3/3 · 56 s · $0.087 | 3/3 · 49 s · $0.328 |
| `semver-range-and` | 3/3 · 74 s · $0.093 | 3/3 · 45 s · $0.063 | 3/3 · 46 s · $0.379 |
| `toml-eof-error-line` | 3/3 · 52 s · $0.079 | 3/3 · 65 s · $0.109 | 3/3 · 68 s · $0.807 |
| `toml-inline-table-comma` | 3/3 · 44 s · $0.072 | 3/3 · 53 s · $0.089 | 3/3 · 58 s · $0.677 |
| `tomli-key-parts-limit` | 3/3 · 50 s · $0.071 | 3/3 · 43 s · $0.054 | 3/3 · 39 s · $0.528 |
| **All** | **$0.40** · 18/18 · 275 s · 33 requests | **$0.45** · 18/18 · 297 s · 46 requests | **$2.96** · 18/18 · 293 s · 50 requests |

### GPT 6.2 Astra

Seven own tasks:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `config-port` | 3/3 · 16 s · $0.100 | 3/3 · 22 s · $0.121 | 3/3 · 21 s · $0.462 |
| `strip-line-ending` | 3/3 · 12 s · $0.094 | 3/3 · 19 s · $0.117 | 3/3 · 18 s · $0.451 |
| `mcp-added-tools` | 3/3 · 77 s · $0.390 | 3/3 · 343 s · $1.068 | 3/3 · 314 s · $5.238 |
| `verifier-checks-default` | 3/3 · 69 s · $0.325 | 3/3 · 358 s · $1.039 | 3/3 · 334 s · $3.635 |
| `local-launcher-scope` | 3/3 · 62 s · $0.270 | 3/3 · 66 s · $0.297 | 3/3 · 64 s · $1.411 |
| `summary-on-cached-conversation` | 3/3 · 399 s · $1.589 | 3/3 · 520 s · $2.769 | 3/3 · 996 s · $22.647 |
| `workspace-resource-fencing` | 3/3 · 270 s · $0.992 | 3/3 · 363 s · $1.690 | 2/3 · 317 s · $8.902 |
| **All** | **$3.76** · 21/21 · 905 s · 61 requests | **$7.10** · 21/21 · 1691 s · 172 requests | **$42.75** · 20/21 · 2065 s · 102 requests |

Held-out set:

| Task | agenticc | Codex CLI | Hermes |
| --- | --- | --- | --- |
| `pflag-count-invalid-value` | 3/3 · 27 s · $0.123 | 3/3 · 42 s · $0.144 | 3/3 · 34 s · $0.785 |
| `pflag-short-dash-value` | 3/3 · 30 s · $0.158 | 3/3 · 50 s · $0.190 | 3/3 · 39 s · $0.958 |
| `semver-range-and` | 3/3 · 50 s · $0.284 | 3/3 · 52 s · $0.186 | 3/3 · 47 s · $1.280 |
| `toml-eof-error-line` | 3/3 · 63 s · $0.292 | 3/3 · 60 s · $0.310 | 3/3 · 63 s · $1.837 |
| `toml-inline-table-comma` | 3/3 · 34 s · $0.182 | 3/3 · 54 s · $0.194 | 3/3 · 50 s · $1.181 |
| `tomli-key-parts-limit` | 3/3 · 32 s · $0.166 | 3/3 · 36 s · $0.137 | 3/3 · 43 s · $1.141 |
| **All** | **$1.20** · 18/18 · 236 s · 26 requests | **$1.16** · 18/18 · 294 s · 48 requests | **$7.18** · 18/18 · 277 s · 46 requests |

### What the numbers say

- **Passes:** agenticc passed all 117 of its runs and Claude Code all 39 of its. Codex CLI
  failed two of its three runs of `local-launcher-scope` on Sol: it finished, but its fix
  did not pass the hidden test. Hermes failed one run of `workspace-resource-fencing` on
  Astra.
- **Seven own tasks:** agenticc cost 17% less than Claude Code on Opus 5.5 and took 41% less
  time; against Codex CLI it cost 32% less on Sol and 47% less on Astra, and took 40% and
  46% less time. Most of the gap to Codex CLI is in the two medium tasks, where Codex CLI
  made 31 to 42 requests to agenticc's 6 to 10.
- **Held-out set:** the margins are smaller. agenticc cost 28% less than Claude Code and 11%
  less than Codex CLI on Sol; on Astra Codex CLI was 3% cheaper ($1.16 against $1.20), and
  agenticc took 20% less time.
- **Hermes** cost 6 to 11 times what agenticc did; it ran in its owner's full profile (above).

## Raw results

[`results/`](results/) holds one JSON file per model and task set, with every agent's cells:
runs, passed runs, median time, requests and median cost with its low and high.
`runs-28nov-47fa2736.csv` has every single run (312 of them) with its tokens: fresh input,
cache write, cache read and output.

## Limits

- Thirteen tasks, all repairs graded by a hidden test: seven from agenticc's own history,
  which agenticc may have been tuned against, and six from other projects (five Go, one
  Python). Nothing here measures greenfield work, TypeScript or very long sessions.
- Three runs per task. Times move with the provider's speed on the day and with the
  machine's load, so compare time only within one table; costs are steadier.
- Cost is at list price. A subscription login is not billed this way.
