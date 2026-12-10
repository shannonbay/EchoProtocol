# Project Echo

## Build specification: a state-based agent harness

Version 2. Version 1 is in this file's git history. The main changes are:

- the execution stack is now a task tree, after Quarterdeck's plans;
- the model is invoked once per task, not once per mutation step;
- each invocation sees a windowed view of the tree, not the whole state;
- the model talks to the harness through tools, not free-form JSON patches.

---

### 1. Objective

Build a lightweight, provider-independent harness that lets an LLM carry out long, multi-step work without an ever-growing transcript.

Echo keeps an explicit, persistent **task tree** as the authoritative record of the work. The harness repeatedly:

1. picks the next task that is ready to run (the **focus**);
2. builds a **task brief**: a bounded, windowed projection of the tree around the focus;
3. starts a fresh model **invocation** with that brief and a fixed set of tools;
4. lets the model work the task through tool calls until it ends the invocation with one **outcome**: complete, decompose, yield or fail;
5. validates the outcome, applies it to the tree atomically, persists it, and goes back to step 1.

An invocation's own transcript (its turns and tool results) lives only for that invocation and is never replayed into another one. Everything that must carry over has to be written into the tree or the knowledge store.

> **The LLM is the reasoning engine. The task tree is the persistent computational state. The harness is the execution environment.**

### 2. Core principles

- **Stateless invocations.** Each invocation starts cold. It knows only what its brief and tools give it.
- **Persistent state.** The task tree, knowledge and history survive across invocations and restarts.
- **Explicit outcomes.** The model changes state only through typed Echo tools that the harness validates. It never writes storage directly.
- **The harness is in control.** Code, not the model, picks the focus, applies changes, runs tools, enforces limits and checks permissions.
- **Bounded context.** The brief's size depends on the tree's depth and the focus task's neighbourhood, not on how many invocations have run or how big the tree is overall.
- **Provider independence.** Models plug in through adapters. The Claude API is the first, and the harness never depends on it.
- **Recoverability.** A crash at any point leaves a consistent state that the harness can resume, with uncertain side effects flagged rather than silently repeated.
- **Observability.** Every state change, invocation and tool call is recorded, and the user can print the exact brief any task would receive.

The task tree is the product. Do not build a chat agent with a to-do list attached.

### 3. Implementation choices

- **Language:** TypeScript on Node.js, matching Quarterdeck so ideas and code can move between the projects.
- **Storage:** SQLite (WAL mode), with FTS5 for knowledge search. One database file per Echo home directory.
- **Packaging:** a library (`echo-core`) with three front ends: a CLI (`echo`), an MCP server (used by the Claude Code adapter in §11 and available for inspection tools), and a programmatic API so other programs can embed the harness.

### 4. Data model

Start small. Add fields only when a test or the demonstration needs them. Every table has `created_at` and `updated_at`.

#### 4.1 Run

One execution of Echo against one objective.

| Field | Meaning |
|---|---|
| `id` | Unique run ID. |
| `version` | Incremented by every committed state transition in the run. |
| `status` | `ready`, `running`, `paused`, `awaiting_input`, `completed`, `failed` or `cancelled`. |
| `objective` | The primary goal, as given by the user. |
| `success_criteria` | List of statements that must be shown to hold before the run completes. |
| `constraints` | List of rules every task must respect. |
| `instructions` | Additional user instructions added while the run is under way, each with an optional target task ID. |
| `config` | Model profile, limits and permissions (§10). |
| `invocation_count` | Number of invocations started. |

#### 4.2 Task

A node in the run's tree. The root task is `1` and holds the objective. Children have dotted IDs (`1.2`, `1.2.3`), as in Quarterdeck: the parent of `1.2.3` is `1.2`, tree order is numeric per segment, and a new child takes the highest existing child index plus one, so IDs are never reused.

