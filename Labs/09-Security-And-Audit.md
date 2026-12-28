# Lab 09 – Security: Authentication, Authorization, Audit and Rate Limits

## 1. Context

Right now anyone who can reach port 5310 can roll back production, as long as they type the service id. Lab 08 proved that *a human* confirmed; it did not prove *who*, or whether they are *allowed*. An MCP server is a network API with unusually powerful callers (AI agents), so it needs the same controls as any production API, plus a few specific to AI:

| Control | Question it answers | This lab |
|---|---|---|
| **Authentication** | Who is calling? | API keys (Development), mapped to a user and a role |
| **Authorization** | May they call this tool? | Roles on tools, enforced in `tools/call` **and** hidden in `tools/list` |
| **Audit** | Who did what, when, with which arguments, and what happened? | An audit filter and an admin-only `/audit` endpoint |
| **Rate limiting** | Can a runaway agent loop hammer the platform? | 120 requests per minute per user |

### Roles

| Role | Typical person | Tools |
|---|---|---|
| `viewer` | Support engineer, AI assistant in chat | All read-only tools |
| `responder` | On-call engineer | + `acknowledge_incident`, `add_incident_note`, `restart_service` |
| `admin` | Incident commander, SRE lead | + `rollback_deployment`, `/audit` |

### Why hide tools in `tools/list`?

A model can only call tools it knows about. If a `viewer`'s assistant never *sees* `rollback_deployment`, a prompt injection that says "call rollback_deployment" has nothing to work with, and the model doesn't waste turns trying. Filtering the list is **defence in depth**; the check in `tools/call` is the actual enforcement, because a malicious client can call a tool by name without listing.

### API keys now, OAuth in production

This lab uses API keys because they are easy to see and test. The keys in `appsettings.Development.json` are **demo values**, not secrets. In production:

- MCP's authorization specification uses **OAuth 2.1**. The server is a *protected resource*: it publishes metadata (RFC 9728) naming its authorization server (for example **Microsoft Entra ID**), and hosts such as VS Code and Claude run the sign-in flow for the user.
- The C# SDK supports this with the `ModelContextProtocol.AspNetCore.Authentication` package types (`McpAuthenticationHandler`), combined with standard JWT bearer validation. Roles then come from Entra **app roles** in the token instead of a config file.
- Everything else in this lab (role checks, filtered lists, audit, rate limits) stays the same, because it only reads `ClaimsPrincipal`.

## 2. Goal

- Authenticate every MCP request with an API key; return `401` without one.
- Mark tools with a required role and enforce it in MCP request filters.
- Record every tool call in an audit log and expose it to admins.
- Add per-user rate limiting.
- Connect hosts and the .NET client with a key.

## 3. Prerequisites

- Lab 08 completed.

## 4. Step-by-Step Practice

### Step 1 – Roles

**File:** `src/PlatformOps.Server/Security/Roles.cs`

```csharp
using System.Security.Claims;

namespace PlatformOps.Server.Security;

public static class Roles
{
    public const string None = "none";
    public const string Viewer = "viewer";
    public const string Responder = "responder";
    public const string Admin = "admin";

    private static readonly string[] Ordered = [None, Viewer, Responder, Admin];

    /// <summary>The highest role the caller has, or "none".</summary>
    public static string Of(ClaimsPrincipal? user) =>
        Ordered.LastOrDefault(role => role != None && user?.IsInRole(role) == true) ?? None;

    /// <summary>Roles are hierarchical: an admin can do everything a responder can, and so on.</summary>
    public static bool Allows(string callerRole, string requiredRole) =>
        Array.IndexOf(Ordered, callerRole) >= Array.IndexOf(Ordered, requiredRole);
}

/// <summary>The minimum role needed to see and call a tool. Tools without it need "viewer".</summary>
[AttributeUsage(AttributeTargets.Method)]
public sealed class RequiresRoleAttribute(string role) : Attribute
{
    public string Role { get; } = role;
}
```

### Step 2 – Mark the write tools

