# Harness Orchestration + Planner — Implementation Specification

## Objective

Implement the first version of a Pi-based coding harness with two capabilities:

1. **Orchestration** — own workflow state and execute a structured plan sequentially.
2. **Planning** — run an isolated read-only Pi planner that inspects the repository and returns a validated plan.

The parent Pi session remains the coding executor.

## Core architecture

```text
User
 │
 │ /orchestrate <task>
 ▼
Orchestration Extension
 │
 ├── state machine
 ├── plan storage
 └── execution controller
        │
        ├──── spawn isolated Pi ────► Planner
        │                              │
        │                         structured Plan
        │                              │
        ◄──────────────────────────────┘
        │
        ▼
   User approval
        │
        ▼
Parent Pi Coding Agent
        │
   execute step 1
        │
   step_result(done)
        │
   execute step 2
        │
       ...
        ▼
    completed
```

The orchestrator is authoritative. Planner and executor are workers.

## V1 scope

Implement:

- `/orchestrate <task>`
- explicit orchestration state machine
- isolated planner Pi process
- read-only planner tools
- structured `Plan` schema
- runtime plan validation
- plan approval
- sequential execution
- per-step executor instructions
- `orchestration_step_result` tool
- `agent_settled` step advancement
- orchestration state persistence
- state restoration
- minimal status/error UI
- unit tests for state, schema, planner parsing, prompts, and persistence

Do not implement router, retries, replanning, reviewer, verifier, parallelism, MCP orchestration, model fallback, or automatic user-prompt interception.

## State model

```ts
export type OrchestrationPhase =
  | "idle"
  | "planning"
  | "awaiting_approval"
  | "executing"
  | "blocked"
  | "completed"
  | "failed";

export interface OrchestrationState {
  phase: OrchestrationPhase;
  task?: string;
  plan?: Plan;
  currentStep?: number;
  startedAt?: number;
  updatedAt?: number;
  error?: string;
}
```

Allowed transitions:

```text
idle
 ↓
planning
 ├── planner failure ─────► failed
 ↓
awaiting_approval
 ├── rejection ───────────► idle
 ↓
executing
 ├── step done ───────────► executing(next step)
 ├── step blocked ────────► blocked
 └── all steps done ──────► completed
```

Only the extension mutates orchestration state.

## Plan contract

```ts
export interface Plan {
  version: 1;
  goal: string;
  summary: string;
  assumptions: string[];
  steps: PlanStep[];
  risks: string[];
}

export interface PlanStep {
  id: string;
  title: string;
  description: string;
  files?: string[];
  acceptanceCriteria: string[];
  dependsOn?: string[];
  status?: "pending" | "done";
}
```

Validation must ensure:

- version is `1`
- at least one step exists
- step IDs are unique
- title and description are non-empty
- each step has acceptance criteria
- dependencies reference existing steps
- invalid planner output is rejected

## Planner

Run planning in an isolated Pi subprocess.

Planner capabilities:

```text
read
grep
find
ls
```

Planner must not have:

```text
write
edit
```

Avoid unrestricted shell access in V1.

Suggested interface:

```ts
export interface RunPlannerOptions {
  task: string;
  cwd: string;
  signal?: AbortSignal;
}

export async function runPlanner(
  options: RunPlannerOptions,
): Promise<Plan>;
```

Conceptual invocation:

```ts
const args = [
  "--mode",
  "json",
  "-p",
  "--no-session",
  "--model",
  plannerModel,
  "--tools",
  "read,grep,find,ls",
  "--append-system-prompt",
  plannerPromptPath,
  `Task: ${task}`,
];
```

Use `spawn()` with argument arrays and `shell: false`.

The planner runner must:

1. start Pi in the repository directory
2. parse its JSON event stream
3. locate the final assistant response
4. parse the response as JSON
5. validate it as a `Plan`
6. return the validated plan

Planner failures must be explicit.

## Planner prompt

The planner prompt must tell the agent to:

- inspect repository architecture
- identify relevant files
- identify dependencies
- identify existing tests
- identify risks
- produce minimal independently executable steps
- include acceptance criteria
- avoid implementation
- return only JSON matching the Plan schema

The planner must never modify files.

## `/orchestrate`

Register:

```text
/orchestrate <task>
```

Behavior:

1. Validate task is non-empty.
2. Reject if another orchestration is active.
3. Set phase to `planning`.
4. Persist state.
5. Run planner.
6. Validate returned plan.
7. Set phase to `awaiting_approval`.
8. Render plan.
9. Ask user for approval.
10. If approved, begin step `0`.
11. If rejected, return to `idle`.
12. On planner failure, transition to `failed`.

## Plan approval

Display:

```text
Goal:
<goal>

Steps:
1. <step>
2. <step>
3. <step>

Risks:
- <risk>
```

Use Pi confirmation UI.

Approval transitions to:

```ts
state.phase = "executing";
state.currentStep = 0;
```

