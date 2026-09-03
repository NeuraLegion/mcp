# Bright MCP Integration

Bright's [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) integration brings **AI-powered application security testing** directly into your development workflow. Your AI coding assistant can discover API endpoints, run security scans, and review vulnerabilities — all through natural language conversation.

> **Bright MCP is a remote, cloud-hosted MCP server.** There is nothing to install locally — you simply point your MCP-compatible client at Bright's endpoint and authenticate with an API key.

## Quick Start

### 1. Get a Bright API Key

Create a dedicated API key in your Bright account. This can be a **personal**, **project**, or **organization-level** key with the relevant scopes. See [Personal API Key Scopes](https://docs.brightsec.com/docs/personal-api-key-scopes) for details.

### 2. Configure Your Client

Add Bright as a remote MCP server in your IDE or tool of choice. The server URL is:

```
https://app.brightsec.com/mcp
```

> **Note:** If your organization uses a dedicated Bright cluster, replace `app.brightsec.com` with your cluster's hostname.

See [Client Configuration](#client-configuration) below for IDE-specific instructions.

### 3. Start Using It

Ask your AI assistant something like:

```
Scan https://my-app.example.com for security vulnerabilities
```

Your assistant will use the Bright MCP tools to list projects, discover entrypoints, run scans, and report findings.

---

## Client Configuration

### VS Code (GitHub Copilot)

Add the following to your MCP configuration (via Command Palette → "MCP: Add Server" → Global, or manually edit your `mcp.json`):

```json
{
  "servers": {
    "brightsec.com": {
      "type": "sse",
      "url": "https://app.brightsec.com/mcp",
      "headers": {
        "Authorization": "Api-Key ${input:apiKey}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "apiKey",
      "description": "Enter your Bright API Key",
      "password": true
    }
  ]
}
```

Then go to the **Extensions tab**, right-click the **brightsec.com** MCP server, and choose **Start Server**. You'll be prompted to enter your API key.

> Full guide: [Configure Bright MCP in VS Code](https://docs.brightsec.com/docs/configure-in-vscode)

### Augment Code

1. Open the **Augment Code** extension settings → **Tools** → **MCP**.
2. Click **+ Add remote MCP**.
3. Fill in:
   - **Connection Type:** HTTP
   - **Authentication Type:** Header
   - **Name:** BrightSec
   - **URL:** `https://app.brightsec.com/mcp`
   - **Header Name:** `Authorization`
   - **Header Value:** `Api-Key YOUR_API_KEY`
4. Click **Save**.

> Full guide: [Configure Bright MCP in Augment Code](https://docs.brightsec.com/docs/configure-bright-mcp-in-augment-code)

### Cursor

Add to your Cursor MCP settings (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "brightsec": {
      "url": "https://app.brightsec.com/mcp",
      "headers": {
        "Authorization": "Api-Key YOUR_API_KEY"
      }
    }
  }
}
```

### Windsurf

Add to your Windsurf MCP configuration (`~/.codeium/windsurf/mcp_config.json`):

```json
{
  "mcpServers": {
    "brightsec": {
      "serverUrl": "https://app.brightsec.com/mcp",
      "headers": {
        "Authorization": "Api-Key YOUR_API_KEY"
      }
    }
  }
}
```

### Generic MCP Client

Any MCP-compatible client that supports **remote HTTP/SSE servers** can connect to Bright. Configure it with:

| Setting         | Value                              |
| --------------- | ---------------------------------- |
| **Transport**   | SSE (Server-Sent Events) or HTTP   |
| **URL**         | `https://app.brightsec.com/mcp`    |
| **Auth Header** | `Authorization: Api-Key YOUR_KEY`  |

---

## Available Tools

Bright MCP exposes 36 tools to your AI assistant. Each one also carries MCP
[tool annotations](https://modelcontextprotocol.io/docs/concepts/tools), so a client can tell
read-only lookups from calls that change state before asking you to confirm:

| Kind | Meaning |
| ---- | ------- |
| read | Read-only. `readOnlyHint: true`. |
| write | Creates or updates something, but nothing is lost. `destructiveHint: false`. |
| destructive | Deletes, cancels, or sends attack traffic at a target. `destructiveHint: true`. |

### Project Management

| Tool | Kind | Required | Description |
| ---- | ---- | -------- | ----------- |
| **listProjects** | read | — | List all projects available to the API key. Use this to find the project IDs needed for other operations. Filter with `id` (an array of project IDs). |

### Endpoint Discovery

| Tool | Kind | Required | Description |
| ---- | ---- | -------- | ----------- |
| **runDiscovery** | destructive | `projectId`, `name` | Discover API endpoints using crawling (`crawlerUrls`) or API definitions (`fileId` from `uploadApiDefinition`). At least one of the two is required. Crawling submits forms on the target, hence "destructive". For private/local targets, pass a connected repeater via `repeaters`. |
| **getDiscoveryStatus** | read | `projectId`, `discoveryId` | Get the current status of a discovery run. |
| **stopDiscovery** | destructive | `projectId`, `discoveryId` | Stop a running discovery. Only succeeds when the discovery is in a stoppable state. |
| **listDiscoveries** | read | `projectId` | List discovery history for a project. View past discovery runs or monitor ongoing endpoint discovery. |
| **uploadApiDefinition** | write | `projectId` | Upload an API definition file (OpenAPI/Swagger) by URL or content. Provide either `url`, or both `content` and `filename`. Returns a file ID to reference in discovery runs. |
| **getDiscoveryLogs** | read | `projectId`, `discoveryId` | Get engine logs for a discovery, with severity, search, and cursor filters. |
| **getDiscoveryWarnings** | read | `projectId`, `discoveryId` | Get warnings recorded on a discovery run. |

### Entrypoint Management

| Tool | Kind | Required | Description |
| ---- | ---- | -------- | ----------- |
| **listEntrypoints** | read | `projectId` | List discovered API endpoints/URLs for a project. Use this to select entrypoints for scans or evaluate attack surface coverage. Filter by HTTP method, status, host, and text search. |
| **getEntrypoint** | read | `projectId`, `entrypointId` | Get detailed information about a specific entrypoint by ID, including headers, body, and configuration. |
| **addEntrypoint** | write | `projectId`, `request` | Add a new entrypoint to a project. Entrypoints define HTTP requests (method, URL, headers, body) that can be used for security scanning. |
| **editEntrypoint** | write | `projectId`, `entrypointId`, `request` | Update an existing entrypoint. Modify the HTTP request definition, authentication, or repeater settings. |
| **deleteEntrypoint** | destructive | `projectId`, `entrypointId` | Delete an entrypoint from a project. Cannot be undone. |
| **listScanEntrypoints** | read | `projectId`, `scanId` | List entrypoints observed during a specific scan, including the scan-to-project mapping in `targetEntrypointId`. |
| **getScanEntrypoint** | read | `projectId`, `scanId`, `entrypointId` | Get detailed request/response data for a scan entrypoint. |
| **listDiscoveryEntrypoints** | read | `projectId`, `discoveryId` | List entrypoints observed during a specific discovery, including the discovery-to-project mapping in `targetEntrypointId`. |
| **getDiscoveryEntrypoint** | read | `projectId`, `discoveryId`, `entrypointId` | Get detailed request/response data for a discovery entrypoint. |

> **Which entrypoint ID goes where.** `listScanEntrypoints` and `listDiscoveryEntrypoints` return two IDs
> per row. Their `id` is scoped to that scan or discovery and only works with `getScanEntrypoint` /
> `getDiscoveryEntrypoint`. The project-level ID that `runScan` and `getEntrypoint` expect is
> `targetEntrypointId`. `listEntrypoints.id` is already project-level.

### Security Scanning

| Tool | Kind | Required | Description |
| ---- | ---- | -------- | ----------- |
| **runScan** | destructive | `projectId`, `name` | Start a security scan. Target either specific entrypoints via `entrypointIds` **or** every entrypoint matching `entrypointStatuses` — not both. Configure tests via `tests` (tag identifiers from `listTests`) **or** `templateId` — again not both. For private/local targets, pass a connected repeater via `repeaters` (array, not `repeaterId`). |
| **getScanStatus** | read | `projectId`, `scanId` | Get the current status of a scan run. |
| **stopScan** | destructive | `projectId`, `scanId` | Stop a running scan. Only succeeds when the scan is in a stoppable state. |
| **listScans** | read | `projectId` | List scan history for a project. View past scan results or check the status of multiple ongoing scans. |
| **listTests** | read | — | List all available security tests (e.g., SQL injection, XSS, CSRF). The `tag` of each result is what `runScan` expects in `tests`. |
| **getScanLogs** | read | `projectId`, `scanId` | Get engine logs for a scan, with severity, search, and cursor filters. |
| **getScanWarnings** | read | `projectId`, `scanId` | Get scan errors and warnings, with mitigation details when available. |

### Vulnerability Management

| Tool | Kind | Required | Description |
| ---- | ---- | -------- | ----------- |
| **listVulnerabilities** | read | `projectId` | List security vulnerabilities across all scans in a project. Filter by severity (`low`, `medium`, `high`, `critical`), status (`new`, `recurring`, `resolved`, `ignored`), entrypoint, or certainty. |
| **listScanVulnerabilities** | read | `projectId`, `scanId` | List vulnerabilities found during a specific scan. Adds filters for CVE, host, method, labels, type, and SLA. |
| **getScanVulnerability** | read | `projectId`, `scanId`, `vulnerabilityId` | Get full detail for one finding. Set `includeEvidence: true` for the raw HTTP request/response. |

> **Getting to finding details.** `listVulnerabilities` is a project-wide overview and carries no scan
> context, and there is no project-level detail tool. To read a full finding you need a `scanId`, so go
> `listScans` → `listScanVulnerabilities` → `getScanVulnerability`.

### Authentication Configuration

| Tool | Kind | Required | Description |
| ---- | ---- | -------- | ----------- |
| **listAuths** | read | `projectId` | List authentication configurations for a project. Use before scanning protected endpoints that require authentication. |
| **getAuth** | read | `authObjectId` | Get detailed information about a specific authentication configuration. |
| **addAuth** | write | `projectId`, `name`, `type`, `config`, `test` | Create a new authentication configuration. Supports static headers, OAuth 2.0/OIDC, multi-step HTTP flows, NTLM, browser-based login, and recorded browser flows. |
| **editAuth** | write | `projectId`, `authObjectId`, `name`, `type`, `config`, `test` | Update an existing authentication configuration. |
| **testAuth** | write | — | Run an authentication test and get an explicit verdict plus per-step evidence. Pass exactly one of `authObjectId` (saved) or `authObject` (unsaved). Treat `verified: false`, or any `tests[]` entry with `failed: true`, as auth not verified. |
| **deleteAuth** | destructive | `authObjectId` | Delete an authentication configuration. Cannot be undone. |

### Private/Local Target Access

| Tool | Kind | Required | Description |
| ---- | ---- | -------- | ----------- |
| **createRepeater** | write | `projectId`, `name` | Create a repeater for accessing private/local targets. The response includes the arguments for starting it with the Bright CLI. |
| **listRepeaters** | read | — | List repeaters, their connection `status`, and the projects each one serves. |
| **deleteRepeater** | destructive | `repeaterId` | Delete a repeater. Cannot be undone. |

> **`active` is not `status`.** `active` is an administrative flag and is true even for repeaters that
> nothing is connected to. Only a repeater whose `status` is `connected` can serve a scan or discovery.
> A freshly created repeater stays `disconnected` until the Bright CLI is actually running.

---

## Usage Examples

### Scan a Public Application

> "Scan https://my-app.example.com for security vulnerabilities"

The assistant will:
1. List your projects to find the appropriate one
2. Get all discovered entrypoints for the project
3. Run a security scan against those entrypoints
4. Monitor the scan status and report findings

### Discover Endpoints from an OpenAPI Spec

> "Discover API endpoints from the OpenAPI spec at https://my-app.example.com/openapi.json"

The assistant will:
1. Upload the OpenAPI definition file
2. Run file-based discovery
3. Monitor the discovery status

### Scan a Local/Private Application

> "Scan my local application at http://localhost:3000"

The assistant will:
1. Check if Bright CLI is installed for repeater connectivity
2. List your projects to find the appropriate one
3. Create a repeater if needed
4. Run a security scan through the repeater
5. Monitor the scan status and report findings

### Check for Critical Vulnerabilities

> "Show me all critical and high severity issues in my project"

The assistant will:
1. List your projects
2. Query `listVulnerabilities` filtered by `critical` and `high` severity
3. Drill into the ones that matter via `listScanVulnerabilities` and `getScanVulnerability`

### Scan with Authentication

> "Scan my API that requires Bearer token authentication"

The assistant will:
1. Create or find an existing auth configuration
2. Set up the proper headers/token flow
3. Run the scan with authentication applied

See the [`examples/`](./examples/) directory for more detailed workflow examples.

---

## How It Works

```
┌─────────────────────┐         ┌──────────────────────┐
│   AI Assistant       │  MCP    │   Bright Cloud       │
│   (VS Code, Cursor,  │◄──────►│   (app.brightsec.com)│
│    Windsurf, etc.)   │  SSE    │                      │
└─────────────────────┘         └──────────┬───────────┘
                                           │
                                           │ Scans
                                           ▼
                                ┌──────────────────────┐
                                │   Your Application   │
                                │   (public or via      │
                                │    repeater)          │
                                └──────────────────────┘
```

1. **Your AI assistant** connects to Bright's MCP endpoint over SSE/HTTP.
2. **Bright's cloud platform** receives tool calls and orchestrates security operations.
3. **Scans run against your application** — either directly (public targets) or through a **Repeater** (private/local targets).

---

## Repeaters (Private/Local Targets)

To scan applications that aren't publicly accessible, Bright uses **Repeaters** — lightweight agents that route scan traffic from Bright's cloud through your local network.

1. Create a repeater via the MCP tool (`createRepeater`)
2. Start the repeater using the Bright CLI:
   ```bash
   bright-cli repeater \
     --id <REPEATER_ID> \
     --hostname app.brightsec.com \
     --token <YOUR_API_KEY>
   ```
3. Reference the repeater when running scans or discoveries

> See the [Bright CLI Installation Guide](https://docs.brightsec.com/docs/cli-installation-guide) for setup instructions.

---

## Resources

- [Bright Documentation](https://docs.brightsec.com/)
- [Bright MCP Tools Reference](https://docs.brightsec.com/docs/bright-mcp-tools)
- [VS Code Configuration Guide](https://docs.brightsec.com/docs/configure-in-vscode)
- [Augment Code Configuration Guide](https://docs.brightsec.com/docs/configure-bright-mcp-in-augment-code)
- [API Key Scopes](https://docs.brightsec.com/docs/personal-api-key-scopes)
- [Bright CLI Installation](https://docs.brightsec.com/docs/cli-installation-guide)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)

---

## License

This repository contains configuration examples and documentation for Bright's MCP integration. Bright's security scanning platform is a commercial SaaS product — visit [brightsec.com](https://brightsec.com) for more information.
