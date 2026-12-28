# Lab 03 – Your First MCP Server: Service Catalog Tools

## 1. Context

An MCP **server** publishes capabilities; an MCP **client** (inside a *host* such as VS Code, Claude or your own agent) discovers and uses them. They exchange **JSON-RPC 2.0** messages over a **transport**:

| Transport | How it works | Use it when |
|---|---|---|
| **Streamable HTTP** | The client POSTs JSON-RPC messages to one endpoint (here `/mcp`). The server answers with JSON or a short Server-Sent Events (SSE) stream. | The server is shared by a team, runs in a container or the cloud, or needs authentication. **This module's main transport.** |
| **stdio** | The host starts the server as a child process and exchanges messages over stdin/stdout. | A personal, local tool. Lab 06 adds a stdio mode. |

### Two generations of the protocol

The MCP specification is versioned by date. You will meet two generations in the wild, and this server supports both:

| | Up to `2025-11-25` ("initialize-era") | `2026-07-28` (current) |
|---|---|---|
| Start of a conversation | `initialize` request, then `notifications/initialized` | No handshake. Optional `server/discover` to read capabilities. |
| Who the client is | Sent once in `initialize` | Sent **on every request** in `params._meta` (`protocolVersion`, `clientInfo`, `clientCapabilities`) |
| Sessions | Server returns `Mcp-Session-Id`; the client echoes it | **No sessions.** Every request stands alone, so any server instance behind a load balancer can answer it. |
| HTTP headers | `Mcp-Session-Id`, `MCP-Protocol-Version` | `MCP-Protocol-Version`, plus **`Mcp-Method`** and **`Mcp-Name`** (for example `tools/call` + `get_service`) so gateways can route, rate-limit and authorise without parsing the body |
| Asking the user mid-call (Lab 08) | Server sends an `elicitation/create` request back over the session | **Multi Round-Trip Requests (MRTR)**: the tool returns `input_required`; the client asks the user and retries the call |

The C# SDK 2.5.0 defaults to the current, **stateless** model. Some hosts (older Inspector builds, some IDE versions) still speak the initialize-era protocol. The server below uses `HttpServerSessionMode.StatefulForInitializeClients`: current clients are served statelessly, and initialize-era clients still get a session. One endpoint, both generations.

In this lab you build the server, give it two **catalog tools**, and talk to it two ways: raw JSON-RPC from PowerShell (to see the protocol) and the **MCP Inspector** (the official debugging tool).

## 2. Goal

- Host an MCP server on `http://localhost:5310/mcp` with a name, version and instructions.
- Implement `list_services` and `get_service` as tools that use dependency injection.
- Return **structured content** (typed JSON plus a schema), mark the tools **read-only**, and turn domain errors into MCP tool errors the model can act on.
- Inspect `server/discover`, `tools/list` and `tools/call` on the wire, in both protocol generations.

## 3. Prerequisites

- Lab 02 completed. `dotnet test` passes.
- Node.js 20 or later (Lab 01) for the MCP Inspector.

## 4. Step-by-Step Practice

### Step 1 – Fix the server port

**Replace the entire file:** `src/PlatformOps.Server/Properties/launchSettings.json`

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5310",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

### Step 2 – Translate domain errors into MCP errors

A tool can fail in two ways, and MCP treats them differently:

- **Protocol errors** (unknown tool, malformed request) come back as JSON-RPC `error` objects. The *client software* handles them.
- **Tool execution errors** (unknown service, refused rollback) come back as a normal result with `isError: true` and a readable message. The *model* reads them and can correct itself, for example by calling `list_services` and retrying with the right id.

The SDK turns an `McpException` thrown inside a tool into an `isError` result and keeps its message. **Any other exception** becomes the generic text `An error occurred invoking '<tool>'.` so internal details (stack traces, connection strings, host names) never leak to the client. The helper below converts the platform's deliberately safe `PlatformException` messages into `McpException`.

**File:** `src/PlatformOps.Server/Tools/ToolGuard.cs`

```csharp
using ModelContextProtocol;
using PlatformOps.Core.Platform;

namespace PlatformOps.Server.Tools;

/// <summary>Turns safe domain errors into MCP tool errors that the model can read and act on.</summary>
internal static class ToolGuard
{
    public static T Run<T>(Func<T> action)
    {
        try
        {
            return action();
        }
        catch (PlatformException ex)
        {
            throw new McpException(ex.Message);
        }
    }
}
```

### Step 3 – The catalog tools

**File:** `src/PlatformOps.Server/Tools/ServiceCatalogTools.cs`

