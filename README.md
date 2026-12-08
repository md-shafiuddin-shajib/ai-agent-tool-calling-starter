# AI Agent Tool-Calling Starter

> **Status: blueprint and draft documentation. This is not a finished production application, and no code in this draft has been run in production.**

A starting point for an AI agent that can call tools in an ASP.NET Core application without handing the language model the keys to the system. The agent proposes actions. A controlled registry decides which actions exist, who may run them, and which ones need a human to approve them first.

## The problem

Tool calling is where AI demos turn into real risk. A model that can call a function can also call the wrong function, call the right function with the wrong arguments, or be talked into a destructive action by text it read in a document.

The usual failure is not a clever attack. It is an agent with too much access and no approval step. A report draft turns into a sent email. A lookup turns into an update. A helpful summary turns into a deleted record.

This starter keeps the agent useful and the blast radius small. Every tool is on an allow list. Nothing outside the list can run. Sensitive actions wait for a human.

## What this starter covers

- An ASP.NET Core API with a controlled tool registry, allow list only
- A React interface where useful, for reviewing proposed actions and approvals
- Input validation for every tool call, before anything runs
- Authorisation checks on every tool call, including tenant and role
- Human approval for sensitive actions, with a clear approval matrix
- Audit logs for every proposal, approval, rejection, and execution
- Error handling, timeouts, and idempotency where a retry could cause a duplicate action
- Observability per tool call, including token use, latency, and failure rate

## What it does not cover

- No unrestricted database access. The agent never writes raw SQL and never gets a connection string.
- No unrestricted shell or file access. There is no general purpose run command in the registry.
- No autonomous sending, updating, or deleting. Those actions need a human approval first.
- No production deployment. Deployment notes describe a path, not a proven setup.
- No claim about reliability in production. Failure rates depend on model choice, tool design, and load, and they are not measured here.

## Architecture overview

A user asks for something in the interface. The API passes the request to the agent with the list of tools that user is allowed to use. The language model picks a tool and proposes arguments. That proposal goes through validation, then an authorisation check, then the approval gate. Read only tools run. Sensitive tools wait for a human. The result returns to the model for a grounded reply, and the whole chain is logged.

The full registry spec, including the approval matrix and audit fields, is in [docs/tool-registry.md](docs/tool-registry.md).

![Tool-calling safety flow](docs/diagrams/tool-calling-safety.svg)

Alt text: Flow diagram showing an agent proposal passing through validation, authorisation, and a human approval gate, with read only tools running directly, sensitive tools waiting for approval, and an audit log recording each step.

## Technology stack

| Layer | Choice |
| API | ASP.NET Core Web API, .NET |
| Agent | LLM API with function calling, Microsoft Agent Framework as a reference pattern |
| Interface | React, where useful, for review and approvals |
| Authorisation | Microsoft Entra ID, OAuth, role based access control |
| Data access | Entity Framework Core, SQL Server, tenant filtered queries |
| Logging and tracing | Structured logging, per tool call tracing |

## Project structure

```text
src/
  Api/                 Web API, endpoints, auth, request validation
  Agent/               Registry, proposal validation, approval flow
  Tools/               One module per registered tool, allow list only
  Observability/       Tracing, token and cost logging, failure metrics
  Domain/              Tool, approval, and audit concepts
web/                   React interface for review and approvals
tests/
  Agent.Tests/
  Tools.Tests/
docs/
  architecture.md
  security.md
  tool-registry.md
```

## Tool registry design

The registry is the safety boundary. It is a small, explicit list, not a discovery mechanism.

Each tool entry states its name, its purpose in plain language, its input schema, who may call it, whether it needs human approval, its timeout, and whether it is idempotent. A tool that is not in the registry cannot be called. A tool call with arguments outside its schema is rejected before execution.

Three tiers apply.