| Field | Meaning |
|---|---|
| `id` | Dotted tree address. Never changes. |
| `goal` | What the task must achieve, in one or two sentences. |
| `status` | See §5.1. |
| `inputs` | Values the parent passed in when it created the task. |
| `locals` | The task's working variables: a JSON object the task's own invocations can read and change. |
| `result` | A short outcome summary, capped (default 1,500 characters). This is how results flow up to the parent. |
| `result_refs` | IDs of knowledge entries that hold the full outcome. |
| `depends_on` | Task IDs that must be completed before this task can run. |
| `acceptance_criteria` | Optional list of statements the completer must give evidence for, one per item. |
| `verify_command` | Optional command that must exit 0 before the task can complete (needs permission, §10). |
| `checkpoint` | The note the last yielding invocation left for the next one. |
| `attempts` | Number of invocations that have worked this task. |
| `error` | The last failure or rejection, if any. |

The schema has a `schema_version`. Changes go through numbered migrations.

#### 4.3 Knowledge

Information worth keeping that is fetched on demand, not injected wholesale.

| Field | Meaning |
|---|---|
| `id` | Unique ID. |
| `kind` | `finding`, `decision`, `fact`, `procedure` or `artifact`. |
| `title` | One line. Shown in briefs. |
| `body` | Full content. Read only through `echo_read`. |
| `tags` | Free-form tags for retrieval. |
| `source_task` | The task that wrote it. |

Retrieval goes through a `KnowledgeIndex` interface (`search(query, k)`, `get(id)`). The first implementation uses SQLite FTS5. Semantic search can be added later behind the same interface.

#### 4.4 History

An append-only log. It is never fed to the model.

- **`events`**: one row per committed transition, holding `run_id`, the run `version` it produced, its kind, the invocation ID, and the post-image of every row it changed. Replaying events rebuilds any earlier version of the run.
- **`invocations`**: one row per invocation: task, attempt, adapter, model, start and end times, outcome, turns, token usage (input, output, cache read and write), estimated cost, brief size in tokens, and stop reason.
- **`tool_calls`**: one row per tool call: invocation, sequence number, tool name, arguments, effect class (§8.2), status (`intended`, `succeeded`, `failed` or `rejected`), result or error, and timings.
- **`rejections`**: every Echo operation the harness refused, with the reason.

Storing full invocation transcripts is optional (config `history.transcripts`, off by default) and meant for debugging only.

### 5. Task lifecycle and scheduling

#### 5.1 Statuses

| Status | Meaning |
|---|---|
| `pending` | Not yet started, or yielded and waiting to be picked up again. |
| `active` | An invocation is working it. At most one task per run is active (§16 covers parallelism later). |
| `waiting` | It has decomposed and is waiting for its children to resolve. |
| `blocked` | It yielded because it cannot proceed without something outside its control. Unblocked by a user instruction or by the parent. |
| `awaiting_input` | It asked the user a question. Unblocked by `echo answer`. |
| `completed` | Done; `result` is final. |
| `failed` | It gave up, or ran out of attempts. |
| `abandoned` | Its parent, or the user, cancelled it. |

Completed, failed and abandoned tasks are **resolved**.

#### 5.2 Choosing the focus

The harness picks the focus deterministically: the first task in tree order that is **ready**. A task is ready when:

- its status is `pending`, or it is `waiting` and every child is resolved; and
- every task in `depends_on` is completed; and
- it has not exhausted `limits.attempts_per_task`.

Depth-first tree order means a decomposed task's children run before the next sibling of their parent. When a `waiting` task is picked because its children have resolved, the invocation is a **resumption**: its brief carries the children's results, and its job is to combine them (or decompose further).

If no task is ready and the root is not resolved, the run goes to `awaiting_input` (when any task is `awaiting_input` or `blocked`) or `failed` (a deadlock, recorded with an explanation).

The run completes when the root task completes. The root can complete only when every success criterion has evidence (§7.2).

### 6. Invocation protocol

#### 6.1 What the model gets

- **System prompt:** a fixed description of the Echo protocol, the outcomes and the rules. It is identical across invocations, so providers that cache prompt prefixes can reuse it.
- **Tools:** the Echo tools (§7) plus the domain tools that config permits (§8). The tool list is also fixed for a given run, for the same reason.
- **Brief:** the first user message, built by the context builder (§9).

