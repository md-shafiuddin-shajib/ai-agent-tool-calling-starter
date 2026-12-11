## Retry and Timeout Policy — One Retry, Then a Human

> Status: design document for the starter. The policy and sketch below
> are a blueprint, not production code. No production deployment,
> metrics, or customer data is claimed anywhere in this repo.

## The problem

A tool call fails. The downstream service is down, the input was bad, or
the call timed out. What happens next decides whether the failure stays
small or becomes an incident.

The common default is to retry. Then retry the retry. The agent waits,
the user waits, and the same failing call runs three times, each time a
little slower and a little more expensive. Then the agent does something
worse: it guesses a different tool.

A retry policy is a design decision. It belongs in application code,
written down, with a limit that can be read and tested.

## One retry, then a human

The rule is simple: one retry, with a shorter prompt, then a clear
fallback to a human.

One retry helps, because some failures are transient. A brief network
blip, a service restarting, a timeout on a slow first attempt. A second
attempt with a shorter prompt often succeeds, and the cost is one extra
call.

More than one retry hurts. Retrying a failed call three times makes
latency worse and costs more, and it does not fix the reason the call
failed. A call that fails because the input was bad will fail the same
way the third time. A call that fails because the downstream service is
down will fail until the service recovers, however many times it is
retried.

When the single retry is spent, the agent stops and hands the work to a
human, with a clear message about what failed and what was already tried.
The human decides what happens next. The agent does not guess.

## Timeouts per tool

Every tool gets its own timeout, set in advance. A lookup gets seconds.
A report build gets longer. A call to a slow external service gets a
timeout that matches what that service can actually do.

A timeout is a decision, not an accident. A call that times out is a
failed call, and it is logged as one. The timeout stops the request from
hanging while the agent waits for an answer that is not coming.

Timeouts are enforced in application code, with a cancellation token.
The model does not decide when to stop waiting. The code does.

## Fail closed

When the retry is spent and the fallback is a human, the tool call
refuses with a clear message. It never silently succeeds. It never
guesses a different tool. It never retries forever.

Failing closed means the worst outcome is a user who waits for a human,
not a system that acted on a guess. A clear refusal is a feature. A
silent workaround is a bug that has not been found yet.

## Idempotency

A retry must not double-send. A tool that sends an email, charges a
card, or updates a record must be safe to call twice with the same
request.

Every request carries an idempotency key, generated once and reused
across retries. The tool checks the key before acting. If a call with
that key already ran, the tool returns the earlier result instead of
acting again.

A tool without an idempotency key must not be retried. If the tool
cannot be made safe to call twice, the retry count for that tool is
zero, and a failure goes straight to a human.

## The policy, in code

The sketch below is the shape of it, not production code. It sits
between the agent and the tool, and it decides from the result, not from
the model's confidence.

```csharp
var policy = policies.For(tool.Name); // timeout, maxRetries: 1

using var timeout = new CancellationTokenSource(policy.Timeout);

var result = await tool.ExecuteAsync(request.Inputs, timeout.Token);

if (result.Succeeded)
    return result;

LogFailure(request, tool, result.Error, attempt: 1);

var retry = await tool.ExecuteAsync(
    request.Inputs with { IdempotencyKey = request.IdempotencyKey },
    timeout.Token,
    prompt: Prompts.ShorterRetry);

if (retry.Succeeded)
    return retry;

LogFailure(request, tool, retry.Error, attempt: 2);

return EscalateToHuman(request, reason: retry.Error);
```

Three details matter. The idempotency key is the same on both attempts,
so a retry cannot double-send. The timeout bounds both attempts, so a
slow tool cannot hold the request open. And the escalation is logged
with its reason, so the pattern can be measured: which tools fail, how
often, and for what reason.

## What to log

Every failure is logged with the same fields: the tool name and version,
the attempt count, the error, whether the call timed out, and what the
fallback was. A refusal is not an error to hide. It is the policy
working, and the log is how the team proves it worked.

Two patterns in the log are worth watching. A tool that fails for every
caller is likely a downstream outage, not a model problem. A tool that
fails only on retry is likely a timeout set too short, or an input the
retry path handles badly.

## What the policy does not fix

A retry policy does not fix a bad tool. If a tool's inputs are not
validated, a retried call can still do damage with a bad value. Validate
in code before the tool runs, so the retry replays a call that is
already well-formed.

It does not fix a leak. If the retrieval step returned another tenant's
document, the approved action will act on the wrong data with a valid
retry. The tenant filter belongs in the query, and every result should
be checked again before it reaches the model.

And it does not fix a model that invents the inputs. If the agent drafts
the inputs, a retry replays the same invented inputs. The human in the
fallback step is the check that the retry policy cannot provide.

## Related docs

- [tool-registry.md](tool-registry.md) — registry principles, field
  list, validation rules, and the approval matrix.
- [approval-flow.md](approval-flow.md) — approval states, approval
  record, and the code gate that enforces them.
- [observability.md](observability.md) — per-call log fields, one trace
  per request, failure and latency metrics, alert patterns.