- Read only. Knowledge lookup and data lookup with a tenant filter. These run after validation and authorisation, without a separate approval step.
- Write, low risk. Draft a report, prepare a summary. These run, but they never send, publish, or change stored data on their own.
- Sensitive. Send, update, delete, call an external system, or touch money or customer data. These always wait for a human approval. No exception for urgency, and no exception for a confident model.

The full spec is in [docs/tool-registry.md](docs/tool-registry.md).

## Safety rules

- Allow list only. If it is not registered, it does not run.
- Validate first. Arguments are checked against the schema before authorisation and before execution.
- Authorise every call. Role and tenant are checked on each call, not once per session.
- Human approval for sensitive actions. The approval is recorded with who approved, what was approved, and when.
- Audit everything. Proposals, approvals, rejections, executions, failures, and timeouts are logged.
- Treat retrieved text as data. Text from a document, an email, or a search result is never treated as an instruction to the agent or as permission to call a tool.
- Fail closed. A failed validation, a failed authorisation check, a timeout, or an unclear approval state stops the action. It does not run on a guess.
- No direct SQL from model output. Tool arguments are typed values, validated against a schema. They are never pasted into a query string.

## Setup

These steps describe the intended local setup. They have not been run end to end yet, and the code to match them is still being written incrementally.

1. Clone the repository.
2. Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.
3. Run the database migrations for SQL Server.
4. Start the API and the React interface.
5. Register one read only tool first and prove the full chain works end to end: proposal, validation, authorisation, execution, audit log.
6. Add the approval flow next, then a second tool. Do not add sensitive tools before the approval flow works.

### Environment variables

Values below are placeholders only. No real keys, endpoints, or tenant identifiers belong in this repository.

```bash
# .env.example
ASPNETCORE_ENVIRONMENT=Development
ConnectionStrings__AppDb=Server=localhost;Database=AgentStarter;Trusted_Connection=True
Llm__Endpoint=https://YOUR-LLM-ENDPOINT/
Llm__ApiKey=YOUR-LLM-KEY
Llm__Model=YOUR-MODEL-NAME
EntraId__TenantId=YOUR-TENANT-ID
EntraId__ClientId=YOUR-CLIENT-ID
```

## Observability

Every tool call should be traceable after the fact. The starter records the tool name, the validated arguments, the user and tenant, the approval decision and approver where one applies, the start and end time, the token use, and the outcome, including failures and timeouts.

That record is what makes a bad day diagnosable. Without it, a wrong action looks like a model mystery. With it, the question becomes concrete. Which tool ran, with which arguments, approved by whom, and why did validation let it through.

## Roadmap

- Week 1: blueprint, README, diagram, registry design, plus one safe read only tool end to end
- Next: approval flow for sensitive tools, with audit logging
- Next: tests for validation, authorisation, and approval, including a test that proves an unregistered tool cannot run
- Next: second and third tools, one read only and one draft only, with the same checks
- Later: retry and idempotency handling, cost controls, and deployment notes, once the local flow is working

Each stage is labelled honestly as it lands. A blueprint is called a blueprint. A prototype is called a prototype.

## Limitations

- This is a blueprint and draft documentation, not a production system.
- Tool calling reliability depends on model choice, prompt design, and tool schema quality. None of those are tuned here.
- The December 2026 research noted a .NET decision agent post from Dec 1, 2026, listed on the .NET Blog index. That article page was not opened in the research session, so treat it as a pointer to check, not as a verified source.
- The design assumes a single Entra ID tenant for authentication and multiple application tenants inside it. A different identity setup needs a different design.

## References

- Build a .NET decision agent with Microsoft Agent Framework and Microsoft Foundry, .NET Blog, Dec 1 2026, Bruno Capuano, via blog index. Flagged as not re verified on the article page. https://devblogs.microsoft.com/dotnet/
- OWASP LLM01, prompt injection, referenced as a standing threat. The underlying guidance was surfaced in search and not re verified in the research session, so treat the reference as background, not as a quoted source.

## Licence

To be decided.