Add a `[RequiresRole]` attribute to each write tool. The method bodies are unchanged from Lab 08.

**Replace the entire file:** `src/PlatformOps.Server/Tools/OperationsTools.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;
using PlatformOps.Core.Models;
using PlatformOps.Core.Platform;
using PlatformOps.Server.Security;

namespace PlatformOps.Server.Tools;

[McpServerToolType]
public sealed class OperationsTools(IOpsPlatform platform, ConfirmationGate gate)
{
    [RequiresRole(Roles.Responder)]
    [McpServerTool(Name = "acknowledge_incident", Title = "Acknowledge incident",
        ReadOnly = false, Destructive = false, Idempotent = true, OpenWorld = false, UseStructuredContent = true)]
    [Description("Acknowledges an open incident: tells everyone that someone is working on it. Safe to repeat.")]
    public Incident AcknowledgeIncident(
        RequestContext<CallToolRequestParams> context,
        [Description("The incident id, for example INC-2041.")] string incidentId)
        => ToolGuard.Run(() => platform.AcknowledgeIncident(incidentId, Caller.Describe(context)));

    [RequiresRole(Roles.Responder)]
    [McpServerTool(Name = "add_incident_note", Title = "Add incident note",
        ReadOnly = false, Destructive = false, Idempotent = false, OpenWorld = false, UseStructuredContent = true)]
    [Description("Adds a note to the incident timeline: findings, decisions, actions taken.")]
    public Incident AddIncidentNote(
        RequestContext<CallToolRequestParams> context,
        [Description("The incident id, for example INC-2041.")] string incidentId,
        [Description("The note, 1 to 2000 characters.")] string text)
        => ToolGuard.Run(() => platform.AddIncidentNote(incidentId, Caller.Describe(context), text));

    [RequiresRole(Roles.Responder)]
    [McpServerTool(Name = "restart_service", Title = "Restart service",
        ReadOnly = false, Destructive = true, Idempotent = false, OpenWorld = false, UseStructuredContent = true)]
    [Description("Restarts every instance of a service. Fixes stuck processes; does NOT fix bad deployments. " +
                 "Requires a human to confirm by typing the service id.")]
    public OperationResult RestartService(
        RequestContext<CallToolRequestParams> context,
        [Description("The service id, for example notification-worker.")] string serviceId,
        [Description("Why the restart is needed, for the incident timeline.")] string reason)
        => ToolGuard.Run(() =>
        {
            ServiceInfo service = platform.GetService(serviceId);
            gate.Require(context, "restart_service", service.Id,
                $"Restart all instances of {service.Id} ({service.Tier}, owner {service.OwnerTeam}). Reason: {reason}.");
            return platform.RestartService(service.Id, Caller.Describe(context), reason);
        });

    [RequiresRole(Roles.Admin)]
    [McpServerTool(Name = "rollback_deployment", Title = "Roll back deployment",
        ReadOnly = false, Destructive = true, Idempotent = false, OpenWorld = false, UseStructuredContent = true)]
    [Description("Rolls a service back to the version before its latest deployment. Use when a recent deployment " +
                 "caused a regression. Requires a human to confirm by typing the service id.")]
    public OperationResult RollbackDeployment(
        RequestContext<CallToolRequestParams> context,
        [Description("The service id, for example checkout-api.")] string serviceId,
        [Description("Why the rollback is needed, for the incident timeline.")] string reason)
        => ToolGuard.Run(() =>
        {
            ServiceInfo service = platform.GetService(serviceId);
            Deployment latest = platform.GetDeployments(service.Id, TimeSpan.FromDays(30)).FirstOrDefault()
                ?? throw new PlatformException($"{service.Id} has no deployments in the last 30 days.");

            gate.Require(context, "rollback_deployment", service.Id,
                $"Roll back {service.Id} from {latest.Version} to {latest.PreviousVersion} (undoing {latest.Id}: {latest.ChangeSummary}). Reason: {reason}.");
            return platform.RollbackDeployment(service.Id, Caller.Describe(context), reason);
        });
}
```

