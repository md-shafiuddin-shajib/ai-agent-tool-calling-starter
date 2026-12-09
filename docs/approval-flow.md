# Human Approval Flow

Status: DRAFT design document, part of the blueprint. Not a production implementation.
Companion: `README.md`, `docs/tool-registry.md`.

## Purpose

An agent that can do anything will eventually do the wrong thing. The approval flow is the boundary between what an agent may do alone and what must wait for a human. The rule is simple: the agent proposes, the system checks, and a human decides the sensitive step. Silence is never approval.

## The boundary

Draw the line by impact, not by convenience.

- Low impact, runs alone: reading, drafting, summarising, searching. Logged.
- High impact, needs approval every time: sending a message, updating or deleting data, charging money, sharing data outside the system, touching another tenant. No exception for trusted users.

The boundary is written in the tool registry, not in the prompt. A prompt can be overridden. A registry check cannot be talked out of it.

## States

An approval request moves through five states. It never moves backwards, and it never sends without reaching `approved`.

```
pending → approved → executed
pending → rejected → closed
pending → expired → closed
```

- `pending`: the agent has proposed an action. The draft waits in a queue with its context. Nothing has been sent or changed.
- `approved`: a human with the right role approved this exact action, with the exact inputs shown. The approval is recorded with who approved and when.
- `rejected`: a human rejected it, optionally with a reason. The agent may propose a corrected version as a new request. It may not resubmit the same request.
- `expired`: no decision within the timeout. Expired requests are closed, not approved. A new request must be made.
- `executed`: the action ran after approval, and the result is logged with the approval record.

## The approval record

Every request carries the context the approver needs to decide, not just a yes or no button. What the agent wants to do, why, what data it used, and what will change.

```json
{
  "approvalId": "apr-0001",
  "tool": "send-customer-message",
  "requestedBy": "agent: support-draft",
  "tenant": "tenant-a",
  "user": "user-42",
  "inputs": {
    "to": "customer@example.com",
    "subject": "Your refund request",
    "body": "Draft text shown to the approver, with the source documents beside it."
  },
  "sources": ["billing-policy.pdf", "ticket-118"],
  "state": "pending",
  "requestedAt": "2026-12-09T10:00:00Z",
  "expiresAt": "2026-12-09T11:00:00Z",
  "decidedBy": null,
  "decidedAt": null,
  "decision": null
}
```

The `inputs` in the record are the exact inputs that will run. If anything changes after approval, the approval no longer applies and a new request is needed. An approval for one message is not an approval for a different message.

## The gate, in code

The sketch below is the shape of the gate, not production code. The check runs in application code, before the tool executes, and the model cannot skip it.

```csharp
public async Task<ToolResult> ExecuteAsync(ToolCall call, UserContext user)
{
    var tool = _registry.Get(call.ToolName);          // allow list only
    tool.ValidateInputs(call.Arguments);             // schema + tenant + role
    if (tool.Tier == ToolTier.Sensitive)
    {
        var approval = await _approvals.GetAsync(call.ApprovalId);
        if (approval is null || approval.State != ApprovalState.Approved)
            return ToolResult.Refused("Sensitive tool needs an approved request.");
        if (!approval.InputsMatch(call.Arguments))
            return ToolResult.Refused("Inputs changed after approval.");
    }
    var result = await tool.RunAsync(call.Arguments, user);
    await _audit.LogAsync(user, call, result);        // every call, approved or not
    return result;
}
```

## Who can approve

Approval is role-based, and the approver must not be the agent itself. A support lead approves customer messages. A finance role approves refunds. An admin approves data deletion. The approver sees the draft, the source documents, and what will change. Approval without context is just a delay, so the queue shows all three.

Timeouts are part of the design. A request that waits too long expires instead of hanging forever. The timeout is set per tool tier: minutes for a customer message, longer for a planned data change. An expired request tells the agent to tell the user it is waiting, not to try a different tool to get the same result.

## What this document does not claim

This is a blueprint. No code in this repository has been run in production. No approval latency or throughput numbers are claimed. The flow describes how a design would enforce human approval for sensitive agent actions; it is not a report of a system already built.
