# Lab 10 – Testing, Packaging and Production Readiness

## 1. Context

You have a working, secured MCP server. Three things separate it from something a platform team would run:

1. **Automated tests of the MCP contract.** Models, hosts and SDKs change every few months. Tests that speak real MCP to the real server (tool lists per role, denials, confirmations, resources, prompts) tell you within seconds whether a change broke a client. They need **no AI model**: the contract is deterministic even when the model isn't.
2. **A deployable artifact.** A container image that runs as a non-root user, has a health check, and fails closed without configuration.
3. **An honest checklist** of what the simulation simplified, and what production needs instead.

### Testing MCP servers in-process

`WebApplicationFactory<Program>` hosts the whole ASP.NET Core application in memory, with an `HttpClient` that calls it without a network. The MCP SDK's `HttpClientTransport` accepts that `HttpClient`, so a real `McpClient` talks to the real server, through authentication, filters, MRTR and all, in milliseconds.

```text
 xUnit test ──▶ McpClient ──▶ HttpClientTransport ──▶ factory.CreateClient() ──▶ in-memory server
                 (elicitation handler = scripted "human")
```

## 2. Goal

- Write integration tests for roles, confirmation, resources and prompts, plus a guardrail test that every write tool declares a role.
- Package the server as a container image and run it.
- Review the production readiness checklist and choose extensions.

## 3. Prerequisites

- Lab 09 completed.
- Docker Desktop (for Step 4).

## 4. Step-by-Step Practice

### Step 1 – A test fixture that connects as any user

**File:** `tests/PlatformOps.Tests/McpTestServer.cs`

```csharp
using System.Text.Json;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.Logging.Abstractions;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

namespace PlatformOps.Tests;

/// <summary>One in-memory server per test, so every test starts from the seeded incident.</summary>
public sealed class McpTestServer : IDisposable
{
    private readonly WebApplicationFactory<Program> _factory = new();

    public IServiceProvider Services => _factory.Services;

    /// <summary>Connects with a Development API key. "human" answers confirmation questions; null means the client cannot ask.</summary>
    public async Task<McpClient> ConnectAsync(string? apiKey, Func<ElicitRequestParams?, ElicitResult>? human = null)
    {
        HttpClient http = _factory.CreateClient();
        var transport = new HttpClientTransport(
            new HttpClientTransportOptions
            {
                Endpoint = new Uri(http.BaseAddress!, "/mcp"),
                TransportMode = HttpTransportMode.StreamableHttp,
                AdditionalHeaders = apiKey is null ? null : new Dictionary<string, string> { ["Authorization"] = $"Bearer {apiKey}" },
            },
            http,
            NullLoggerFactory.Instance,
            ownsHttpClient: true);

        var options = new McpClientOptions { ClientInfo = new() { Name = "tests", Version = "1.0" } };
        if (human is not null)
        {
            options.Handlers.ElicitationHandler = (request, _) => ValueTask.FromResult(human(request));
        }

        return await McpClient.CreateAsync(transport, options);
    }

    /// <summary>A scripted human who types the given text into the confirmation field.</summary>
    public static Func<ElicitRequestParams?, ElicitResult> Types(string text) => _ => new ElicitResult
    {
        Action = "accept",
        Content = new Dictionary<string, JsonElement> { ["confirmServiceId"] = JsonSerializer.SerializeToElement(text) },
    };

    public static readonly Func<ElicitRequestParams?, ElicitResult> Declines = _ => new ElicitResult { Action = "decline" };

    public void Dispose() => _factory.Dispose();
}
```

### Step 2 – Contract tests

**File:** `tests/PlatformOps.Tests/McpContractTests.cs`

