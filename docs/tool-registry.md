# Tool Registry — AI Agent Tool-Calling Starter

> **Status: draft specification for a blueprint. No code has been run in production. Nothing here is a claim about a deployed system.**

## Purpose

The tool registry is the safety boundary for the agent. It is a small, explicit list of actions the agent may call. Anything not on the list cannot run, no matter how confidently the model asks for it.

This document defines how a tool gets into the registry, what each entry must state, how calls are validated and authorised, which actions need human approval, and what is recorded when a call runs or fails.

## Principles

- Allow list only. Registration is explicit. There is no discovery, no wildcard, and no general purpose run command.
- Validate before authorise, authorise before execute. A call that fails any step stops there.
- Human approval for sensitive actions. No exception for urgency and no exception for a confident model.
- Audit everything. A call that is not logged is a call that cannot be investigated.
- Fail closed. An unclear state stops the action. It never runs on a guess.

## What a registry entry must state

Every tool in the registry has one entry with all of the following. An incomplete entry is not registered.

| Field | What it states |
| Name | A stable identifier, for example `lookup_knowledge` |
| Purpose | What the tool does, in plain language, and what it does not do |
| Tier | Read only, write low risk, or sensitive |
| Input schema | The exact fields, types, required fields, and value limits |
| Output | What the tool returns, and what it never returns, for example raw secrets |
| Who may call it | Roles and tenant rules that must pass |
| Approval | None, or human approval required, and who may approve |
| Timeout | Maximum run time in seconds |
| Idempotent | Yes or no, and what makes a retry safe or unsafe |
| Side effects | What changes if the tool runs, or none |
| Owner | Who is responsible for the tool and its tests |

## Input validation

Validation happens before authorisation and before execution, and it is strict.

- The tool name must match a registered entry exactly.
- The arguments must match the input schema exactly. Unknown fields are rejected, not ignored.
- Types are checked. A string where a number is required is rejected.
- Value limits are checked. A page size above the limit, a date outside the allowed range, or an identifier in the wrong format is rejected.
- The tenant in the arguments, where one applies, must match the tenant of the authenticated user. A mismatch is rejected.

A validation failure returns a clear error to the agent. The agent may propose a corrected call. It may not bypass validation by rephrasing the request.

### Example schema, read only knowledge lookup

```json
{
  "name": "lookup_knowledge",
  "tier": "read_only",
  "input": {
    "type": "object",
    "required": ["tenant_id", "query"],
    "properties": {
      "tenant_id": {"type": "string", "format": "uuid"},
      "query": {"type": "string", "minLength": 1, "maxLength": 500},
      "top_k": {"type": "integer", "minimum": 1, "maximum": 10, "default": 5}
    },
    "additionalProperties": false
  }
}
```

### Example schema, draft report

```json
{
  "name": "draft_report",
  "tier": "write_low_risk",
  "input": {
    "type": "object",
    "required": ["tenant_id", "title", "source_ids"],
    "properties": {
      "tenant_id": {"type": "string", "format": "uuid"},
      "title": {"type": "string", "minLength": 1, "maxLength": 200},
      "source_ids": {"type": "array", "items": {"type": "string"}, "maxItems": 20}
    },
    "additionalProperties": false
  }
}
```

No schema in this starter accepts raw SQL, a shell command, a file path outside an allowed directory, or a free form instruction to the system. Those are not valid tool arguments.

## Authorisation check

After validation, and before execution, the system checks authorisation on every call.

- The user is authenticated through Entra ID.
- The user's roles are checked against the roles listed on the tool entry.
- The user's tenant is checked against the tenant in the arguments and against the data the tool would touch.
- A tool that reads or writes data for another tenant is rejected, even if the model claims the user asked for it.

Authorisation is checked per call, not once per session. A role change during a session applies to the next call.

## Human approval matrix

| Tier | Examples | Approval | Who may approve |
| Read only | Knowledge lookup, data lookup with tenant filter | None, after validation and authorisation | Not applicable |
| Write, low risk | Draft a report, prepare a summary | None to run, but the output is a draft only | The user reviews the draft before any use |
| Sensitive | Send an email, update a record, delete a record, call an external system, touch money or customer data | Human approval required, every time | A user with the approver role for that tenant, not the agent |

