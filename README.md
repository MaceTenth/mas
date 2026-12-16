# mas: a multi-agent environment

> A single agent is a swarm with N = 1. You never choose whether to build the MAS, only N.

`mas` runs coding agents the way you would run any unreliable worker: from a durable queue, in isolation, with every
result checked by something other than the worker. Claude Code, Codex, an API loop or any headless CLI can take an item.
Nothing reaches `main` until its check passes.

**[See a real run replayed in your browser →](https://macetenth.github.io/mas/)**

![The mas live view during demo 6: a board of 14 items, workers in flight, and the event log as it happens](docs/assets/live-view.gif)

<sub>`mas demo run 6`, recorded at real speed. A dead orchestrator, a lying worker, a crash, a hang and an unfixable item, in 21 seconds and with no API calls.</sub>

**Contents:** [Quick start](#quick-start) · [How it works](#how-it-works) · [What you see](#what-you-see) · [Your own tasks](#your-own-tasks) · [Workers](#workers) · [Demos](#demos) · [Reliability](#reliability) · [Results](#results) · [Repository](#repository)

## Quick start

You need Python 3.11+ and git. Install from a clone:

```bash
git clone https://github.com/MaceTenth/mas && cd mas
python3 -m venv .venv && source .venv/bin/activate
pip install -e .
```

**Watch it recover from failure.** No API key or agent CLI needed:

```bash
mas demo run 6
```

**Watch real agents.** This needs the `claude` CLI, logged in, and cost about $0.78 when we ran it:

```bash
mas demo run 1
```

Demos work in `~/mas-demo` and reset it on every run. To follow along from a second terminal, `cd ~/mas-demo && mas watch`.

**Use it on your own repo:**

```bash
cd my-project
mas init
mas add "Fix failing tests in src/lru.py" \
  --brief "Tests in tests/test_lru.py define correct LRU behaviour" \
  --check "cmd:python -m pytest tests/test_lru.py -q" \
  --merge src/lru.py
mas run
```

## How it works

```mermaid
flowchart LR
    B[("Board<br/>SQLite")] -- "atomic claim<br/>+ lease" --> W["Worktree<br/>one per attempt"]
    W --> A["Worker<br/>any agent CLI or API"]
    A -- "claims done" --> G{"Gate<br/>re-runs the check"}
    G -- "passes" --> M["Land declared files<br/>commit on main"]
    G -- "fails" --> R["Back off,<br/>try a stronger model"]
    R --> B
    R -- "out of attempts" --> P["Park<br/>with evidence"]
```

A worker is a black box. It gets a prompt and an isolated directory, and it exits. Whatever it changed in that directory
is the result; whatever it *says* is ignored. Every step is written to an append-only event log, and every view is a query
over that log.

| Part | File | What it does |
|---|---|---|
| Board | [`mas/board.py`](mas/board.py) | Queue, atomic claims, leases, circuit breaker, append-only log |
| Compartments | [`mas/workspace.py`](mas/workspace.py) | A git worktree per attempt, idempotent merge, commit |
| Workers | [`mas/workers.py`](mas/workers.py) | Claude Code, Codex, API loops and configured CLIs behind one contract |
| Gate | [`mas/verify.py`](mas/verify.py) | `cmd:`, `schema:`, `human` or `none` |
| Orchestrator | [`mas/orchestrator.py`](mas/orchestrator.py) | Budgets, backoff, escalation, breaker, restart from the board |
| Views | [`mas/ui.py`](mas/ui.py), [`mas/views.py`](mas/views.py) | Live view, status, show, dashboard, events, lessons |
| Planner | [`mas/plan.py`](mas/plan.py) | A goal → validated items |
| GitHub | [`mas/github.py`](mas/github.py) | Issues → items, verdicts → comments and closed issues |

## What you see

### The live view

`mas run` draws it in your terminal. `mas watch` draws the same thing from any other process that shares the board.

![Live view with four workers in flight, leases counting down, and the gate verifying results](docs/assets/live-view.png)

- **Header**: the whole configuration, including lease, heartbeat, budgets, backoff curve and escalation tiers.
- **Board**: one row per item, with its status, attempt, worker and model, and lease. The ♥ lights on every heartbeat.
- **Workers in flight**: each live worker's current tool call, elapsed time and tool-call count.
- **Event log**: every board write as it happens, coloured by subsystem.

Output that isn't a terminal (CI, `| tee`) switches to plain log lines. Force that with `--plain`, and hide tool calls with `--quiet`.

### A wrong answer, caught by the gate

`mas events --item <id>` is one item's history. Here the worker claims success, the gate rejects it, and the retry goes to the next model up.

![Event history of one item: rejected by the gate although the worker claimed success, then escalated, verified and landed](docs/assets/events-rejected.png)

### A failure, parked with its evidence

`mas show <id>` has the check, the verdict, the history and the path of the failed worktree, which is kept for you to inspect. `mas unpark <id>` puts the item back on the board.

![Details of a parked item, including the verdict and the kept compartment](docs/assets/show-parked.png)

### The whole board

![Output of mas status: 13 items done and one parked](docs/assets/status.png)

<details>
<summary><strong>All commands</strong></summary>

| Command | What it does |
|---|---|
| `mas init` | Create `.mas/` in a project |
| `mas add` | Put one item on the board |
| `mas fanout N` | Put N independent copies of an item on the board |
| `mas plan "goal"` | Ask a model to split a goal into items |
| `mas import-issues owner/repo` | Turn GitHub issues into items |
| `mas run` | Run the orchestrator |
| `mas watch` | Live view, read-only |
| `mas status` · `show` · `events` · `dashboard` · `lessons` | Inspect the board |
| `mas edit` | Change an item's contract; the change is logged |
| `mas approve` · `unpark` | Decide on an item that waits for a person |
| `mas harnesses` | List worker kinds, or add one |
| `mas supervise` | Keep `mas run --forever` alive |
| `mas demo list` · `run` | The demos |

</details>

## Your own tasks

An item is four decisions: **the cut** (what one item covers), **the contract** (`--brief` and `--merge`), **the check**
(`--check`), and **the view** (what lands and what is logged).

There are three ways to fill the board:

```bash
mas add "Title" --brief "…" --check "cmd:…" --merge path/to/file   # one item by hand
mas plan "Plan a 10-day trip from Israel to Japan" --n 8           # a model splits a goal
mas import-issues owner/repo                                       # GitHub issues become items
```

[One goal, end to end](docs/journey-trip.md) follows that trip plan from a single sentence to landed files, with the prompt,
the JSON, the board rows and the git history from the real run.

<details>
<summary><strong>Options for <code>mas add</code></strong></summary>

| Option | Meaning |
|---|---|
| `--brief`, `--brief-file`, stdin | Everything the worker needs to know. In a script, always pass one: without it, `mas add` reads stdin |
| `--id` | A readable id for other items to depend on; random if you leave it out |
| `--check` | `cmd:<shell>`, `schema:<path>` with `--schema file`, `human` or `none` |
| `--merge` | A file allowed to land on main; repeatable |
| `--worker`, `--model` | Pin a worker kind or a model. A pinned model applies to the first attempt; retries escalate |
| `--depends-on` | Item ids or globs. The item is claimable once they are all done |
| `--deps done\|settled` | `settled` also accepts parked dependencies |
| `--priority`, `--max-attempts`, `--meta k=v` | Ordering, breaker limit, extra metadata |

</details>

<details>
<summary><strong>Example: eight independent reviewers, one adjudicator, one script</strong></summary>

Demo 4 ("many eyes") written by hand. The demos only call the board API, so anything they do is available from the command line.

Run `mas init` in your project, then describe the scoring script as a worker in `.mas/config.json`. Any script can be one:

```json
"harnesses": { "tally": { "cmd": ["python", "my_tally.py", "{cwd}"] } }
```

Then fill the board:

```bash
# 8 independent reviewers — the bulkhead pattern. {i} {n} {kind} {id} {persona} {slug} are substituted.
mas fanout 8 "Review PR #207 as {persona}" --fleet claude,codex --slug review \
  --persona "a skeptical maintainer" --persona "a security auditor" \
  --persona "a QA engineer" --persona "a new team member" \
  --brief-file review-brief.md --schema findings.schema.json \
  --check "schema:votes/{id}.json" --merge "votes/{id}.json"

# one adjudicator, on a stronger model, once every review has settled (done or parked)
mas add "Consolidate the reviews" --id consolidate --worker claude --model sonnet --brief-file consolidate.md \
  --check schema:final.json --schema consolidated.schema.json --merge final.json \
  --depends-on 'review-*' --deps settled

# a deterministic step as a worker: the script from the config above
mas add "Tally" --worker tally --brief "Score the reviews" --check "cmd:test -s result/summary.md" --merge result/summary.md \
  --depends-on 'review-*,consolidate' --deps settled

mas run --workers claude,codex,tally
```


</details>

<details>
<summary><strong>Items that spawn items</strong></summary>

An item whose `meta.spawn` names a JSON file it landed (a planner's `PLAN.json`, a reviewer's
`REVIEW.json`) puts that file's entries on the board when it finishes — before it is marked done, so a
`run_last` scorer cannot slip in between. Entries need `title`, `brief`, `check`; `id`, `merge_paths`,
`worker`, `model`, `depends_on` (by raw id, prefixed id, or title) are optional and `defaults` fill the
rest. Templates under `after` are added with `depends_on` = the whole batch, which is how a review
follows the doers and a final review follows the fixes. Bad entries are skipped and logged; nothing a
model writes is trusted past the schema. A `run_last` item (a deterministic scorer, say) is claimable only
when everything else has settled.

</details>

## Workers

| Kind | What it needs |
|---|---|
| `claude` | Claude Code CLI on PATH, logged in (or `ANTHROPIC_API_KEY`). The item's check command is auto-allowed, so the worker can test itself |
| `codex` | Codex CLI ≥ 0.150 on PATH, logged in. Runs sandboxed to its worktree, with your personal MCP servers disabled |
| `api` | `ANTHROPIC_API_KEY`. A harness-free tool loop, the cheapest per task |
| `gemini` | `GEMINI_API_KEY`. The same loop on Gemini function calling; `gemini-2.5-flash` → `gemini-2.5-pro` by default |
| `openai` | `OPENAI_API_KEY`. A Responses API loop with exact token counts and an optional read-only adviser model |

Run one kind or a mix with `mas run --workers claude,codex`. Each kind has model tiers, and a retry moves up a tier.

### Bring any other agent

A CLI qualifies if it runs non-interactively, accepts a prompt, works in a given directory and exits. Enable a preset:

```bash
mas harnesses                 # built-ins, configured harnesses, presets
mas harnesses add hermes      # also: gemini, opencode, aider
mas run --workers claude,codex,hermes
```

Or describe your own in `.mas/config.json`:

```json
"harnesses": {
  "mybot": { "cmd": ["mybot", "--headless", "--prompt", "{prompt}", "--model", "{model}"],
             "prompt_via": "arg", "summary": "stdout_tail", "activity": "lines" } },
"models":    { "mybot": ["small-model", "big-model"] }
```

<details>
<summary><strong>Harness and API worker details</strong></summary>

The whole contract, from `workers.py`:

```
run(prompt, cwd, model, max_turns, timeout_s, on_activity) -> WorkerResult
```

- **Placeholders**: `{prompt}` `{prompt_file}` `{cwd}` `{model}` `{max_turns}` `{out_file}`. The prompt can go in as an
  argument, on stdin, or as a file.
- **Summary**: comes from the stdout tail or a file the harness writes.
- **Activity**: turns stdout, or a field of its JSONL events, into live tool-call lines in the view.
- **Codex**: runs as `codex exec --sandbox workspace-write --json --ephemeral` with `codex_overrides` (default: reasoning
  effort `high`, no personal MCP servers; demo 2 uses `medium`).
- **Gemini**: the 3.5 Flash family works too. Cost is estimated only for models with a known list price; tokens are always
  reported. Measured: a demo-1 fix in about 9 s for about $0.005 on 2.5-flash.
- **OpenAI**: default tiers are GPT-5.4 Mini → GPT-5.5, with estimated list-price accounting. Set `openai_advisor_model` to
  expose the bounded, read-only `ask_advisor` tool. `openai_min_advice_calls` can enforce a consultation before the first
  edit, and a package-owned adviser context file can supply information the executor doesn't have. Demo 5 uses all three.

The board is an interface too (claim, heartbeat, complete, fail, expire, log), with SQLite as the reference implementation
and GitHub Issues as a mirror.

</details>

## Demos

| Run | What it shows | Needs |
|---|---|---|
| `mas demo run 1` | One fleet: 4 Claude workers fix 8 buggy modules | `claude` |
| `mas demo run 2` | Mixed fleet: Claude and Codex share one repo, 4 items each | `claude`, `codex` |
| `mas demo run 3` | Debate or vote: 8 reviewers vote on a PR that has no tests, one adjudicator debates, a script tallies | `claude`, `codex` |
| `mas demo run 4` | Many eyes: 4 planted bugs, one reviewer vs majority vs union vs debate | `claude`, `codex` |
| `mas demo run 5` | Advice as context: a small model alone, with the context, with an adviser, and a large model alone | `OPENAI_API_KEY` |
| `mas demo run 6` | Recovery: dead lease, bad output, crash, timeout, retries, breaker, evidence report | nothing |

Demos 3 and 4 also run without Codex: add `--fleet claude`. The setup of demos 5 and 6 is in [docs/demos.md](docs/demos.md).

> [!WARNING]
> A demo run resets its directory, `~/mas-demo` by default. Pass `--dir` to use another one.

## Reliability

| When this happens | `mas` does this |
|---|---|
| A worker dies | Its lease expires, the item reopens, and another worker takes it in a fresh worktree |
| A worker hangs | The attempt hits its turn or time budget, is rejected, and is retried with a stronger model |
| An item keeps failing | It parks after `max_attempts` with its evidence, and is never re-queued past that limit |
| A worker finishes after losing its lease | Its verified files still land (landing is idempotent), but the newer attempt keeps the item |
| Ctrl-C or SIGTERM | Workers are stopped, leases handed back, attempts refunded. The next `mas run` continues at once |
| SIGKILL or a power cut | Every state change is already on the board. Run again, and the leases expire |

Heartbeats renew a lease at least three times before it would expire, so a healthy worker never loses its item.
`mas supervise` restarts `mas run --forever`, and `--install-launchd` writes a macOS LaunchAgent for it.

## Results

| Experiment | Result |
|---|---|
| Demo 1, 4 Claude workers | 8/8 verified and committed in 2m24s, about $0.78 |
| Demo 2, Claude + Codex | 8/8 on the first attempt in 81 s |
| Demo 4, 8 reviewers | Every reviewer found all 4 planted bugs; 4 of 8 also found a real one nobody planted |
| Demo 6, injected faults | 18/18 recovery patterns in about 21 s, $0 |
| One agent vs a team, same small spec | One Sonnet: 44/44 in 6 min for $1.69. Planner plus doers: 42/44 in 64 min for $9.82 |

That last row matters as much as the others. Splitting work pays when the work breaks a limit: the context window, a crash,
or a backlog. A task that fits one window is cheaper with N = 1.

[FINDINGS.md](FINDINGS.md) has every experiment and what it taught us. [docs/demos.md](docs/demos.md) has the verification record.

## Repository

| Path | Contents |
|---|---|
| [`mas/`](mas) | The tool and its demos |
| [`tests/`](tests) | 42 tests with fake workers, so nothing depends on a model |
| [`docs/`](docs) | The [website](https://macetenth.github.io/mas/), demo details and the trip walkthrough |
| [`bench/`](bench/harness) | The single-agent vs swarm benchmark harness |
| [`lecture/`](lecture) | Source of the lecture decks behind the project |
| [`video/`](video) | Source of the explainer video |

Run the tests, with no LLM calls:

```bash
pip install pytest && python -m pytest tests/test_mas.py -q
```