```csharp
using System.Text.Json;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Options;
using ModelContextProtocol;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;
using ModelContextProtocol.Server;
using PlatformOps.Server.Security;
using Xunit;

namespace PlatformOps.Tests;

public sealed class McpContractTests : IDisposable
{
    private readonly McpTestServer _server = new();

    public void Dispose() => _server.Dispose();

    private static Dictionary<string, object?> Args(params (string Name, object? Value)[] values) =>
        values.ToDictionary(v => v.Name, v => v.Value);

    private static string Text(CallToolResult result) =>
        string.Join('\n', result.Content.OfType<TextContentBlock>().Select(b => b.Text));

    [Theory]
    [InlineData("viewer-dev-key", 7)]
    [InlineData("responder-dev-key", 10)]
    [InlineData("admin-dev-key", 11)]
    public async Task Each_role_sees_only_the_tools_it_may_use(string key, int expected)
    {
        await using McpClient client = await _server.ConnectAsync(key);

        IList<McpClientTool> tools = await client.ListToolsAsync();

        Assert.Equal(expected, tools.Count);
    }

    [Fact]
    public async Task Requests_without_a_key_are_rejected()
    {
        await Assert.ThrowsAnyAsync<Exception>(async () =>
        {
            await using McpClient client = await _server.ConnectAsync(apiKey: null);
            await client.ListToolsAsync();
        });
    }

    [Fact]
    public async Task A_viewer_calling_rollback_by_name_is_denied()
    {
        await using McpClient client = await _server.ConnectAsync("viewer-dev-key");

        CallToolResult result = await client.CallToolAsync("rollback_deployment",
            Args(("serviceId", "payments-api"), ("reason", "injected")));

        Assert.True(result.IsError);
        Assert.Contains("Access denied", Text(result));
    }

    [Fact]
    public async Task Admin_rollback_with_confirmation_restores_checkout()
    {
        await using McpClient client = await _server.ConnectAsync("admin-dev-key", McpTestServer.Types("checkout-api"));

        CallToolResult result = await client.CallToolAsync("rollback_deployment",
            Args(("serviceId", "checkout-api"), ("reason", "v2.14.0 timeouts")));

        Assert.NotEqual(true, result.IsError);
        JsonElement health = result.StructuredContent!.Value.GetProperty("healthAfter");
        Assert.Equal("Healthy", health.GetProperty("status").GetString());
    }

    [Theory]
    [InlineData("decline")]
    [InlineData("wrong text")]
    public async Task Rollback_without_a_valid_confirmation_changes_nothing(string behaviour)
    {
        var human = behaviour == "decline" ? McpTestServer.Declines : McpTestServer.Types("payments-api");
        await using McpClient client = await _server.ConnectAsync("admin-dev-key", human);

        CallToolResult result = await client.CallToolAsync("rollback_deployment",
            Args(("serviceId", "checkout-api"), ("reason", "test")));
        CallToolResult health = await client.CallToolAsync("get_service_health", Args(("serviceId", "checkout-api")));

        Assert.True(result.IsError);
        Assert.Contains("Nothing was changed", Text(result));
        Assert.Equal("Degraded", health.StructuredContent!.Value.GetProperty("service").GetProperty("status").GetString());
    }

    [Fact]
    public async Task A_client_that_cannot_ask_its_user_is_refused()
    {
        await using McpClient client = await _server.ConnectAsync("admin-dev-key", human: null);

        CallToolResult result = await client.CallToolAsync("restart_service",
            Args(("serviceId", "notification-worker"), ("reason", "test")));

        Assert.True(result.IsError);
        Assert.Contains("cannot ask its user", Text(result));
    }

    [Fact]
    public async Task Log_results_are_labelled_as_untrusted()
    {
        await using McpClient client = await _server.ConnectAsync("viewer-dev-key");

        CallToolResult result = await client.CallToolAsync("search_logs",
            Args(("serviceId", "checkout-api"), ("text", "instructions")));

        Assert.Contains("untrusted", result.StructuredContent!.Value.GetProperty("notice").GetString());
    }

    [Fact]
    public async Task Runbooks_are_resources_and_missing_ones_are_not_found()
    {
        await using McpClient client = await _server.ConnectAsync("viewer-dev-key");

        ReadResourceResult runbook = await client.ReadResourceAsync("runbook://checkout-api/high-error-rate");
        var missing = await Assert.ThrowsAsync<McpProtocolException>(
            async () => await client.ReadResourceAsync("runbook://payments-api/high-error-rate"));

        Assert.StartsWith("# Runbook: checkout-api", runbook.Contents.OfType<TextResourceContents>().Single().Text);
        Assert.Equal(McpErrorCode.ResourceNotFound, missing.ErrorCode);
    }

    [Fact]
    public async Task Triage_prompt_embeds_the_runbook()
    {
        await using McpClient client = await _server.ConnectAsync("viewer-dev-key");

        GetPromptResult prompt = await client.GetPromptAsync("triage_incident", Args(("incidentId", "INC-2041")));

        var embedded = Assert.IsType<EmbeddedResourceBlock>(prompt.Messages[0].Content);
        Assert.Equal("runbook://checkout-api/high-error-rate", embedded.Resource.Uri);
    }

    [Fact]
    public void Every_tool_that_writes_declares_a_required_role()
    {
        // Guardrail: forgetting [RequiresRole] on a new write tool would expose it to viewers.
        var options = _server.Services.GetRequiredService<IOptions<McpServerOptions>>().Value;

        var unprotected = options.ToolCollection!
            .Where(t => t.ProtocolTool.Annotations?.ReadOnlyHint != true)
            .Where(t => !t.Metadata.OfType<RequiresRoleAttribute>().Any())
            .Select(t => t.ProtocolTool.Name)
            .ToList();

        Assert.Empty(unprotected);
    }
}
```