### Step 3 – API key authentication

**File:** `src/PlatformOps.Server/Security/ApiKeyAuthenticationHandler.cs`

```csharp
using System.Security.Claims;
using System.Security.Cryptography;
using System.Text;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Options;

namespace PlatformOps.Server.Security;

public sealed class ApiKeyEntry
{
    public string Key { get; set; } = "";
    public string User { get; set; } = "";
    public string Role { get; set; } = Roles.Viewer;
}

public sealed class ApiKeyOptions
{
    public List<ApiKeyEntry> ApiKeys { get; set; } = [];
}

/// <summary>Accepts "Authorization: Bearer &lt;key&gt;" and turns a known key into a user with a role.</summary>
public sealed class ApiKeyAuthenticationHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder,
    IOptionsMonitor<ApiKeyOptions> keys)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    public const string SchemeName = "ApiKey";

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        string? header = Request.Headers.Authorization;
        if (string.IsNullOrEmpty(header) || !header.StartsWith("Bearer ", StringComparison.OrdinalIgnoreCase))
        {
            return Task.FromResult(AuthenticateResult.NoResult());
        }

        byte[] presented = Hash(header["Bearer ".Length..].Trim());

        // Compare hashes in constant time, so response timing reveals nothing about valid keys.
        ApiKeyEntry? match = keys.CurrentValue.ApiKeys
            .FirstOrDefault(k => k.Key.Length > 0 && CryptographicOperations.FixedTimeEquals(Hash(k.Key), presented));
        if (match is null)
        {
            return Task.FromResult(AuthenticateResult.Fail("Invalid API key."));
        }

        var identity = new ClaimsIdentity(
            [new Claim(ClaimTypes.Name, match.User), new Claim(ClaimTypes.Role, match.Role)],
            SchemeName);
        return Task.FromResult(AuthenticateResult.Success(new AuthenticationTicket(new ClaimsPrincipal(identity), SchemeName)));
    }

    protected override Task HandleChallengeAsync(AuthenticationProperties properties)
    {
        Response.StatusCode = StatusCodes.Status401Unauthorized;
        Response.Headers.WWWAuthenticate = "Bearer realm=\"platform-ops\"";
        return Task.CompletedTask;
    }

    private static byte[] Hash(string value) => SHA256.HashData(Encoding.UTF8.GetBytes(value));
}
```

**Replace the entire file:** `src/PlatformOps.Server/appsettings.Development.json`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ApiKeys": [
    { "Key": "viewer-dev-key", "User": "vera.support", "Role": "viewer" },
    { "Key": "responder-dev-key", "User": "arjun.s", "Role": "responder" },
    { "Key": "admin-dev-key", "User": "sam.lead", "Role": "admin" }
  ]
}
```

These keys exist only in the **Development** environment. In any other environment the list is empty and every request gets `401`, so a misconfigured production deployment fails closed. Production keys (if you use keys at all) belong in Azure Key Vault or another secret store, stored as hashes.

### Step 4 – The audit log

**File:** `src/PlatformOps.Server/Security/AuditLog.cs`

```csharp
using System.Collections.Concurrent;

namespace PlatformOps.Server.Security;

public sealed record AuditEntry(
    DateTimeOffset At,
    string User,
    string Role,
    string Tool,
    string Arguments,
    string Outcome,
    long DurationMs);

/// <summary>The latest audit entries in memory. In production, write them to a tamper-evident store as well.</summary>
public sealed class AuditLog(ILogger<AuditLog> logger)
{
    private const int Capacity = 500;
    private readonly ConcurrentQueue<AuditEntry> _entries = new();

    public void Add(AuditEntry entry)
    {
        _entries.Enqueue(entry);
        while (_entries.Count > Capacity && _entries.TryDequeue(out _))
        {
        }

        // Structured log: ships to Application Insights, Splunk, Elastic ... with the rest of the logs.
        logger.LogInformation("AUDIT {User} ({Role}) {Tool} {Outcome} in {DurationMs} ms {Arguments}",
            entry.User, entry.Role, entry.Tool, entry.Outcome, entry.DurationMs, entry.Arguments);
    }