Rules for the approval step:

- The approval request shows the tool name, the validated arguments, the tenant, and what will change if it runs. A vague approval request is not approvable.
- Approval is for one specific call, with those specific arguments. It does not approve the same tool for a different call.
- Approval expires. An approved call that is not run within the expiry window needs a fresh approval.
- Rejection is recorded with who rejected it and why, where a reason is given.
- The agent cannot approve its own call. Approval must come from a human with the approver role.

## Audit log fields

Every proposal, approval, rejection, execution, failure, and timeout is logged with these fields.

| Field | Example |
| Request id | A correlation id for the whole user request |
| Tool call id | A unique id for this call |
| Timestamp | When each step happened, in UTC |
| User id | Who asked |
| Tenant id | Which tenant |
| Tool name | Which registered tool |
| Tier | Read only, write low risk, or sensitive |
| Validated arguments | The arguments as validated, with secrets redacted |
| Validation result | Pass or fail, and why |
| Authorisation result | Pass or fail, and why |
| Approval decision | Not required, approved, rejected, or expired, plus approver id |
| Execution result | Success, failure, or timeout |
| Duration | Run time in milliseconds |
| Token use | Tokens used for the proposal, where measured |
| Error | Error type and message, without secrets |

Audit logs are for review after a failure. They are not a place to store secrets, full document text, or customer data beyond what is needed to investigate the call.

## Error handling

- Validation failure: stop, log, return a clear error. The agent may propose a corrected call.
- Authorisation failure: stop, log, return a generic error to the agent. Do not reveal which part of the check failed in a way that helps an attacker probe roles.
- Approval rejection: stop, log, return the rejection to the agent. The agent may propose a different action. It may not retry the same sensitive call in the hope of a different approver.
- Tool execution failure: stop, log, return the failure. A retry is allowed only if the tool is marked idempotent and the retry uses the same tool call id.
- Timeout: stop, log as a timeout, and do not assume the tool did or did not run. The tool owner must define how a timeout is resolved for that tool before it is registered as idempotent.
- Unknown tool: stop, log, return an error. An unregistered tool name is never executed, even if the model insists it exists.

## Timeouts

Each tool entry states its timeout in seconds. The default for a read only tool is short, for example 10 seconds. A tool that calls an external system may need longer, and that longer value must be stated in its entry and justified.

A timeout is not a success and not a failure. It is a timeout, and it is logged as one. The system does not retry a timed out sensitive tool automatically.

## Idempotency

A tool is idempotent if running it twice with the same tool call id has the same effect as running it once. Read only tools are idempotent by nature. Draft tools should be idempotent where the draft is keyed by the tool call id.

Sensitive tools must state whether they are idempotent and how. A sensitive tool that is not idempotent must never be retried automatically. A retry of such a tool needs a fresh human approval, because the first attempt may have already run.

## Tools that must never be registered

- Unrestricted database access, including a tool that accepts raw SQL.
- Unrestricted shell access, including a general purpose run command.
- Unrestricted file access, including a tool that reads or writes any path.
- A tool that sends, publishes, or deletes without an approval step.
- A tool that returns secrets, connection strings, or API keys to the model.
- A tool whose arguments are a free form instruction to the system.

If a use case seems to need one of these, the use case needs a redesign, not a registry exception.

## Registering a new tool

1. Write the entry with all fields in the table above.
2. Write the input schema and the tests for validation, including a test for an unknown field and a test for a wrong tenant.
3. Write the authorisation test, including a test for a user from another tenant.
4. If the tool is sensitive, write the approval flow test, including a rejection and an expiry.
5. Get the entry reviewed by the tool owner and by a second reviewer before it is added to the registry.

A tool that is added without tests is not registered. It is a draft entry, and the registry must not load it.

## Initial tools, examples only

These are example entries for the first version. They are not running tools yet.

- `lookup_knowledge`, read only. Look up grounded passages for a tenant, with citations.
- `lookup_data`, read only. Look up application data for a tenant, with a tenant filter.
- `draft_report`, write low risk. Draft a report from listed source ids. Draft only, never send.
- `send_email`, sensitive. Requires human approval every time. Not in the first version until the approval flow works.