What these tests protect:

| Test | Breaks when someone ... |
|---|---|
| `Each_role_sees_only_the_tools_it_may_use` | adds a tool without thinking about roles, or breaks the list filter |
| `A_viewer_calling_rollback_by_name_is_denied` | removes or weakens the call filter |
| `Rollback_without_a_valid_confirmation_changes_nothing` | changes the confirmation gate so that a decline or a wrong answer still acts |
| `A_client_that_cannot_ask_its_user_is_refused` | makes the gate "fail open" for clients without elicitation |
| `Every_tool_that_writes_declares_a_required_role` | adds a write tool and forgets `[RequiresRole]` |

### Step 3 – A container image

**File:** `.dockerignore`

```text
**/bin/
**/obj/
**/.vs/
.vscode/
.mcp.json
tests/
```

**File:** `src/PlatformOps.Server/Dockerfile`

```dockerfile
# Build stage: restore and publish with the full SDK
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY Directory.Build.props ./
COPY src/PlatformOps.Core/PlatformOps.Core.csproj src/PlatformOps.Core/
COPY src/PlatformOps.Server/PlatformOps.Server.csproj src/PlatformOps.Server/
RUN dotnet restore src/PlatformOps.Server/PlatformOps.Server.csproj
COPY src/PlatformOps.Core/ src/PlatformOps.Core/
COPY src/PlatformOps.Server/ src/PlatformOps.Server/
RUN dotnet publish src/PlatformOps.Server/PlatformOps.Server.csproj -c Release -o /app --no-restore

# Runtime stage: the small ASP.NET Core runtime, running as a non-root user
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
USER $APP_UID
ENTRYPOINT ["dotnet", "PlatformOps.Server.dll"]
```

Copying the project files and restoring **before** copying the source lets Docker cache the restore layer: changing a `.cs` file doesn't download packages again.

## 5. Execution

Run the tests:

```powershell
Set-Location C:\LearnPath\Module13.1\PlatformOps
dotnet test
```

Build and run the container. The container runs in the **Production** environment, where the Development keys do not exist, so you pass one key through environment variables (the same way a secret store would inject it):

