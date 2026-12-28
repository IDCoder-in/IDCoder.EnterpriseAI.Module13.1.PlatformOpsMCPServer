# Module 13.1 – Platform Ops MCP Server (Mini Project)

## Platform Ops – An Enterprise MCP Server for Incident Response

In this mini project you build **one production-shaped MCP server** across 11 labs. **Platform Ops** gives AI assistants (GitHub Copilot in VS Code, Claude Code, Claude Desktop and your own .NET agents) safe, structured access to an online store's operations platform. Through it they can see service health, deployments, logs and incidents, read runbooks, and take actions such as restarts and rollbacks under human control.

The scenario is a live incident at **Northwind Retail**. A deployment of `checkout-api` v2.14.0 introduced a 200 ms payment timeout, and 12% of checkouts now fail. By the end, an AI assistant finds the cause from live evidence, and a human with the right role confirms the rollback that fixes it. Every step is audited.

## What you will build

```text
   VS Code / Copilot      Claude Code / Desktop      .NET ops agent         MCP Inspector
            \                     |                         |                    /
             \____________________|_________________________|___________________/
                          MCP 2026-07-28 (Streamable HTTP, stateless) or stdio
 ┌───────────────────────────────────────────────────────────────────────────────┐
 │ PlatformOps.Server  (ASP.NET Core + ModelContextProtocol.AspNetCore 2.5.0)    │
 │  Tools      list_services · get_service · get_service_health ·                │
 │             get_recent_deployments · search_logs · list_incidents ·           │
 │             get_incident · acknowledge_incident · add_incident_note ·         │
 │             restart_service* · rollback_deployment*     (* human-confirmed)   │
 │  Resources  runbook://index · runbook://{serviceId}/{slug} · platform://services │
 │  Prompts    triage_incident · draft_status_update · write_postmortem          │
 │  Security   API keys → roles (viewer/responder/admin) · filtered tools/list · │
 │             audit log · per-user rate limit · signed MRTR confirmation state  │
 ├───────────────────────────────────────────────────────────────────────────────┤
 │ PlatformOps.Core   IOpsPlatform · simulated platform · embedded runbooks      │
 └───────────────────────────────────────────────────────────────────────────────┘
```

## Learning objectives

By the end of this module you will be able to:

- Explain MCP's three server primitives (tools, resources, prompts) and who controls each one.
- Build an MCP server in C# with typed, structured tool results, output schemas and tool annotations.
- Explain the current stateless protocol (2026-07-28), and serve current and initialize-era clients from one endpoint.
- Design tools for models: bounded results, enum parameters, actionable errors, and data labelled as untrusted.
- Expose runbooks as resources and resource templates; write prompts that embed resources; implement argument completion.
- Run one server over Streamable HTTP and stdio, and connect VS Code, Claude Code, Claude Desktop and the MCP Inspector.
- Use MCP tools as `AIFunction`s in a Microsoft Agent Framework agent, applying least privilege.
- Protect destructive tools with server-enforced human confirmation (elicitation with Multi Round-Trip Requests), using signed, bound, expiring, single-use state.
- Secure an MCP server with authentication, role-based tool filtering, auditing and rate limiting.
- Test the MCP contract in-process without an AI model, and package the server as a non-root container.

## Prerequisites

- Modules 10–13 of the LearnPath, or equivalent experience with C#, ASP.NET Core, `Microsoft.Extensions.AI`, Agent Framework and MCP basics.
- Comfort with PowerShell and the command line.

## Required software and technology

| Software | Version | Used in |
|---|---|---|
| .NET SDK | 10.0 | All labs |
| ModelContextProtocol / ModelContextProtocol.AspNetCore | 2.5.0 | Labs 03–10 |
| Microsoft.Agents.AI, Microsoft.Agents.AI.OpenAI | 1.29.0 | Labs 07–08 |
| Microsoft.Extensions.AI.OpenAI | 11.1.0 | Labs 07–08 |
| Node.js (`npx`) | 20+ | MCP Inspector, Labs 03–06 |
| An MCP host | VS Code + GitHub Copilot, Claude Code or Claude Desktop | Lab 06 onward |
| A chat model | Groq (recommended), OpenAI, or Ollama `qwen2.5:3b` | Labs 07–08 |
| Docker Desktop | Current | Lab 10 (and Ollama, if used) |

No database is required: the platform is simulated in memory behind an interface you can later implement for real systems.

## Labs

| Lab | Title | Outcome |
|---|---|---|
| 00 | [Project Overview](Labs/00-Project-Overview.md) | The problem, the architecture, the lab map |
| 01 | [Environment Setup](Labs/01-Environment-Setup.md) | Tools installed, chat provider ready |
| 02 | [Solution and Platform Domain](Labs/02-Solution-And-Platform-Domain.md) | Simulated Northwind platform with a live incident, embedded runbooks, unit tests |
| 03 | [Your First MCP Server](Labs/03-First-MCP-Server.md) | Catalog tools; raw JSON-RPC in both protocol generations; MCP Inspector |
| 04 | [Diagnostic Tools](Labs/04-Diagnostic-Tools.md) | Health, deployments, logs, incidents; prompt-injection awareness |
| 05 | [Resources, Prompts and Completions](Labs/05-Resources-And-Prompts.md) | Runbook resources and templates, triage/status/postmortem prompts, completion |
| 06 | [Connect Real MCP Hosts](Labs/06-Connect-MCP-Hosts.md) | stdio mode; VS Code, Claude Code and Claude Desktop connected |
| 07 | [A .NET MCP Client and an AI Ops Agent](Labs/07-Client-And-Ops-Agent.md) | `inspect`, `ask` and `triage` with an Agent Framework agent |
| 08 | [Write Tools with Human Confirmation](Labs/08-Write-Tools-And-Confirmation.md) | Acknowledge, note, restart and rollback, with MRTR elicitation that cannot be forged |
| 09 | [Security: Authentication, Authorization, Audit and Rate Limits](Labs/09-Security-And-Audit.md) | Roles hide and block tools; audit trail; 401/403/429 |
| 10 | [Testing, Packaging and Production Readiness](Labs/10-Testing-And-Production.md) | 22 tests, a container image, production checklist and extensions |

Every lab has the same seven sections: **Context, Goal, Prerequisites, Step-by-Step Practice, Execution, Expected Output, Verification**.

## How to use these labs

1. Work through the labs in order. They all build one solution at `C:\LearnPath\Module13.1\PlatformOps`.
2. **File:** means create the file with exactly that content; **Replace the entire file:** means overwrite it.
3. Run the **Execution** commands and compare with **Expected Output**. Times, ids and dates differ; structure and numbers from the simulation do not.
4. Do the **Verification** steps: they contain most of the "why".
5. There is no solution folder. Building it is the exercise.

## Recommended learning sequence and time

| Block | Labs | Time |
|---|---|---|
| Foundations | 00–02 | 1.5 h |
| MCP server primitives | 03–05 | 2.5 h |
| Hosts and clients | 06–07 | 2 h (plus model time) |
| Safety and security | 08–09 | 2.5 h |
| Testing and production | 10 | 1.5 h |

## Related modules

- **Module 13 – MCP**: the protocol basics this project builds on.
- **Module 14.1 – Incident Response Multi-Agent System**: multi-agent workflows that connect to this server in their final lab.
- [LearnPath](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.LearnPath): the full curriculum.