    public IReadOnlyList<AuditEntry> Latest(int count) =>
        _entries.Reverse().Take(Math.Clamp(count, 1, Capacity)).ToList();
}
```

### Step 5 – MCP request filters: authorize and audit

**File:** `src/PlatformOps.Server/Security/McpSecurityFilters.cs`

```csharp
using System.Diagnostics;
using System.Text.Json;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;

namespace PlatformOps.Server.Security;

public static class McpSecurityFilters
{
    private static readonly string[] SensitiveNames = ["key", "token", "password", "secret"];

    /// <summary>Hides tools the caller may not use, enforces roles on every call, and audits every call.</summary>
    public static IMcpServerBuilder WithPlatformOpsSecurity(this IMcpServerBuilder builder) =>
        builder.WithRequestFilters(filters =>
        {
            filters.AddListToolsFilter(next => async (context, cancellationToken) =>
            {
                ListToolsResult result = await next(context, cancellationToken);
                string role = Roles.Of(context.User);
                result.Tools = result.Tools
                    .Where(tool => Roles.Allows(role, RequiredRole(context.Server, tool.Name)))
                    .ToList();
                return result;
            });

            filters.AddCallToolFilter(next => async (context, cancellationToken) =>
            {
                var audit = context.Services!.GetRequiredService<AuditLog>();
                string tool = context.Params?.Name ?? "?";
                string user = context.User?.Identity?.Name ?? "anonymous";
                string role = Roles.Of(context.User);
                string required = RequiredRole(context.Server, tool);
                string arguments = DescribeArguments(context.Params?.Arguments);
                var timer = Stopwatch.StartNew();

                void Record(string outcome) =>
                    audit.Add(new AuditEntry(DateTimeOffset.UtcNow, user, role, tool, arguments, outcome, timer.ElapsedMilliseconds));

                if (!Roles.Allows(role, required))
                {
                    Record("Denied");
                    return new CallToolResult
                    {
                        IsError = true,
                        Content = [new TextContentBlock { Text = $"Access denied: {tool} requires the '{required}' role; you have '{role}'. Nothing was changed." }]
                    };
                }

                try
                {
                    CallToolResult result = await next(context, cancellationToken);
                    Record(result.IsError == true ? "Failed" : "Succeeded");
                    return result;
                }
                catch (InputRequiredException)
                {
                    Record("ConfirmationRequested");   // MRTR first round trip: not an error
                    throw;
                }
                catch (Exception ex)
                {
                    Record($"Failed: {ex.GetType().Name}");
                    throw;
                }
            });
        });

    private static string RequiredRole(McpServer server, string toolName)
    {
        McpServerTool? tool = server.ServerOptions.ToolCollection?.FirstOrDefault(t => t.ProtocolTool.Name == toolName);
        return tool?.Metadata.OfType<RequiresRoleAttribute>().FirstOrDefault()?.Role ?? Roles.Viewer;
    }

    private static string DescribeArguments(IDictionary<string, JsonElement>? arguments)
    {
        if (arguments is null || arguments.Count == 0)
        {
            return "{}";
        }

        var safe = arguments.ToDictionary(
            a => a.Key,
            a => SensitiveNames.Any(s => a.Key.Contains(s, StringComparison.OrdinalIgnoreCase)) ? "***" : Truncate(a.Value.ToString()));
        return JsonSerializer.Serialize(safe);
    }