Nothing from any earlier invocation is included except what reaches the brief through the tree and knowledge.

#### 6.2 How it ends

The model works through tool calls and must end the invocation by calling exactly one **outcome tool**: `echo_complete`, `echo_decompose`, `echo_yield` or `echo_fail`. Once an outcome is accepted, the harness ends the invocation; the model gets no further turn.

If the model stops without calling an outcome tool, the harness sends one reminder naming the four outcomes. If it stops again, the harness records the invocation as an implicit yield with no checkpoint, notes the protocol violation in `error`, and returns the task to `pending`.

The harness does not force a tool call through the provider (some providers, including current Claude models, reject forced tool choice). The system prompt and the reminder carry the rule.

#### 6.3 Leases and version checks

Starting an invocation sets the focus task to `active` and issues a **lease**: the invocation ID plus the run version at the time. Every Echo operation is checked against the lease. The harness rejects it if the task is no longer the leased active task, or if the user paused, cancelled or edited the run in a way that touches the task (version moved on through a user event). A rejected operation returns an error result to the model; a revoked lease ends the invocation.

#### 6.4 Invocation limits

Each invocation has limits from config: model turns, tool calls, total tokens, and wall-clock time. When about 80% of any limit is used, the harness adds one note to the next tool result telling the model to save its progress with `echo_yield`. At the hard limit the invocation is cut off; the task returns to `pending` with its attempt counted. Anything already saved through `echo_set_locals` or `echo_remember` survives, because those are committed as they happen.

### 7. Echo tools

All Echo tool inputs have strict JSON schemas (no extra properties). The harness validates every input again before acting on it, whatever the provider guarantees.

#### 7.1 Working tools (non-terminal)

Each is committed in its own transaction as soon as it is called.

| Tool | Effect |
|---|---|
| `echo_set_locals` | Applies a list of operations to the focus task's `locals`: `set`, `delete`, `increment`, `append`, `merge`. Paths are JSON Pointers relative to `locals`. Nothing outside `locals` can be addressed. |
| `echo_remember` | Writes a knowledge entry (kind, title, body, tags) and returns its ID. |
| `echo_recall` | Searches knowledge; returns IDs and titles (top *k*, default 8). |
| `echo_read` | Returns one knowledge entry's body, or one task's full record by ID. Reads outside the brief's window count against a per-invocation cap (default 10) so the window cannot be bypassed wholesale. |
| `echo_abandon_child` | Abandons one of the focus task's own unresolved children, with a reason. Only valid during a resumption. |

#### 7.2 Outcome tools (terminal)

Each outcome is validated and then applied, together with the task's status change, in one transaction.

- **`echo_complete { result, result_refs?, evidence? }`**
  - `result` is required and must fit the cap; longer material goes into knowledge first, then into `result_refs`.
  - If the task has `acceptance_criteria`, `evidence` must contain one entry per criterion.
  - If it has a `verify_command`, the harness runs it; a non-zero exit rejects the completion.
  - Completing the root also requires one evidence entry per run success criterion.
  - A task with unresolved children cannot complete.
  - If a check fails, the harness returns the reason to the model as an error, and the model can fix the problem and try again within the same invocation.
- **`echo_decompose { subtasks[], note? }`**: creates children, each with `goal`, optional `inputs`, `depends_on` (sibling IDs or earlier tasks only) and `acceptance_criteria`. Sets the focus task to `waiting` and saves `note` as its checkpoint. Limits: `limits.max_children` per call and `limits.max_depth` for the tree.
- **`echo_yield { checkpoint, reason, question? }`**: `reason` is one of:
  - `progress`: back to `pending` to continue in a later invocation;
  - `blocked`: to `blocked`;
  - `needs_input`: to `awaiting_input`, and `question` is required and shown to the user.
