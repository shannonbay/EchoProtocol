\# Project Echo

\## Build Specification: A State-Based LLM Agent Harness



\### 1. Objective



Build a lightweight, model-agnostic agent harness based on the Echo protocol.



The fundamental objective is to enable an LLM to execute complex, potentially long-running tasks without accumulating an ever-growing conversation transcript.



Unlike conventional conversational agents, Echo maintains an explicit, persistent, mutable data structure representing the agent's current computational state.



On every reasoning iteration, the LLM receives:



1\. A system prompt defining the Echo protocol and available operations.

2\. The current Echo state.

3\. Any relevant results from external operations.



The LLM returns a structured set of proposed state mutations and, optionally, an operation to execute.



The harness validates and applies those mutations, executes authorised operations, updates the state and invokes the LLM again.



Previous reasoning transcripts are not automatically included in subsequent iterations.



\*\*The Echo state is the authoritative representation of the agent's current execution context.\*\*



\### 2. Core architectural principles



The implementation must follow these principles:



\- Stateless reasoning iterations: each LLM invocation is independent of previous invocations, apart from information explicitly represented in the supplied state.

\- Persistent execution state: the Echo data structure survives between iterations and application restarts.

\- Explicit state mutation: the LLM proposes structured mutations rather than relying on conversational continuity.

\- Deterministic execution: the harness, not the LLM, controls state changes and external side effects.

\- Model independence: support different LLM providers through a common adapter interface.

\- Bounded working context: only relevant active state and selectively retrieved knowledge should be supplied to the LLM.

\- Recoverability: interrupted executions must be resumable.

\- Observability: state transitions and tool executions must be auditable.



Do not build a conventional chat agent with a task list attached. The state-based execution model is the central feature.



\### 3. Echo data structure



Implement a versioned JSON-based Echo state.



The initial schema should include:



\*\*Identity and execution\*\*

\- Unique execution ID.

\- State version.

\- Execution status.

\- Creation and modification timestamps.

\- Current iteration number.



\*\*Goals\*\*

\- Primary objective.

\- Success criteria.

\- Constraints.

\- Current status.



\*\*Execution stack\*\*

\- Nested procedures and tasks.

\- Current execution position.

\- Parent-child relationships.

\- Task status.

\- Local variables.

\- Inputs and outputs.

\- Dependencies.

\- Error information.



\*\*Working memory\*\*

\- Relevant observations.

\- Decisions.

\- Current hypotheses.

\- Important discoveries.

\- References to external resources.



\*\*Next operation\*\*

\- Proposed operation.

\- Required arguments.

\- Expected outcome.



\*\*Agent configuration\*\*

\- Available capabilities.

\- Model configuration.

\- Execution limits.

\- Permissions.



The structure must support arbitrary nested procedures and tasks.



Avoid unnecessarily complicated schemas. Start with a small set of clearly defined fields and allow controlled schema evolution.



\### 4. Mutable stack protocol



The execution stack is a central feature of Echo.



The LLM must be able to:



\- Push a new task or procedure onto the stack.

\- Create nested subtasks.

\- Suspend a procedure.

\- Resume a suspended procedure.

\- Complete and pop a procedure.

\- Return results to the parent procedure.

\- Maintain local variables and execution state.

\- Delegate tasks to external agents when supported.



The stack should provide an explicit representation of the agent's current execution path.



A completed subtask should not need to remain in the active stack. Its outcome can be retained in persistent knowledge or execution history.



\### 5. LLM interaction protocol



Every reasoning iteration should follow a strict request/response protocol.



\*\*Input\*\*



Construct the model context from:



\- System prompt.

\- Current Echo state, or a context-appropriate projection of it.

\- Relevant retrieved knowledge.

\- Relevant external operation results.



Do not include the previous conversation transcript.



\*\*Output\*\*



The LLM must return structured JSON containing:



\- A brief explanation of the intended transition.

\- One or more proposed state mutations.

\- An optional external operation to execute.

\- An optional next-operation designation.

\- An indication of whether the task is complete, blocked or requires user input.



Example:



```json

{

&#x20; "reason": "Research task completed; results need verification.",

&#x20; "mutations": \[

&#x20;   {

&#x20;     "op": "set",

&#x20;     "path": "/stack/0/status",

&#x20;     "value": "completed"

&#x20;   }

&#x20; ],

&#x20; "next\_operation": {

&#x20;   "type": "push\_task",

&#x20;   "arguments": {

&#x20;     "description": "Verify research findings"

&#x20;   }

&#x20; },

&#x20; "status": "running"

}

```



Use structured output or constrained JSON generation where supported.



The model must never directly modify persistent state.



\### 6. Mutation engine



Implement a dedicated mutation engine.



It must:



\- Validate mutations against the Echo schema.

\- Support a restricted set of mutation operations.

\- Reject invalid paths and unexpected fields.

\- Enforce state invariants.

\- Check expected state versions.

\- Apply accepted mutations atomically.

\- Increment the state version.

\- Record successful and rejected transactions.



Initial mutation operations:



\- `set`

\- `delete`

\- `increment`

\- `append`

\- `push`

\- `pop`

\- `merge`



Avoid unrestricted arbitrary JSON patching unless it can be safely validated.



The mutation engine must reject attempts to modify protected fields or bypass execution permissions.



\### 7. Execution engine



Implement an execution engine that interprets approved operations.



Initially support:



\- Internal Echo stack operations.

\- Function calls.

\- External tool calls.

\- Task completion.

\- Yielding execution.

