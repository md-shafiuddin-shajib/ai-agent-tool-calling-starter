# Observability for Agent Tool Calls — See What the Agent Did, and Why

> Status: design document for the starter. The field lists and sketches
> below are a blueprint, not production code. No production deployment,
> metrics, or customer data is claimed anywhere in this repo.

## The problem

If you cannot trace a bad answer back to the documents, the prompt, and
the tool calls behind it, you are guessing. Log the retrieval, the model
version, and the latency. Then the fix is usually obvious.

An agent that calls tools without observability is a system you cannot
audit. When something goes wrong — a wrong email sent, a record updated
for the wrong tenant, a cost spike — the first question is always the
same: what did the agent do, who approved it, and what data did it touch.
If the answer requires reconstructing the run from memory, the system is
not ready for production use.

## What to log per tool call

Every tool call gets one log record with the same fields, whether it
succeeded or failed. The record is written by application code, not by
the model.

| Field | Why it exists |
| --- | --- |
| `callId` | Correlates the call with the request, the approval, and the audit log. |
| `timestampUtc` | Orders events; proves what happened before what. |
| `userId`, `tenantId` | Who asked, and whose data was in scope. |
| `toolName`, `toolVersion` | Which tool ran, and which version of it. |
| `inputs` (redacted) | What the agent asked for. Secrets and PII redacted before logging. |
| `validationResult` | Did the input pass the schema and policy checks, and why not. |
| `approvalId` / `approvedBy` | The approval record for sensitive calls; empty for read-only calls. See [approval-flow.md](approval-flow.md). |
| `result` / `error` | What came back, or what failed. |
| `latencyMs` | How long the call took, end to end. |
| `tokensIn`, `tokensOut`, `costUsd` | What the model call behind the tool cost, when a model was involved. |
| `retryCount` | How many times this call was retried, and why. |

No secrets in the log. No connection strings, no tokens, no raw customer
data. If a field would carry a secret, log its presence and its hash, not
its value.

## Tracing: one trace per request

A request that involves an agent usually involves several steps: a
retrieval, a model call, one or more tool calls, another model call, and a
response. Log each step under one trace id, in order, with the latency of
each step. The trace is how you answer "where did the time go" and "where
did the answer come from" without guessing.

The trace should show, at a glance:

1. Which documents were retrieved, and for which tenant.
2. Which model version answered, and what it was given.
3. Which tools were called, in what order, with which inputs.
4. Which calls needed approval, who approved, and what changed after
   approval (a change after approval needs a new approval — see
   [approval-flow.md](approval-flow.md)).
5. What the user finally received, and which sources it cites.

## What to measure

Four numbers, tracked per tool and per tenant, over time:

- **Failure rate.** What share of calls error, time out, or fail
  validation. A rising failure rate on one tool usually means the tool's
  inputs changed, or the downstream service did.
- **Latency.** Median and 95th percentile per tool. A retry policy that
  retries three times on every failure makes latency worse and costs
  more; a single retry with a shorter prompt, then a clear fallback to a
  human, is usually the better trade.
- **Cost.** Tokens and cost per request, by feature and by tenant. Set a
  cap per request and a cap per tenant, and decide in advance what
  happens when the cap is hit.
- **Approval rate.** What share of sensitive calls were approved, denied,
  or timed out waiting for a human. A human who never denies anything is
  not reviewing; a queue that always times out is not staffed.

## What to alert on

Alerts fire on patterns, not on single events. A single failed tool call
is a log entry. Five in a minute is an alert.

- A leak-check failure: a retrieval that returned another tenant's
  document. Page someone. This is a security failure, not a quality
  problem.
- A prompt-injection signal: a retrieved document containing an
  instruction that the model acted on. Page someone.
- An approval bypass attempt: a sensitive tool called without an approval
  record. Page someone.
- A cost spike: spend per tenant above its cap, or a sudden jump in
  tokens per request.
- A tool that starts failing for every caller: likely a downstream outage,
  not a model problem.

## What observability does not do

Logging does not prevent a bad action. It proves what happened, so the
prevention can be fixed in the right place. The approval gate, the input
validation, and the tenant filter are what stop the bad action; the log is
what shows you they worked, or that they did not.

A passing dashboard does not prove the system is safe. It proves the
failures you already know about are still visible. Keep the test set from
the RAG starter's [retrieval-test-set.md](https://github.com/md-shafiuddin-shajib/aspnetcore-rag-starter/blob/main/docs/retrieval-test-set.md)
running alongside these logs: the tests catch regressions, the logs
explain them.

## Related docs

- [approval-flow.md](approval-flow.md) — approval states, approval
  record, and the code gate that enforces them.
- [tool-registry.md](tool-registry.md) — registry principles, field list,
  validation rules, and the approval matrix.
