# Configuration Examples

This directory contains ready-to-use MCP configuration files for various IDEs and tools.

## Files

| File | IDE / Tool | Notes |
| ---- | ---------- | ----- |
| [`vscode-mcp.json`](./vscode-mcp.json) | VS Code (GitHub Copilot) | Uses `${input:apiKey}` for secure prompt-based key entry |
| [`cursor-mcp.json`](./cursor-mcp.json) | Cursor | Place at `.cursor/mcp.json` in your project or user config |
| [`windsurf-mcp_config.json`](./windsurf-mcp_config.json) | Windsurf | Place at `~/.codeium/windsurf/mcp_config.json` |

## Usage

1. Copy the appropriate file for your IDE.
2. Replace `YOUR_API_KEY` with your actual Bright API key (or use the built-in prompt mechanism for VS Code).
3. If your organization uses a dedicated Bright cluster, replace `app.brightsec.com` with your cluster hostname.

## Augment Code

Augment Code uses a GUI-based configuration — no JSON file is needed. See the [Augment Code setup guide](https://docs.brightsec.com/docs/configure-bright-mcp-in-augment-code) for step-by-step instructions.

## Workflow Examples

Once connected, try these prompts with your AI assistant:

### Basic Security Scan
```
Scan https://my-app.example.com for security vulnerabilities
```

### OpenAPI-Based Discovery
```
Discover API endpoints from the OpenAPI spec at https://my-app.example.com/openapi.json
```

### Local Application Scan (via Repeater)
```
Scan my local application at http://localhost:3000
```

### Targeted Vulnerability Check
```
Show me all critical and high severity issues in my project
```

### Authenticated API Scan
```
Scan my API at https://api.example.com that requires a Bearer token for authentication
```

### Re-scan Changed Endpoints
```
Run a scan against all changed and new entrypoints in my project
```