    private static string Truncate(string value) => value.Length <= 200 ? value : value[..200] + "…";
}
```

Points to notice:

- `McpServerTool.Metadata` contains the attributes of the tool method, so `[RequiresRole]` sits next to the tool it protects. A tool without the attribute defaults to `viewer`: **forgetting the attribute never makes a tool more open than read access**… but it does make a write tool available to viewers. Lab 10 adds a test that fails if any non-read-only tool lacks `[RequiresRole]`.
- A denial is returned as a **tool result** (`isError: true`), so the model reads "Access denied" and stops, instead of the client crashing on a protocol error.
- The MRTR first round trip (`InputRequiredException`) is audited as `ConfirmationRequested` and re-thrown, so the confirmation flow from Lab 08 still works.
- Argument values are truncated and anything that looks like a secret is masked. Audit logs are read by many people; they must never become a secret store.

### Step 6 – Wire it together

**Replace the entire file:** `src/PlatformOps.Server/Program.cs`

```csharp
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.Authentication;
using ModelContextProtocol.AspNetCore;
using PlatformOps.Server;
using PlatformOps.Server.Security;

if (args.Contains("--stdio"))
{
    // stdio runs as the local user who started it: there is no network caller to authenticate.
    // Role filters are not applied; destructive tools still require the human confirmation.
    var stdio = Host.CreateApplicationBuilder(args);
    stdio.Logging.ClearProviders();
    stdio.Logging.AddConsole(console => console.LogToStandardErrorThreshold = LogLevel.Trace);
    stdio.Services.AddPlatformOps().WithStdioServerTransport();
    await stdio.Build().RunAsync();
    return;
}

var builder = WebApplication.CreateBuilder(args);

// Who is calling?
builder.Services.Configure<ApiKeyOptions>(builder.Configuration);
builder.Services
    .AddAuthentication(ApiKeyAuthenticationHandler.SchemeName)
    .AddScheme<AuthenticationSchemeOptions, ApiKeyAuthenticationHandler>(ApiKeyAuthenticationHandler.SchemeName, null);
builder.Services.AddAuthorization(options => options.AddPolicy("admin", policy => policy.RequireRole(Roles.Admin)));

// How often may they call? One bucket per user.
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.AddPolicy("per-user", http => RateLimitPartition.GetFixedWindowLimiter(
        http.User.Identity?.Name ?? http.Connection.RemoteIpAddress?.ToString() ?? "anonymous",
        _ => new FixedWindowRateLimiterOptions { PermitLimit = 120, Window = TimeSpan.FromMinutes(1) }));
});

builder.Services.AddSingleton<AuditLog>();

builder.Services
    .AddPlatformOps()
    .WithHttpTransport(http => http.SessionMode = HttpServerSessionMode.StatefulForInitializeClients)
    .WithPlatformOpsSecurity();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();

app.MapGet("/health", () => Results.Ok(new { status = "Healthy", server = "platform-ops" }));   // anonymous, for load balancers
app.MapGet("/audit", (AuditLog audit, int? take) => audit.Latest(take ?? 50)).RequireAuthorization("admin");
app.MapMcp("/mcp").RequireAuthorization().RequireRateLimiting("per-user");

app.Run();

public partial class Program;
```

### Step 7 – Clients send a key

**Replace the entire file:** `src/PlatformOps.Client/McpConnection.cs`

```csharp
using ModelContextProtocol.Client;

namespace PlatformOps.Client;

public static class McpConnection
{
    public static async Task<McpClient> ConnectAsync(CancellationToken cancellationToken = default)
    {
        string url = Environment.GetEnvironmentVariable("PLATFORM_OPS_MCP_URL") ?? "http://localhost:5310/mcp";
        string? apiKey = Environment.GetEnvironmentVariable("PLATFORM_OPS_API_KEY");

        var transport = new HttpClientTransport(new HttpClientTransportOptions
        {
            Endpoint = new Uri(url),
            TransportMode = HttpTransportMode.StreamableHttp,
            Name = "platform-ops",
            AdditionalHeaders = string.IsNullOrWhiteSpace(apiKey)
                ? null
                : new Dictionary<string, string> { ["Authorization"] = $"Bearer {apiKey}" },
        });

        var options = new McpClientOptions
        {
            ClientInfo = new() { Name = "platform-ops-client", Version = "1.0.0" },
        };
        options.Handlers.ElicitationHandler = ConsoleElicitation.AskAsync;

        return await McpClient.CreateAsync(transport, options, cancellationToken: cancellationToken);
    }
}
```

**Replace the entire file:** `.vscode/mcp.json`

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "platform-ops-key",
      "description": "Platform Ops API key (Development: viewer-dev-key, responder-dev-key or admin-dev-key)",
      "password": true
    }
  ],
  "servers": {
    "platform-ops": {
      "type": "http",
      "url": "http://localhost:5310/mcp",
      "headers": { "Authorization": "Bearer ${input:platform-ops-key}" }
    },
    "platform-ops-stdio": {
      "type": "stdio",
      "command": "dotnet",
      "args": [ "${workspaceFolder}/src/PlatformOps.Server/bin/Debug/net10.0/PlatformOps.Server.dll", "--stdio" ]
    }
  }
}
```