```csharp
using System.ComponentModel;
using ModelContextProtocol.Server;
using PlatformOps.Core.Models;
using PlatformOps.Core.Platform;

namespace PlatformOps.Server.Tools;

public sealed record ServiceSummary(string Id, string Name, ServiceTier Tier, string OwnerTeam, string OnCall);

public sealed record ServiceCatalog(int Count, IReadOnlyList<ServiceSummary> Services);

/// <summary>
/// A tool class with constructor injection. The SDK creates an instance per call through DI,
/// so tools can use any registered service (repositories, HTTP clients, options, loggers).
/// </summary>
[McpServerToolType]
public sealed class ServiceCatalogTools(IOpsPlatform platform)
{
    [McpServerTool(Name = "list_services", Title = "List services",
        ReadOnly = true, Idempotent = true, OpenWorld = false, UseStructuredContent = true)]
    [Description("Lists the services of the Northwind online store with their tier, owner team and on-call engineer. " +
                 "Call this first to find the exact service id that other tools need.")]
    public ServiceCatalog ListServices(
        [Description("Optional tier filter: 1 (customer-critical), 2 or 3. Omit to list all services.")] int? tier = null)
    {
        var services = platform.ListServices()
            .Where(s => tier is null || (int)s.Tier == tier)
            .Select(s => new ServiceSummary(s.Id, s.Name, s.Tier, s.OwnerTeam, s.OnCall))
            .ToList();
        return new ServiceCatalog(services.Count, services);
    }

    [McpServerTool(Name = "get_service", Title = "Get service details",
        ReadOnly = true, Idempotent = true, OpenWorld = false, UseStructuredContent = true)]
    [Description("Returns one service: description, tier, owner team, on-call engineer, dependencies and runbook names.")]
    public ServiceInfo GetService(
        [Description("The service id, for example checkout-api.")] string serviceId)
        => ToolGuard.Run(() => platform.GetService(serviceId));
}
```

How the SDK turns this class into MCP tools:

| C# | What the client sees |
|---|---|
| `Name = "list_services"` | The tool name. Use `snake_case` verb phrases; models choose tools by name and description. |
| `[Description]` on the method | The tool description: say **when** to use it, not only what it does. |
| `[Description]` on a parameter | The parameter description inside the generated JSON `inputSchema`. |
| `int? tier = null` | An optional parameter (not listed in `required`). |
| `ReadOnly`, `Idempotent`, `OpenWorld` | **Tool annotations** (`readOnlyHint`, ...): hints hosts use to decide whether to ask the user before running a tool. |
| `UseStructuredContent = true` + a record return type | The result carries `structuredContent` (typed JSON) **and** the tool advertises an `outputSchema`. Clients get data, not prose. |

> Annotations are **hints, not security**. A malicious or buggy client can ignore them. Real enforcement (who may call what) happens on the server, in Lab 09.

### Step 4 – Host the server

**Replace the entire file:** `src/PlatformOps.Server/Program.cs`

```csharp
using ModelContextProtocol.AspNetCore;
using PlatformOps.Core.Platform;
using PlatformOps.Core.Runbooks;
using PlatformOps.Server.Tools;

var builder = WebApplication.CreateBuilder(args);

// The platform behind the tools. Singletons: the simulation keeps its state for the life of the process.
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<IOpsPlatform, InMemoryOpsPlatform>();
builder.Services.AddSingleton<RunbookLibrary>();

builder.Services
    .AddMcpServer(options =>
    {
        options.ServerInfo = new() { Name = "platform-ops", Title = "Northwind Platform Ops", Version = "1.0.0" };
        options.ServerInstructions =
            "Operations tools for the Northwind Retail online store. Start with list_services to find service ids. " +
            "Prefer read-only tools to investigate before suggesting any change.";
    })
    .WithHttpTransport(http =>
    {
        // Current (2026-07-28) clients are served statelessly; initialize-era clients still get a session.
        http.SessionMode = HttpServerSessionMode.StatefulForInitializeClients;
    })
    .WithTools<ServiceCatalogTools>();

var app = builder.Build();

app.MapGet("/health", () => Results.Ok(new { status = "Healthy", server = "platform-ops" }));
app.MapMcp("/mcp");

app.Run();

// Makes Program visible to WebApplicationFactory in the integration tests (Lab 10).
public partial class Program;
```

`WithTools<ServiceCatalogTools>()` registers exactly one class. `WithToolsFromAssembly()` would also work, but explicit registration makes it obvious, in code review, which capabilities a server exposes.

### Step 5 – A raw MCP helper for PowerShell

To *see* the protocol, you will send hand-written JSON-RPC messages. This helper builds the current-protocol envelope (`_meta`, `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`) and returns the parsed JSON-RPC response. Later labs reuse it.

