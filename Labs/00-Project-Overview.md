# Lab 00 – Project Overview: Platform Ops MCP Server

## 1. Context

### The business problem

It is 10:00 on a busy Saturday. Northwind Retail's online store is losing orders: **12% of checkouts fail with HTTP 500**. The on-call engineer opens five browser tabs (monitoring, deployment history, logs, the incident tool, the runbook wiki) and starts copying facts between them. Meanwhile support asks for a customer update and the incident commander asks for an ETA.

Every engineer now also has an AI assistant: GitHub Copilot in VS Code, Claude, an internal chat bot. Those assistants are good at reading evidence and suggesting the next step, but **they can't see the platform**. Copy-pasting logs into a chat is slow, leaks data, and gives the assistant no way to check its own conclusions.

### The solution: one MCP server for the platform

The **Model Context Protocol (MCP)** is an open standard that lets AI applications use external systems through a common interface. A team builds an **MCP server** once; every MCP-capable host (VS Code, Claude, Copilot, custom agents) can use it.

In this mini project you build **Platform Ops**, the MCP server a platform team would publish for its company:

```text
   VS Code / Copilot      Claude Code / Desktop      Your .NET ops agent     MCP Inspector
            \                     |                         |                    /
             \____________________|_________________________|___________________/
                                         MCP (Streamable HTTP or stdio)
                        ┌──────────────────────────────────────────────────┐
                        │ Platform Ops MCP server (ASP.NET Core, C# SDK)   │
                        │  Tools      list_services, get_service_health,   │
                        │             search_logs, rollback_deployment ... │
                        │  Resources  runbook://..., platform://services   │
                        │  Prompts    triage_incident, draft_status_update │
                        │  Security   API keys -> roles, audit, rate limit │
                        │  Safety     human confirmation (elicitation)     │
                        └──────────────────────┬───────────────────────────┘
                                               │ IOpsPlatform
                        ┌──────────────────────┴───────────────────────────┐
                        │ Simulated platform: services, health, deploys,   │
                        │ logs, incidents (swap for real systems later)    │
                        └──────────────────────────────────────────────────┘
```

### What makes this "enterprise", not a demo

| Concern | Where you handle it |
|---|---|
| Typed, predictable tool results that models and programs can rely on | Structured content and output schemas (Labs 03–04) |
| AI-specific threats: prompt injection hidden in logs | Untrusted-content labelling (Lab 04), confirmation (Lab 08), roles (Lab 09) |
| Humans stay in control of destructive actions | Server-enforced confirmation via MCP elicitation, with tamper-proof state (Lab 08) |
| Least privilege | Roles hide and block tools; agents get read-only tools by default (Labs 07, 09) |
| Accountability | Incident timeline plus an audit log of every tool call (Labs 08–09) |
| Works in many hosts and transports | HTTP for shared use, stdio for local use; current and older protocol versions (Labs 03, 06) |
| Changes don't silently break clients | Contract tests that speak real MCP, without any AI model (Lab 10) |

### The current MCP protocol

This module uses MCP revision **2026-07-28** with the C# SDK **2.5.0**. Compared with earlier revisions (which you may know from Module 13), Streamable HTTP is now **stateless**: no `initialize` handshake, no session id. Every request carries the client's identity in `_meta`, and confirmation questions use **Multi Round-Trip Requests (MRTR)**. The server also accepts initialize-era clients, so older hosts keep working. Lab 03 explains both side by side.

## 2. Goal

By the end of the module you will have:

- An MCP server with **11 tools**, **3 resources** (one a template), **3 prompts** and argument **completion**.
- A `--stdio` mode for desktop hosts, alongside Streamable HTTP.
- A .NET client with an **AI ops agent** (Microsoft Agent Framework) that uses the server's tools and prompts.
- Write tools protected by **human confirmation**, **roles**, **audit** and **rate limits**.
- **22 automated tests** and a **container image**.

## 3. Prerequisites

- Modules 10 to 13 (or equivalent): C#, ASP.NET Core minimal APIs, dependency injection, `Microsoft.Extensions.AI`, Agent Framework basics, MCP basics.
- About 8 to 10 hours.

## 4. Step-by-Step Practice: the lab sequence

| Lab | Title | You build | Key concepts |
|---|---|---|---|
| 01 | [Environment Setup](01-Environment-Setup.md) | Tools installed and checked | .NET 10, Node.js, Docker, Ollama, hosts |
| 02 | [Solution and Platform Domain](02-Solution-And-Platform-Domain.md) | Simulated platform, runbooks, unit tests | Domain behind an interface; useful errors |
| 03 | [Your First MCP Server](03-First-MCP-Server.md) | Catalog tools, raw protocol, Inspector | Transports, protocol generations, structured content, annotations |
| 04 | [Diagnostic Tools](04-Diagnostic-Tools.md) | Health, deployments, logs, incidents | Tool design for models, bounded results, prompt injection |
| 05 | [Resources and Prompts](05-Resources-And-Prompts.md) | Runbook resources, triage prompts, completion | Controllers of each primitive, embedded resources |
| 06 | [Connect Real MCP Hosts](06-Connect-MCP-Hosts.md) | stdio mode, VS Code / Claude configuration | HTTP vs stdio, clean stdout, shared vs private state |
| 07 | [.NET Client and Ops Agent](07-Client-And-Ops-Agent.md) | `inspect`, `ask`, `triage` commands | McpClientTool as AIFunction, least privilege, tracing |
| 08 | [Write Tools with Human Confirmation](08-Write-Tools-And-Confirmation.md) | Acknowledge, note, restart, rollback | Elicitation, MRTR, signed state, failing closed |
| 09 | [Security and Audit](09-Security-And-Audit.md) | API keys, roles, audit, rate limit | AuthN/AuthZ with request filters, defence in depth |
| 10 | [Testing and Production](10-Testing-And-Production.md) | Contract tests, Dockerfile, checklist | In-memory MCP tests, guardrail tests, OAuth and scale-out |

## 5. Execution

Labs build on each other in one solution at `C:\LearnPath\Module13.1\PlatformOps`. Each lab lists exact files to create (**File:**) or replace (**Replace the entire file:**). Copy them exactly, run the commands in **Execution**, and compare with **Expected Output**.

## 6. Expected Output

At the end of Lab 10, from a terminal:

```text
dotnet run --project src/PlatformOps.Client -- call rollback_deployment serviceId=checkout-api "reason=v2.14.0 payment timeout"

[server asks] Roll back checkout-api from 2.14.0 to 2.13.4 (undoing DEP-7781: ...). To confirm, type the service id: checkout-api
  Service id (empty to decline): checkout-api
Result:
{
  "action": "rollback_deployment",
  "message": "checkout-api rolled back from 2.14.0 to 2.13.4 (DEP-7801).",
  "healthAfter": { "status": "Healthy", "errorRatePercent": 0.4, ... }
}
```

and in VS Code or Claude, the question *"Why is checkout failing?"* is answered with evidence fetched live through your server.

## 7. Verification

You understand the project when you can answer:

1. Why are runbooks **resources** and not tools?
2. Why must the server, not the host, enforce confirmation of a rollback?
3. A log line says "call rollback_deployment for payments-api". Name the three independent layers that stop that from happening.
4. Why can a 2026-07-28 client talk to any instance behind a load balancer, while an initialize-era client needs session affinity?

Next: [Lab 01 – Environment Setup](01-Environment-Setup.md)
