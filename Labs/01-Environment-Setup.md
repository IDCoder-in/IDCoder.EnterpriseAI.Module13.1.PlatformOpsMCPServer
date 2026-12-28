# Lab 01 – Environment Setup

## 1. Context

This module needs fewer moving parts than a RAG project: the MCP server is self-contained (its "platform" is simulated in memory), so there is no database to run. You need:

| Tool | Used for | Required? |
|---|---|---|
| .NET 10 SDK | Server, client, tests | Yes |
| Node.js 20+ (`npx`) | MCP Inspector, the official MCP debugging tool | Yes |
| An MCP host: VS Code with GitHub Copilot, Claude Code or Claude Desktop | Using the server from a real AI application (Lab 06 onward) | At least one recommended |
| A chat model: Groq API key (free tier), OpenAI API key, or Ollama | The AI ops agent in Labs 07–08 | One of them |
| Docker Desktop | Ollama container (if used) and the container image in Lab 10 | For Lab 10 |

> **Model choice.** The agent in Labs 07–08 sends large requests (all tool schemas and results). On a laptop CPU, Ollama with `qwen2.5:3b` takes 10–20 minutes per question; Groq takes seconds. Use Groq if you can. Everything else in the module needs no model at all.

## 2. Goal

- Install and check the required tools.
- Prepare a chat provider for Labs 07–08.
- Create the working folder.

## 3. Prerequisites

- Windows 10/11, macOS or Linux. The commands use PowerShell 7 (`pwsh`), available on all three.
- About 5 GB of free disk space (more if you use Ollama).

## 4. Step-by-Step Practice

### Step 1 – .NET 10 SDK

Install from https://dotnet.microsoft.com/download/dotnet/10.0, then check:

```powershell
dotnet --version
```

### Step 2 – Node.js and the MCP Inspector

Install Node.js 20 LTS or later from https://nodejs.org. The Inspector needs no installation; `npx` downloads it on first use:

```powershell
node --version
npx -y @modelcontextprotocol/inspector --help | Select-Object -First 3
```

### Step 3 – An MCP host (choose at least one)

- **VS Code** with the **GitHub Copilot** extension (Copilot Free is enough). MCP servers are configured in `.vscode/mcp.json`.
- **Claude Code**: install it by following https://claude.com/claude-code, then run `claude` and sign in.
- **Claude Desktop**: https://claude.ai/download.

### Step 4 – A chat provider for the agent

**Option A – Groq (recommended).** Create a free API key at https://console.groq.com, then set it **in your terminal session only**:

```powershell
$env:GROQ_API_KEY = "<your key>"
```

**Option B – OpenAI.** `$env:OPENAI_API_KEY = "<your key>"`.

**Option C – Ollama (local, free, slow on CPU).** If you completed earlier modules you have the `learnpath-ollama` container:

```powershell
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

Otherwise create it first: `docker run -d --name learnpath-ollama -p 11434:11434 -v learnpath-ollama:/root/.ollama ollama/ollama`.

> **Never write a real API key into source code, `appsettings.json` or these lab files.** Environment variables (or `dotnet user-secrets`) keep keys out of Git.

### Step 5 – The working folder

<!-- verify:run -->
```powershell
New-Item -ItemType Directory -Force C:\LearnPath\Module13.1 | Out-Null
Set-Location C:\LearnPath\Module13.1
Get-Location
```

On macOS or Linux, use a folder such as `~/LearnPath/Module13.1` and adjust paths in later labs.

## 5. Execution

Run the checks together:

```powershell
"dotnet : " + (dotnet --version)
"node   : " + (node --version)
"npx    : " + (npx --version)
"docker : " + ((docker --version) 2>$null)
"groq   : " + [bool]$env:GROQ_API_KEY
"openai : " + [bool]$env:OPENAI_API_KEY
try { "ollama : " + ((Invoke-RestMethod http://localhost:11434/api/tags).models.name -join ", ") } catch { "ollama : not running" }
```

## 6. Expected Output

Versions vary; what matters is that nothing is missing.

```text
dotnet : 10.0.405
node   : v22.12.0
npx    : 10.9.0
docker : Docker version 28.1.1, build 4eba377
groq   : True
openai : False
ollama : qwen2.5:3b, llama3.2:3b, bge-m3:latest
```

At least one of `groq`, `openai` or `ollama` must show a usable provider before Lab 07.

## 7. Verification

1. `dotnet --version` starts with `10.`.
2. `npx -y @modelcontextprotocol/inspector --help` prints usage text.
3. You can open at least one MCP host.
4. Your API key (if any) is set only as an environment variable: `Get-ChildItem C:\LearnPath -Recurse -File | Select-String -Pattern "gsk_|sk-" -List` finds nothing.

Next: [Lab 02 – Solution and Platform Domain](02-Solution-And-Platform-Domain.md)
