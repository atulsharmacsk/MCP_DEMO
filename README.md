# Atlassian MCP Setup In VS Code

If you also want to replicate the custom QA agent setup used in this workspace, see `AGENT_SETUP.md`.

This workspace is configured to use the Atlassian Rovo MCP server from VS Code.

The setup added in this repo uses the current Atlassian endpoint:

`https://mcp.atlassian.com/v1/mcp`

`/v1/sse` is being retired after June 30, 2026, so this workspace uses `/v1/mcp`.

## What Is Included

- Workspace MCP config in `.vscode/mcp.json`
- Existing QA agent wiring in `.github/agents/TestingHelperAgent.agent.md`

The agent already allows Atlassian MCP tools through:

`com.atlassian/atlassian-mcp-server/*`

## Prerequisites

- VS Code with GitHub Copilot Chat enabled
- An Atlassian Cloud site with Jira and/or Confluence access
- Browser access for the OAuth sign-in flow
- If your org disables OAuth for this use case, an Atlassian API token or service account key enabled by your admin

## Workspace Configuration

This repo now includes `.vscode/mcp.json`:

```json
{
  "servers": {
    "atlassian-mcp-server": {
      "type": "http",
      "url": "https://mcp.atlassian.com/v1/mcp"
    }
  },
  "inputs": []
}
```

VS Code will detect this file as a workspace MCP configuration.

## Setup In VS Code

1. Open this workspace in VS Code.
2. Open the Command Palette.
3. Run `MCP: List Servers`.
4. Confirm that `atlassian-mcp-server` appears.
5. Start the server if it is not already running.
6. Accept the trust prompt when VS Code asks whether to trust the MCP server.
7. Complete the Atlassian browser sign-in and consent flow.

If you want to inspect or edit the config from VS Code, use:

- `MCP: Open Workspace Folder MCP Configuration`
- `MCP: List Servers`
- `MCP: Reset Trust`
- `MCP: Reset Cached Tools`

## Alternative Setup Paths

You can also configure the same server from the VS Code UI:

1. Run `MCP: Add Server`.
2. Choose `Http or Server-sent Events`.
3. Enter `https://mcp.atlassian.com/v1/mcp`.
4. Name it `atlassian-mcp-server`.

Or install the Atlassian MCP provider from the VS Code MCP directory.

## Authentication Notes

The simplest path in VS Code is OAuth using the HTTP endpoint above.

If your organization requires API-token-based auth, VS Code also supports headers in `mcp.json`. A typical example is:

```json
{
  "servers": {
    "atlassian-mcp-server": {
      "type": "http",
      "url": "https://mcp.atlassian.com/v1/mcp",
      "headers": {
        "Authorization": "Basic <base64(email:api_token)>"
      }
    }
  }
}
```

Do not commit real credentials into the repo. If you need header-based auth, prefer VS Code input variables or user-profile MCP config instead of storing secrets in a workspace file.

## How To Use It

Open Copilot Chat in VS Code and issue prompts that require Jira or Confluence access. Example prompts:

- `List the Jira projects I can browse.`
- `Show my Confluence spaces.`
- `Create a Jira bug in project DT titled \"MCP smoke test\".`
- `Summarize the Confluence page for space SD.`

For this repo specifically, the existing QA agent can use Atlassian MCP tools for Jira and Confluence workflows.

Example prompts for the current workspace:

- `Use TestinmgHelperAgent to create a QA test analysis for story DT-1.`
- `Use Atlassian MCP to list my Jira projects and Confluence spaces.`

## Verified In This Environment

I verified the MCP connection from this environment and confirmed:

- Atlassian user authentication is active
- Accessible site: `atulsharmademo.atlassian.net`
- Jira project available: `DT` (`Demo Test`)
- Confluence spaces available include `SD` (`Software Development`)

That means the server is reachable and usable for both Jira and Confluence operations from this setup.

## Troubleshooting

- If the server does not appear, run `MCP: Open Workspace Folder MCP Configuration` and confirm `.vscode/mcp.json` is present.
- If tools do not show up in chat, run `MCP: Reset Cached Tools`, then restart the server.
- If VS Code keeps asking for trust, run `MCP: Reset Trust` and approve the server again.
- If Atlassian auth fails, make sure your org allows Atlassian Rovo MCP access and that the domain and IP policies are not blocking you.
- If API-token auth fails, ask your Atlassian admin whether token-based MCP auth is enabled for your organization.

## References

- VS Code MCP servers documentation: https://code.visualstudio.com/docs/copilot/customization/mcp-servers
- VS Code MCP configuration reference: https://code.visualstudio.com/docs/copilot/reference/mcp-configuration
- Atlassian Rovo MCP getting started: https://support.atlassian.com/rovo/docs/getting-started-with-the-atlassian-remote-mcp-server/
- Atlassian IDE setup guide: https://support.atlassian.com/atlassian-rovo-mcp-server/docs/setting-up-ides/