- **`echo_fail { error, retryable }`**: if `retryable` and the task has attempts left, it returns to `pending`; otherwise it goes to `failed`. The parent then becomes ready and sees the failure in its brief, and decides what to do: add a replacement subtask, work around it, or fail itself.

#### 7.3 Invariants the harness enforces

- IDs are never reused or changed.
- At most one active task per run.
- A task completes only when all its children are resolved.
- Resolved tasks cannot be changed by the model. The user can reopen one through the CLI, which is recorded as a user event.
- An invocation can change only its focus task, create that task's children, abandon those children, and write knowledge.
- `result` length, tree depth, children per call and attempts per task stay within limits.
- The model cannot change `objective`, `success_criteria`, `constraints`, `config` or any permission.

### 8. Domain tools and side effects

#### 8.1 Registry

Domain tools (web search, file reading, HTTP, shell and so on) are registered with:

- a name, description and JSON schema;
- an **effect class**: `read` (no side effects), `idempotent` (safe to repeat with the same arguments or idempotency key) or `effectful` (not safe to repeat);
- the permission that gates it.

A run's config lists the tools it may use. The harness checks permission on every call; the model's request is never taken as authority.

Provider-hosted tools (for example web search running on the provider's servers) are allowed when config permits them. The harness records their calls and results from the provider's response.

#### 8.2 Side-effect safety

1. Before an `idempotent` or `effectful` tool runs, the harness commits a `tool_calls` row with status `intended`, then runs the tool, then records the outcome.
2. Each call gets an idempotency key (`invocation ID : sequence number`) that tools which support one must use.
3. On recovery, an `intended` row with no outcome is an **unconfirmed operation**. The harness never re-runs an `effectful` one automatically. It lists it in the next brief for that task, and the model must check whether it happened before deciding what to do.
4. A tool result is written to the database before it is returned to the model. The harness never assumes success because the model asked for something.

### 9. Context builder

The context builder turns the tree into the focus task's brief. It is a pure function of the stored state and config, and the CLI can print its output for any task (`echo brief`).

#### 9.1 The window

| Section | Contents |
|---|---|
| Run | Objective, success criteria, constraints, and run-level instructions. |
| Ancestors | The chain from the root to the parent: ID, goal and status for each, plus instructions targeted at any of them. |
| Focus | The full task record: goal, inputs, locals, acceptance criteria, checkpoint, attempts, last error, and task-level instructions. |
| Children | (Resumptions only) each child's ID, goal, status, `result` or error, and `result_refs` titles. |
| Siblings | Each sibling's ID, goal, status and `result` (in tree order). |
| Dependencies | For each `depends_on` task outside the window: ID, goal and `result`. |
| Knowledge | Titles and IDs of entries the window references through `result_refs`, plus the top *k* (default 3) search hits for the focus goal. Titles only; the model calls `echo_read` for bodies. |
| Unconfirmed operations | Any found during recovery (§8.2). |
| Budget | The invocation's limits, so the model can pace itself. |

Quarterdeck's `buildContext` (`Quarterdeck/mcp/src/context.ts`) is the model for this: focus in full, parent and siblings and children summarised. Echo adds the full ancestor chain, dependency results, and knowledge titles.

#### 9.2 Excluded

Earlier invocation transcripts, tool results from other invocations, resolved tasks outside the window, history, and knowledge bodies.

#### 9.3 Budget

Config sets a brief budget in tokens (default 8,000). The builder measures every brief (with the adapter's token counter if it has one, otherwise an estimate) and records the size in `invocations`. If the brief is over budget, it shrinks in this order, and stops as soon as it fits:

1. Collapse completed siblings beyond the nearest few (default 5) into a single line with counts.
2. Replace long sibling and child results with their first sentence and their `result_refs`.
3. Drop knowledge search hits.
4. Shorten ancestor goals to their first sentence.

The run section, the focus record, children's statuses and the outcome rules are never cut. If the brief still does not fit, the harness does not truncate it silently: it fails the invocation before it starts, with an error that names the oversized section, and pauses the run for the user.

### 10. Configuration and limits

- **Model profile:** adapter, model ID, reasoning settings (such as effort), maximum output tokens, timeouts, retries, and provider-specific options. A run can switch profiles between invocations; profiles are named in a config file.
- **Invocation limits:** turns, tool calls, tokens, and wall-clock time.
- **Run limits:** invocations, total tokens, estimated cost, wall-clock time, tree depth, children per decompose call, and attempts per task. Reaching a run limit pauses the run with the reason recorded; it never deletes state.
- **Permissions:** which domain tools are allowed, whether `verify_command` may run, and which directories and hosts tools may touch.

### 11. Model adapters

The harness supports two kinds of adapter.

#### 11.1 Turn adapters (the harness runs the loop)

```ts
interface TurnModel {
  /** One model turn: given the conversation so far, return the next assistant turn. */
  next(request: TurnRequest, signal: AbortSignal): Promise<TurnResponse>
  countTokens?(request: TurnRequest): Promise<number>
}
```

`TurnRequest` holds the system prompt, tool definitions and messages in a provider-neutral form. `TurnResponse` holds text, tool calls, the stop reason, and usage. The harness's own invocation loop executes every tool call itself, so permissions, side-effect records and audit are the same for every provider. This is the main kind.

**First implementation: Claude API** (`@anthropic-ai/sdk`, Messages API, manual tool loop).

- Echo tools are declared with `strict: true`, and `tool_choice` stays `auto` (§6.2).
- The system prompt and tool list are marked for prompt caching. Within an invocation, every turn after the first reuses the cached prefix.
- Long requests stream (`messages.stream(...).finalMessage()`).
- Thinking blocks returned by the model are sent back unchanged on later turns of the same invocation.
- `stop_reason` is checked before content: `refusal` ends the invocation as a failed attempt with the refusal category recorded; `max_tokens` counts as a protocol violation and is retried once with more room.
- Usage, including cache reads and writes, is recorded per turn.
- Model ID, effort and fallback options come from the model profile; nothing is hard-coded.

Adding another provider means writing one more `TurnModel`.

#### 11.2 Agent adapters (an external agent runs the loop)

```ts
interface AgentRunner {
  /** Run one whole invocation in an external agent that calls Echo tools over MCP. */
  run(invocation: InvocationSpec, signal: AbortSignal): Promise<AgentRunReport>
}
```

The harness starts an MCP server scoped to one lease, which exposes the Echo tools, and launches the agent with the brief.

**First implementation: Claude Code in headless mode** (`claude -p`, with Echo's MCP server in its MCP config and its built-in tools limited to an allowlist). It runs on whatever login Claude Code has, including a subscription, which makes it the cheap way to try Echo against a real model during development.

Guarantees are weaker and the adapter is labelled that way: Claude Code runs its own built-in tools, so the harness sees those calls only through Claude Code's output stream, cannot check their permissions call by call, and cannot apply §8.2 to them. Echo tools still go through the harness and keep every guarantee.

#### 11.3 Scripted adapter

A `TurnModel` that replays fixture files of scripted turns. It has a **record** mode that wraps a real adapter and saves its turns as fixtures. Nearly every test uses it, so the test suite costs nothing to run.

### 12. Persistence and recovery

- Every committed transition writes its state change and its `events` row in one SQLite transaction. The run `version` increments with it.
- `echo_set_locals` and `echo_remember` commit as they happen, so work saved during an invocation survives a crash.
- On start, the harness looks for an `active` task (an interrupted invocation). It returns that task to `pending`, counts the attempt, and flags any unconfirmed operations (§8.2). The next invocation of that task sees its locals, checkpoint and flags.
- `echo history --version N` rebuilds any earlier state version from `events`.

### 13. CLI

| Command | Purpose |
|---|---|
| `echo start "<objective>" [--criterion ...] [--constraint ...] [--profile p]` | Create a run. |
| `echo run <run> [--max-invocations n]` | Run until the run ends, hits a limit, or needs the user. |
| `echo status <run>` | Run status, version, counts, usage and cost. |
| `echo tree <run> [--task id]` | The task tree, or the window around one task. |
| `echo brief <run> <task>` | The exact brief that task would get next, with its token count. |
| `echo log <run> [--last n]` | Recent transitions, invocations and tool calls. |
| `echo show <run> <task>` | One task's full record and attempt history. |
| `echo pause` / `resume` / `cancel <run>` | Lifecycle control. Pause and cancel take effect at the next turn boundary. |
| `echo tell <run> [--task id] "<instruction>"` | Add an instruction; it unblocks a `blocked` task it targets. |
| `echo answer <run> <task> "<answer>"` | Answer an `awaiting_input` task. |
| `echo knowledge <run> [query]` | Search or list knowledge. |
| `echo history <run> --version n` | Rebuild and show an earlier version. |

### 14. Testing

Unless stated, tests use the scripted adapter.

- **Protocol:** valid outcomes; invalid tool inputs; operations outside the focus; a second outcome in one invocation; an invocation that stops without an outcome; refusals and `max_tokens` stops.
- **Tree:** decompose, then resume with children's results; dependencies hold back a task until they complete; ID allocation with gaps; depth and width limits; abandoning children; a failed child returning control to its parent; deadlock detection.
- **Gates:** acceptance-criteria evidence; `verify_command` pass and fail; root completion needs success-criteria evidence.
- **Execution:** permission refusals; effect classes; idempotency keys; unconfirmed operations after a simulated crash between `intended` and the outcome.
- **Persistence:** save and load; resume after restart mid-invocation; version consistency; rollback of a failed transaction; rebuilding an earlier version from events.
- **Context:** no transcript from one invocation reaches another; brief size stays flat as the invocation count grows (run 200 invocations on a fixed-shape tree and compare brief sizes); brief size grows only with depth and neighbourhood; the shrinking order in §9.3 is applied, and protected sections are never cut; an oversized brief fails loudly instead of being truncated.
- **Adapters:** a contract test suite that every `TurnModel` must pass. Against the real Claude API it runs only when explicitly enabled, on a small budget.

### 15. Demonstration

Objective:

> Research three approaches to implementing authentication in a Node.js application, compare their advantages and disadvantages, and produce a recommendation.

Success criteria: three distinct approaches researched with sources; a comparison covering security, complexity and maintenance; a recommendation with its reasoning.

The expected shape is: root decomposes into three research tasks and a comparison task that depends on them; each research task stores its findings in knowledge and completes with a short result; the comparison task reads them and completes; the root resumes, writes the recommendation, gives evidence for each criterion, and completes.

The demonstration passes when:

- the run completes through at least two levels of the tree;
- `echo log` shows every invocation with its brief size, and none of those sizes trend upward with invocation count;
- interrupting the process in the middle of a research task, then running `echo run` again, finishes the run with the interrupted task resumed from its checkpoint;
- the same run completes with both the Claude API adapter and the Claude Code adapter.

### 16. Development order

1. Schema, migrations, task-ID helpers, and the scripted adapter.
2. Echo tools, outcome validation, invariants, and the event log.
3. Scheduler, context builder, and brief budget; `echo brief` and `echo tree`.
4. Invocation loop with the scripted adapter; recovery.
5. Claude API adapter, model profiles, and usage and cost accounting.
6. Domain tool registry and side-effect records; web search for the demonstration.
7. The rest of the CLI, then the Claude Code adapter.
8. The demonstration.

Out of scope for now: running sibling tasks in parallel (the tree and leases make this a natural next step), agents other than the run's own model working delegated tasks, vector search, and a graphical interface.

### 17. Definition of success

1. A model can carry out a multi-step objective through Echo, one invocation per task.
2. Each invocation receives a windowed brief, never another invocation's transcript.
3. The model can decompose tasks into nested subtasks and combine their results.
4. Every state change is validated, recorded and replayable.
5. A run can be interrupted at any point and resumed without repeating unsafe side effects.
6. Brief size does not grow with the number of invocations, and is measured.
7. The harness runs on the Claude API, and adding another provider takes only a new adapter.
