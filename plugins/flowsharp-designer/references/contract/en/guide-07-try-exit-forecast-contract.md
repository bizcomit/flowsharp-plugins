# Try exit: forecast contract

`POST /api/v1/flows/:id/simulate-rules` and MCP `simulate_flow_rules` call the same core service. The REST body contains neither `flowId` nor `tenantId`; MCP adds `flowId` and uses the key's tenant. The canonical schemas are `RuleSimulationRequestSchema` and `RuleSimulationResultSchema`. These are temporary trial inputs, not persisted `FlowDesignPayload` properties. Use `validate_flow_design` to check saveability and publishability.

| Field | Shape / meaning |
|---|---|
| `statusId` | Required phase ID from the saved design or request design |
| `mode` | `evaluation` (default) or `timeout` |
| `design` | Complete `FlowDesignPayload`, including unsaved changes; allowed only for a Draft |
| `cause` | `ordinary` or `event`; received events activate a Human phase's event channel |
| `input.data` | JSON object; maximum depth 10 |
| `input.title`, `input.score`, `input.metadata` | Trial title and metadata. Use the case score before the simulated outcomes of this phase |
| `input.tasks[]` | Up to 50, belonging to the selected phase, with no duplicates. `status`: Pending, Running, AwaitingHuman, Done, Skipped, Failed. Omitting a task means NotStarted. Optional: `outcome`, `note` (max 4,000 characters), `rating`, `errorCode` for supported participant-contact codes, `retryPending` |
| `input.receivedEvents[]` | Up to 20, `{ eventName, payload? }`; payload is a JSON object. Names outside the phase subscriptions are ignored with a warning |
| `input.awaitingWip` | Reproduces the WIP queue; reserves no capacity |

Overall limit: 1 MiB. The core service and REST return 422 for out-of-phase tasks and unsupported states with `details[].path`, without values. The MCP transport may reject the argument shape first with `INVALID_ARGUMENT`. Missing phase: 404. Missing rule destination: excluded with `TARGET_NOT_IN_DESIGN`. A rule targeting a present phase without an allowed edge returns 422 for a request design; an inconsistent saved design is declared not simulatable. Loop/final phases return `not_simulatable` without a partial result. Runtime child-item relations and Loop views are not reconstructed.

Synthetic example for a Draft (IDs must belong to the design used for the trial):

```json
{
  "mode": "evaluation",
  "statusId": "phase-approval",
  "input": {
    "data": { "amount": 1200 },
    "score": 2,
    "tasks": [{ "taskId": "task-approval", "status": "Done", "outcome": "approve" }],
    "receivedEvents": [],
    "awaitingWip": false
  }
}
```

An unsaved `design` can be added to this request only for a Draft. Example response, omitting optional diagnostics:

```json
{
  "simulation": { "kind": "forecast", "guarantee": false, "mode": "evaluation", "designSource": "saved", "flowStatus": "Draft", "flowRevision": 1 },
  "outcome": "transition",
  "winningRule": { "ruleId": "rule-approve", "priority": 1, "isDefault": false },
  "target": { "statusId": "phase-approved", "name": "Approvata" },
  "via": "rules",
  "blocked": null,
  "score": {
    "input": 2,
    "tasks": 10,
    "total": 12,
    "byTask": [{ "taskId": "task-approval", "outcome": "approve", "score": 10 }]
  },
  "rules": [
    { "ruleId": "rule-approve", "priority": 1, "isDefault": false, "result": "matched" },
    { "ruleId": "rule-default", "priority": 99, "isDefault": true, "result": "not_evaluated", "reason": "HIGHER_PRIORITY_MATCHED" }
  ],
  "notExecuted": [{ "kind": "sub_items" }, { "kind": "task", "taskId": "task-approval", "type": "Manual" }],
  "warnings": []
}
```

`outcome`: transition, blocked, waiting, no_match, not_simulatable. `via`: rules, default, explicit-target, single-allowed or null. `blocked` provides a reason, named tasks with states and missing fields; `winningRule` and `target` may be null. `rules[].result`: matched, not_matched, error, inert, not_evaluated, excluded. Notes describe shape and reason without entered values. Rules after the first true rule are not evaluated; exhausted JS budget produces `excluded/JS_BUDGET`.

When present, `score` gives the trial’s starting score, the sum of configured completed outcomes and the total used by the rules. In this example, the design gives the `approve` outcome 10 points. `byTask` lists each nonzero contribution.

For deadline decisions, set `mode: timeout`: an explicit destination has no winning rule (`winningRule: null`); preliminary recovery of already registered events is preserved. A self-loop returns blocked/TIMEOUT_SELF_LOOP; no configured deadline produces warning TIMEOUT_NOT_CONFIGURED and the trial proceeds. Blocking Manuals and held events use the engine's reasons. Secret variables are absent and rules using them remain unevaluated (`SECRET_VARIABLE_NOT_SIMULATED`); public variables are read without returning their values. Rules that read tasks of other phases remain unevaluated (`TASK_OUTSIDE_PHASE_NOT_SIMULATED`): the trial only knows the phase's tasks. A rule with no destination is ignored, as when the design is saved, and does not decide the outcome. If an unevaluated rule has equal or higher priority than the winner, or no evaluated rule is true, the outcome is `not_simulatable` with reason `OUTCOME_DEPENDS_ON_UNSIMULATED_RULE` and one warning with the same code per deciding rule: no destination. `notExecuted` declares tasks, phase AI and child items without running them.

No input is saved or logged. The forecast creates no item, task, event, history, audit, outbox or job and calls no provider, webhook or Auto script. Outcomes and outputs from those activities are inputs. Every result requires `guarantee: false`: it does not certify a real item's future behaviour or a chain of phases. Admin/FlowDesigner role, scope and read ACL apply; 30/min per REST user or MCP key. Errors are documented in the API reference.

The service adds no domain writes. Common authentication may update session or key metadata or record security denials without including trial inputs.