\- Error handling.

\- User-input requests.



Separate reasoning from execution.



The LLM proposes what should happen. The execution engine determines whether it is permitted and performs it.



Tool results must be written back into Echo state before the next reasoning iteration.



Never assume a tool operation succeeded merely because the LLM requested it.



Implement configurable limits for iterations, execution time and tool usage.



\### 8. Memory architecture



Separate memory into three distinct layers.



\*\*Active state\*\*



The compact representation of the current execution context. This is supplied to the LLM on each iteration.



\*\*Persistent knowledge\*\*



Information accumulated during execution that may be useful later.



Examples include:

\- Completed task outcomes.

\- Reusable procedures.

\- Research findings.

\- Important decisions.

\- Verified facts.



Knowledge should be selectively retrieved rather than automatically injected into every model invocation.



\*\*Execution history\*\*



An append-only audit log containing:

\- State mutations.

\- Model invocation metadata.

\- Tool calls.

\- Tool results.

\- Errors.

\- State transitions.



Execution history must not automatically become part of subsequent model context.



Implement the initial system without requiring a vector database. A simple indexed storage mechanism is sufficient. Design the retrieval interface so semantic search can be added later.



\### 9. Context management



Context efficiency is a primary design objective.



Implement a context builder that determines what information the LLM needs for the next reasoning iteration.



It should include:

\- The primary goal and success criteria.

\- The active execution stack.

\- Relevant local variables.

\- Immediate dependencies.

\- Relevant working memory.

\- Relevant tool results.

\- Available operations.



It should exclude:

\- Previous reasoning transcripts.

\- Irrelevant completed tasks.

\- Unrelated tool outputs.

\- Redundant historical information.



Introduce configurable context-size limits and instrumentation to measure token consumption.



Do not silently truncate important state. If the active state exceeds the context budget, use structured summarisation or selective projection while preserving the complete canonical state externally.



\### 10. Persistence and recovery



Implement persistent storage for:



\- Current Echo state.

\- Execution history.

\- Persistent knowledge.

\- Tool execution records.



The system must support:



\- Saving after every successful state transition.

\- Resuming interrupted executions.

\- Detecting incomplete operations.

\- Avoiding duplicate external side effects.

\- Reconstructing previous state versions from the execution log.



Use transactional persistence where possible.



External tool calls must support idempotency or explicit recovery handling.



\### 11. Model adapter



Create a provider-independent LLM interface.



The harness should not be tightly coupled to a particular model or provider.



Support:

\- Configurable model selection.

\- Structured JSON responses.

\- Token usage reporting.

\- Retry handling.

\- Timeout handling.

\- Provider-specific configuration.



Initially implement one working provider, but make adding another straightforward.



\### 12. User interface



Keep the initial interface simple.



Provide a basic CLI that allows users to:



\- Start a new Echo execution.

\- Supply an objective.

\- Inspect the current state.

\- Inspect the execution stack.

\- View recent state transitions.

\- Pause and resume execution.

\- Provide additional instructions.

\- Cancel execution.



The user should be able to inspect the agent's actual computational state, not just its conversational responses.



\### 13. Testing



Create automated tests covering:



\*\*Protocol\*\*

\- Valid structured model responses.

\- Invalid JSON.

\- Invalid mutations.

\- Unexpected operations.



\*\*Execution\*\*

\- Nested task creation.

\- Stack push/pop behaviour.

\- Task completion.

\- Tool invocation.

\- Error recovery.

\- Interrupted execution.



\*\*Persistence\*\*

\- Saving and loading state.

\- Resuming after restart.

\- State version consistency.

\- Transaction rollback.



\*\*Context management\*\*

\- Previous transcripts are not replayed.

\- Context remains bounded as execution history grows.

\- Relevant knowledge can be retrieved.

\- Important state is not silently lost.



\### 14. Initial demonstration



The first end-to-end demonstration should be deliberately modest.



Give Echo the following objective:



"Research three approaches to implementing authentication in a Node.js application, compare their advantages and disadvantages, and produce a recommendation."



The agent should:



1\. Decompose the objective into subtasks.

2\. Create nested procedures on its execution stack.

3\. Research each approach using available tools.

4\. Store relevant findings in persistent knowledge.

5\. Compare the findings.

6\. Produce a recommendation.

7\. Verify that all success criteria have been met.

8\. Complete the overall objective.



Run this demonstration for enough iterations to establish that the system does not rely on conversational history.



\### 15. Development approach



Build incrementally.



First implement the Echo state schema, mutation engine and persistence layer.



Next implement the LLM interaction protocol and execution loop.



Then introduce tools, retrieval, error recovery and the CLI.



Do not prematurely introduce multi-agent orchestration, sophisticated vector databases, elaborate planning frameworks or unnecessary abstractions.



The initial objective is to demonstrate that a single LLM can reliably execute a multi-step task through repeated, independent reasoning iterations using only a persistent structured state.



\### 16. Definition of success



The project is successful when:



1\. An LLM can execute a multi-step task using the Echo protocol.

2\. Each reasoning iteration receives the current state rather than an accumulating transcript.

3\. The agent can create and execute nested procedures.

4\. State mutations are validated and auditable.

5\. Execution can be interrupted and resumed.

6\. Context consumption does not grow simply because more iterations have occurred.

7\. The system is independent of any particular LLM provider.



The overarching architectural principle:



\*\*The LLM is the reasoning engine. Echo is the persistent computational state. The harness is the execution environment.\*\*



Keep these responsibilities separate.