**File:** `scripts/McpRaw.ps1`

```powershell
# A tiny raw MCP client, for learning only. Load it with:  . .\scripts\McpRaw.ps1
$global:McpUrl = "http://localhost:5310/mcp"
$global:McpVersion = "2026-07-28"
$global:McpToken = $null          # Lab 09: set to an API key

function Invoke-Mcp {
    param(
        [Parameter(Mandatory)][string]$Method,
        [hashtable]$Params = @{},
        [hashtable]$Capabilities = @{}
    )
    # In the current protocol the client describes itself on every request.
    $Params["_meta"] = @{
        "io.modelcontextprotocol/protocolVersion"    = $global:McpVersion
        "io.modelcontextprotocol/clientInfo"         = @{ name = "powershell"; version = "1.0" }
        "io.modelcontextprotocol/clientCapabilities" = $Capabilities
    }
    $headers = @{
        Accept                 = "application/json, text/event-stream"
        "MCP-Protocol-Version" = $global:McpVersion
        "Mcp-Method"           = $Method
    }
    if ($Params.ContainsKey("name")) { $headers["Mcp-Name"] = [string]$Params["name"] }   # tools/call, prompts/get
    if ($Params.ContainsKey("uri"))  { $headers["Mcp-Name"] = [string]$Params["uri"] }    # resources/read
    if ($global:McpToken) { $headers["Authorization"] = "Bearer $global:McpToken" }

    $body = @{ jsonrpc = "2.0"; id = Get-Random -Maximum 100000; method = $Method; params = $Params } |
        ConvertTo-Json -Depth 30 -Compress
    $response = Invoke-WebRequest -Method Post -Uri $global:McpUrl -Headers $headers -ContentType "application/json" `
        -Body $body -SkipHttpErrorCheck
    $text = if ($response.Content -is [byte[]]) { [Text.Encoding]::UTF8.GetString($response.Content) } else { [string]$response.Content }

    # The server answers with an SSE stream ("data: {json}") or plain JSON.
    $data = $text -split "`n" | Where-Object { $_ -like "data: *" } | Select-Object -Last 1
    $json = if ($data) { $data.Substring(6) } else { $text }
    if ([string]::IsNullOrWhiteSpace($json)) {
        Write-Warning "HTTP $([int]$response.StatusCode) with an empty body."
        return $null
    }

    $message = $json | ConvertFrom-Json
    if ($message.error) { Write-Warning "HTTP $([int]$response.StatusCode), JSON-RPC error $($message.error.code): $($message.error.message)" }
    return $message
}

function Invoke-McpTool([string]$Name, [hashtable]$Arguments = @{}) {
    (Invoke-Mcp -Method "tools/call" -Params @{ name = $Name; arguments = $Arguments }).result
}
```

## 5. Execution

**Terminal 1** – start the server and leave it running:

```powershell
Set-Location C:\LearnPath\Module13.1\PlatformOps
dotnet run --project src/PlatformOps.Server
```

**Terminal 2** – speak raw MCP (current protocol):

```powershell
Set-Location C:\LearnPath\Module13.1\PlatformOps
. .\scripts\McpRaw.ps1

# 1. Discover the server: identity, capabilities and instructions
(Invoke-Mcp server/discover).result | ConvertTo-Json -Depth 5

# 2. Which tools exist?
(Invoke-Mcp tools/list).result.tools |
    Format-Table name, title, @{ n = "readOnly"; e = { $_.annotations.readOnlyHint } }, @{ n = "hasOutputSchema"; e = { [bool]$_.outputSchema } }