V1 does not support plan editing or replanning.

## Executor

The parent Pi session executes the plan.

Only one step is active at a time.

Create:

```ts
export function buildExecutorStepPrompt(
  plan: Plan,
  step: PlanStep,
): string;
```

The executor instructions must include:

- overall goal
- current step
- description
- relevant files
- acceptance criteria
- requirement to work only on this step
- requirement to call `orchestration_step_result`

Inject instructions using `before_agent_start`.

Conceptually:

```ts
pi.on("before_agent_start", async (event) => {
  if (state.phase !== "executing") {
    return;
  }

  const step = getCurrentStep(state);

  return {
    systemPrompt:
      event.systemPrompt +
      buildExecutorStepPrompt(state.plan!, step),
  };
});
```

## Step-result tool

Register:

```text
orchestration_step_result
```

Input:

```ts
export interface StepResult {
  status: "done" | "blocked";
  summary: string;
  evidence?: string[];
  blocker?: string;
}
```

When `done`:

- mark current step done
- persist state
- terminate current continuation

When `blocked`:

- transition orchestration to `blocked`
- persist state
- record blocker
- terminate current continuation

Reject calls when orchestration is not executing.

The coding agent must not signal completion through prose alone.

## Step advancement

Use Pi's settled lifecycle event:

```text
agent_settled
```

When settled:

1. Ignore if orchestration is not executing.
2. Inspect current step.
3. If it was not marked done, transition to `blocked`.
4. If it was done and another step exists:
   - increment `currentStep`
   - persist state
   - send a message starting the next agent turn
5. If it was the final step:
   - transition to `completed`
   - persist state
   - notify user

The extension controls advancement, not the model.

## Persistence

Persist state as a custom Pi session entry:

```ts
pi.appendEntry(
  "harness-orchestration",
  state,
);
```

Restore the latest valid state during `session_start`.

Invalid restored state must fail safely to `idle`.

V1 does not need to automatically restart execution after reopening a session. Restoring the active step and notifying the user is sufficient.

## Suggested project layout

```text
harness/
├── package.json
├── extensions/
│   └── orchestration/
│       ├── index.ts
│       ├── orchestrator.ts
│       ├── state.ts
│       ├── planner/
│       │   ├── planner.ts
│       │   ├── prompt.md
│       │   └── schema.ts
│       ├── executor/
│       │   ├── step.ts
│       │   └── prompt.ts
│       └── ui/
│           └── plan.ts
└── config/
    └── harness.json
```

`index.ts` must primarily contain Pi wiring. Business logic belongs in the other modules.

## Configuration

Initial configuration:

```json
{
  "planner": {
    "model": "provider/model",
    "thinking": "high"
  },
  "executor": {
    "inheritModel": true
  }
}
```

Do not generalize this into the future router configuration yet.

## Tests

Test at minimum:

### State

- idle → planning
- planning → awaiting approval
- planning → failed
- approval → executing
- rejection → idle
- done step advances
- final step completes
- blocked result blocks workflow
- settled executor without step result blocks workflow

### Plan validation

- valid plan accepted
- empty plan rejected
- duplicate IDs rejected
- invalid dependencies rejected
- missing acceptance criteria rejected
- wrong version rejected

### Planner

- valid Pi event stream
- missing final response
- invalid JSON
- schema-invalid JSON
- non-zero Pi exit

### Executor prompts

Verify prompts contain goal, active step, description, acceptance criteria, and the structured completion instruction.

### Persistence

Verify valid state restores and corrupt state fails safely.

## Acceptance scenario

Given an active Pi session:

```text
/orchestrate add a health-check endpoint
```

The system must:

1. run an isolated read-only planner
2. produce and validate a structured plan
3. display the plan
4. require approval
5. execute only step 1
6. receive structured `orchestration_step_result`
7. advance to step 2 only after step 1 settles successfully
8. continue sequentially
9. mark the orchestration completed after the final step
10. persist state throughout the workflow

## Implementation order

1. Plan and state schemas.
2. Pure state transitions.
3. Planner subprocess.
4. Planner event/output parsing.
5. `/orchestrate`.
6. Plan approval.
7. Executor prompt injection.
8. Step-result tool.
9. `agent_settled` advancement.
10. Persistence/restoration.
11. Tests.
12. Cleanup and error handling.

Do not begin router, retry, verifier, reviewer, or replanner functionality until these acceptance criteria pass.

## Definition of done

The feature is complete when:

- extension loads successfully
- `/orchestrate` works
- planner is isolated and read-only
- planner output is schema validated
- execution requires plan approval
- execution happens one step at a time
- completion is reported through a custom tool
- orchestration advances deterministically
- blocked workflows do not auto-retry
- final completion is deterministic
- state persists and restores safely
- core logic is covered by automated tests
- no V2 routing/retry/verifier functionality has leaked into V1
::: ​​