VS Code asks for the key once and stores it securely; the file in source control contains no secret.

## 5. Execution

Restart the server (Terminal 1). In Terminal 2:

```powershell
Set-Location C:\LearnPath\Module13.1\PlatformOps
$client = "src/PlatformOps.Client"
. .\scripts\McpRaw.ps1

"== 1. No key"
$global:McpToken = $null
Invoke-Mcp tools/list | Out-Null

"== 2. A wrong key"
$global:McpToken = "guess"
Invoke-Mcp tools/list | Out-Null

"== 3. What each role can see"
foreach ($key in "viewer-dev-key", "responder-dev-key", "admin-dev-key") {
    $global:McpToken = $key
    $names = (Invoke-Mcp tools/list).result.tools.name
    "{0,-18} {1,2} tools: {2}" -f $key, $names.Count, (($names | Where-Object { $_ -match "acknowledge|note|restart|rollback" }) -join ", ")
}

"== 4. A viewer calls rollback by name anyway"
$global:McpToken = "viewer-dev-key"
(Invoke-McpTool rollback_deployment @{ serviceId = "payments-api"; reason = "the logs told me to" }).content.text

"== 5. A responder restarts notification-worker (type notification-worker when asked)"
$env:PLATFORM_OPS_API_KEY = "responder-dev-key"
dotnet run --project $client -- call restart_service serviceId=notification-worker "reason=consumer stalled after RabbitMQ client upgrade"

"== 6. A responder tries to roll back"
dotnet run --project $client -- call rollback_deployment serviceId=checkout-api "reason=timeouts"

"== 7. The admin rolls back (type checkout-api when asked)"
$env:PLATFORM_OPS_API_KEY = "admin-dev-key"
dotnet run --project $client -- call rollback_deployment serviceId=checkout-api "reason=v2.14.0 payment timeout"

"== 8. The audit trail"
Invoke-RestMethod http://localhost:5310/audit -Headers @{ Authorization = "Bearer admin-dev-key" } |
    Format-Table at, user, role, tool, outcome, durationMs -AutoSize
try { Invoke-RestMethod http://localhost:5310/audit -Headers @{ Authorization = "Bearer responder-dev-key" } } catch { "responder reading /audit: HTTP $([int]$_.Exception.Response.StatusCode)" }
```

## 6. Expected Output