# 3. Call them
(Invoke-McpTool list_services @{ tier = 1 }).structuredContent.services | Format-Table
(Invoke-McpTool get_service @{ serviceId = "checkout-api" }).structuredContent | ConvertTo-Json
Invoke-McpTool get_service @{ serviceId = "chekout-api" } | ConvertTo-Json -Depth 5
```

**Terminal 2** – now the **initialize-era** protocol, to see a session being created:

```powershell
$headers = @{ Accept = "application/json, text/event-stream" }
$init = '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"legacy-ps","version":"1.0"}}}'
$r = Invoke-WebRequest -Method Post -Uri http://localhost:5310/mcp -Headers $headers -ContentType "application/json" -Body $init
"Mcp-Session-Id: $($r.Headers['Mcp-Session-Id'])"
```

**Terminal 2** – the **MCP Inspector** in CLI mode (no browser needed):

```powershell
npx -y @modelcontextprotocol/inspector --cli http://localhost:5310/mcp --transport http --method tools/list
npx -y @modelcontextprotocol/inspector --cli http://localhost:5310/mcp --transport http --method tools/call --tool-name list_services --tool-arg tier=3
```

## 6. Expected Output

`server/discover` returns what `initialize` used to return, without opening a session:

```json
{
  "supportedVersions": [ "2026-07-28" ],
  "capabilities": { "tools": {} },
  "instructions": "Operations tools for the Northwind Retail online store. Start with list_services to find service ids. Prefer read-only tools to investigate before suggesting any change.",
  "ttlMs": 0,
  "cacheScope": "private",
  "resultType": "complete",
  "_meta": {
    "io.modelcontextprotocol/serverInfo": { "name": "platform-ops", "title": "Northwind Platform Ops", "version": "1.0.0" }
  }
}
```

`tools/list`:

```text
name          title               readOnly hasOutputSchema
----          -----               -------- ---------------
list_services List services           True            True
get_service   Get service details     True            True
```

Tier 1 services, and the details of `checkout-api`:

```text
id             name           tier  ownerTeam      onCall
--             ----           ----  ---------      ------
checkout-api   Checkout API   Tier1 commerce       arjun.s
payments-api   Payments API   Tier1 payments       chen.w
storefront-web Storefront Web Tier1 web-experience maya.k
```

```json
{
  "id": "checkout-api",
  "name": "Checkout API",
  "tier": "Tier1",
  "ownerTeam": "commerce",
  "onCall": "arjun.s",
  "description": "Places orders: validates the basket, authorises payment and reserves stock.",
  "dependsOn": [ "payments-api", "inventory-service" ],
  "runbooks": [ "high-error-rate" ]
}
```

The misspelt `chekout-api` is **not** a protocol error. It is a successful JSON-RPC response whose tool result has `isError: true` and a message the model can act on:

```json
{
  "content": [
    {
      "type": "text",
      "text": "An error occurred invoking 'get_service': Unknown service 'chekout-api'. Known services: storefront-web, catalog-api, checkout-api, payments-api, inventory-service, notification-worker."
    }
  ],
  "isError": true,
  "resultType": "complete",
  "_meta": { "io.modelcontextprotocol/serverInfo": { "name": "platform-ops", "title": "Northwind Platform Ops", "version": "1.0.0" } }
}
```

The initialize-era request gets a session id (a random value):

```text
Mcp-Session-Id: A7c4utx9sTX9fF2Z4d-QeQ
```

The Inspector CLI prints the same two tools as JSON, and the `tier=3` call returns one service: `notification-worker`.

## 7. Verification

1. **Health.** `curl.exe http://localhost:5310/health` returns `{"status":"Healthy","server":"platform-ops"}`.
2. **Routing headers are required.** Send a current-protocol request without `Mcp-Method`:
   ```powershell
   Invoke-WebRequest -Method Post -Uri http://localhost:5310/mcp -SkipHttpErrorCheck -ContentType "application/json" `
     -Headers @{ Accept = "application/json, text/event-stream"; "MCP-Protocol-Version" = "2026-07-28" } `
     -Body '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28"}}}' |
     Select-Object StatusCode, Content
   ```
   The server answers `400` with `Missing required Mcp-Method header.` It also rejects headers that disagree with the body: a `tools/call` for `get_service` sent with `Mcp-Name: list_services` fails with `Header mismatch: Mcp-Name header value 'list_services' does not match body value 'get_service'`. Because the server enforces both rules, gateways in front of it can rely on the headers to route, rate-limit and authorise.
3. **Output schema.** Run `(Invoke-Mcp tools/list).result.tools[1].outputSchema | ConvertTo-Json -Depth 6`. It describes every property of `ServiceInfo`; `tier` is a string with `enum: ["Tier1","Tier2","Tier3"]`, thanks to the `JsonStringEnumConverter` from Lab 02.
4. **Stateless means stateless.** Stop the server (Ctrl+C) and start it again. In Terminal 2, run `Invoke-McpTool list_services` straight away: it works, because there is no session to re-establish.
5. **Interactive Inspector.** Run `npx -y @modelcontextprotocol/inspector`, open the URL it prints (it contains a session token), choose transport **Streamable HTTP**, URL `http://localhost:5310/mcp`, and **Connect**. Under **Tools**, run `list_services` with and without `tier`. The **History** pane shows the JSON-RPC messages; compare them with the ones you sent from PowerShell.
6. **Reflect.** Why does the error for `chekout-api` list the known services? Think about who reads that message, and what they will do next.

Next: [Lab 04 – Diagnostic Tools](04-Diagnostic-Tools.md)