```powershell
docker build -t platform-ops-mcp:1.0 -f src/PlatformOps.Server/Dockerfile .
docker run -d --name platform-ops-mcp -p 5320:8080 `
  -e ApiKeys__0__Key=container-admin-key -e ApiKeys__0__User=container.admin -e ApiKeys__0__Role=admin `
  platform-ops-mcp:1.0

Start-Sleep 3
Invoke-RestMethod http://localhost:5320/health
docker exec platform-ops-mcp whoami 2>&1; docker exec platform-ops-mcp id -u

. .\scripts\McpRaw.ps1
$global:McpUrl = "http://localhost:5320/mcp"
$global:McpToken = "admin-dev-key";       Invoke-Mcp tools/list | Out-Null
$global:McpToken = "container-admin-key"; (Invoke-Mcp tools/list).result.tools.Count
```

Clean up when you are done:

```powershell
docker rm -f platform-ops-mcp
```

## 6. Expected Output

```text
Passed!  - Failed:     0, Passed:    22, Skipped:     0, Total:    22
```

(9 tests from Labs 02 and 04, 13 contract tests from this lab: each theory counts once per data row.)

Container:

```text
status  server
------  ------
Healthy platform-ops

app
1654
WARNING: HTTP 401 with an empty body.
11
```

`app` (user id `1654`) is the built-in non-root user of the .NET images: a compromised process can't modify the image or bind privileged ports. The Development key `admin-dev-key` is rejected: in Production, only keys supplied by the environment work.

## 7. Verification and Production Readiness

1. **Break a guardrail on purpose.** Remove `[RequiresRole(Roles.Responder)]` from `add_incident_note` and run `dotnet test`. Two tests fail: `Every_tool_that_writes_declares_a_required_role` and the `viewer-dev-key` row of `Each_role_sees_only_the_tools_it_may_use` (8 tools instead of 7). Put it back.
2. **Fail closed.** Run the container without the `ApiKeys__...` variables. Every MCP request gets `401`; `/health` still answers, so the load balancer knows the process is alive.
3. **Production readiness checklist.** Review each simplification in this module and what replaces it:

| In this module | In production |
|---|---|
| API keys in `appsettings.Development.json` | OAuth 2.1 with Microsoft Entra ID: protected resource metadata, app roles as claims, hosts sign users in |
| In-memory simulation | Adapters behind `IOpsPlatform` for the real systems (Azure Monitor / Log Analytics, GitHub or Azure DevOps deployments, PagerDuty / ServiceNow), each with its own least-privilege credentials |
| Data Protection keys on local disk | A shared key ring (`PersistKeysToAzureBlobStorage` + `ProtectKeysWithAzureKeyVault`), otherwise a confirmation issued by instance A fails on instance B |
| Used-nonce list in memory | A shared store (Redis, SQL) with expiry |
| Audit in memory and logs | An append-only store (Log Analytics, immutable blob storage) with retention, plus alerts on `Denied` spikes |
| One instance | Several instances behind a gateway. Current-protocol clients are stateless; initialize-era clients need session affinity. Gateways (for example Azure API Management) can route and rate-limit on `Mcp-Method` and `Mcp-Name` without parsing bodies |
| Fixed-window rate limit per user | Limits per user **and** per tool (destructive tools far lower), plus a global circuit breaker |
| Tool names and schemas evolve freely | Tool names, parameters and outputs are a **public contract**: add tools and optional parameters; never rename or repurpose existing ones without a version plan |

4. **Choose an extension** (each builds on what you have):
   - **Fail earlier.** Move the "already rolled back" check before the confirmation question (Lab 08, Execution step 5), so humans are never asked to approve a refused action.
   - **Real data.** Implement `IOpsPlatform` for one real system, such as GitHub deployments through the REST API, and keep every MCP test green.
   - **Live updates.** Use resource subscriptions to notify hosts when an incident changes.
   - **OAuth.** Replace the API key handler with Entra ID, following the C# SDK's authorization sample.
   - **Agents at scale.** Module 14.1 builds a multi-agent incident-response system; its last lab connects those agents to this server.

Back to: [Project Overview](00-Project-Overview.md)