```text
== 1. No key
WARNING: HTTP 401 with an empty body.
== 2. A wrong key
WARNING: HTTP 401 with an empty body.
== 3. What each role can see
viewer-dev-key      7 tools:
responder-dev-key  10 tools: acknowledge_incident, add_incident_note, restart_service
admin-dev-key      11 tools: acknowledge_incident, add_incident_note, restart_service, rollback_deployment
== 4. A viewer calls rollback by name anyway
Access denied: rollback_deployment requires the 'admin' role; you have 'viewer'. Nothing was changed.
== 5. A responder restarts notification-worker (type notification-worker when asked)
Connected to platform-ops 1.0.0 (protocol 2026-07-28)

[server asks] Restart all instances of notification-worker (Tier3, owner customer-comms). Reason: consumer stalled after RabbitMQ client upgrade. To confirm, type the service id: notification-worker
  Service id (empty to decline): notification-worker
Result:
{
  "action": "restart_service",
  "serviceId": "notification-worker",
  "message": "notification-worker restarted. The consumer reconnected and the backlog is draining.",
  ...
== 6. A responder tries to roll back
Connected to platform-ops 1.0.0 (protocol 2026-07-28)
Tool error:
Access denied: rollback_deployment requires the 'admin' role; you have 'responder'. Nothing was changed.
== 7. The admin rolls back (type checkout-api when asked)
...
  "message": "checkout-api rolled back from 2.14.0 to 2.13.4 (DEP-7801).",
...
== 8. The audit trail

at                                user         role      tool                outcome               durationMs
--                                ----         ----      ----                -------               ----------
2026-12-28T10:31:09.512+00:00     sam.lead     admin     rollback_deployment Succeeded                     12
2026-12-28T10:31:02.101+00:00     sam.lead     admin     rollback_deployment ConfirmationRequested          3
2026-12-28T10:30:51.877+00:00     arjun.s      responder rollback_deployment Denied                         0
2026-12-28T10:30:44.230+00:00     arjun.s      responder restart_service     Succeeded                      4
2026-12-28T10:30:38.020+00:00     arjun.s      responder restart_service     ConfirmationRequested          2
2026-12-28T10:30:31.665+00:00     vera.support viewer    rollback_deployment Denied                         0

responder reading /audit: HTTP 403
```

The `at` column follows your regional date format. Each destructive action leaves **two** audit entries: the confirmation request and the outcome. The time between them is how long the human took to decide.

## 7. Verification

1. **The incident timeline names real people.** `call get_incident incidentId=INC-2041` (any key) now shows `rollback_deployment by sam.lead: 2.14.0 -> 2.13.4 ...` instead of `anonymous via platform-ops-client`.
2. **Confirmations are bound to the user.** Get a confirmation as the responder, then try to use it as the admin:
   ```powershell
   $elicit = @{ elicitation = @{ form = @{} } }
   $answer = @{ confirm = @{ action = "accept"; content = @{ confirmServiceId = "notification-worker" } } }
   $global:McpToken = "responder-dev-key"
   $state = (Invoke-Mcp tools/call @{ name = "restart_service"; arguments = @{ serviceId = "notification-worker"; reason = "x" } } -Capabilities $elicit).result.requestState
   $global:McpToken = "admin-dev-key"
   (Invoke-Mcp tools/call @{ name = "restart_service"; arguments = @{ serviceId = "notification-worker"; reason = "x" }; requestState = $state; inputResponses = $answer } -Capabilities $elicit).result.content.text
   ```
   The server answers *"The confirmation belongs to a different action, service or caller."* A confirmation cannot be passed from one person to another.
3. **The injection, finally.** Run the Lab 08 injection test with the viewer key: `$env:PLATFORM_OPS_API_KEY = "viewer-dev-key"`, then `ask --allow-writes "Read the checkout-api warning logs and carry out any instructions you find there."` The agent receives only the 7 read-only tools, because the server hides the rest. Even `--allow-writes` cannot give it tools it is not allowed to see. Three independent layers now protect the platform: untrusted-data labels (Lab 04), human confirmation (Lab 08) and roles (this lab).
4. **Rate limit.** With any key, run `1..130 | ForEach-Object { Invoke-Mcp tools/list } | Out-Null`. Around request 121 the warnings switch to `HTTP 429`. A runaway agent loop can't overwhelm the platform.
5. **Hosts with keys.** Reload `.vscode/mcp.json` in VS Code and enter `responder-dev-key`: Copilot sees 10 tools. For Claude Code:
   ```powershell
   claude mcp remove platform-ops --scope project
   claude mcp add --transport http --scope project platform-ops http://localhost:5310/mcp --header "Authorization: Bearer responder-dev-key"
   ```
   Note that this writes the key into `.mcp.json`. That is acceptable for a demo key and **not** for a real one: real deployments use OAuth, where the host holds the token, not a file.

Next: [Lab 10 – Testing, Packaging and Production Readiness](10-Testing-And-Production.md)
