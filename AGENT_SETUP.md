# VS Code Agent Setup For This Workspace

This guide documents how to set up the custom Copilot agent workflow in VS Code the same way this workspace is organized.

It covers:

- A custom QA agent in `.github/agents`
- Reusable workflow instructions in `.github/instructions`
- A local skill in `.claude/skills`
- Optional Atlassian MCP access for Jira and Confluence

## Prerequisites

- VS Code
- GitHub Copilot and Copilot Chat enabled in VS Code
- A workspace folder opened in VS Code
- Optional: Atlassian access if you want Jira and Confluence tools available from chat

## Folder Layout

Create the same structure used in this repo:

```text
.github/
  agents/
    TestingHelperAgent.agent.md
  instructions/
    defect-logging.instructions.md
    test-analysis.instructions.md
    test-case-creation.instructions.md
    test-execution.instructions.md
.claude/
  skills/
    playwright-cli/
      SKILL.md
```

## 1. Create The Custom Agent

Create `.github/agents/TestingHelperAgent.agent.md`.

This file defines the agent name, when it should be used, and which tools it can access.

Key fields used in this workspace:

- `name`: `TestingHelperAgent`
- `description`: explains that the agent handles guided QA workflows
- `argument-hint`: tells the user what to pass when invoking the agent
- `tools`: allows VS Code, search, edit, execution, and Atlassian MCP tools

Example structure:

```md
---
name: TestingHelperAgent
description: Use when running guided QA workflows, including test analysis, test case creation, test execution, and defect logging with step-by-step user confirmation.
argument-hint: The testing goal, project context, and any available Jira tickets or Confluence docs to start guided QA activities.
tools: ['vscode', 'execute', 'read', 'agent', 'edit', 'search', 'web', 'todo', "com.atlassian/atlassian-mcp-server/*"]
---

You are a QA Testing Assistant.
```

After the frontmatter, add the agent behavior. In this workspace, the agent is responsible for routing requests into four phases:

- Test Analysis
- Test Case Creation
- Test Execution
- Defect Logging

## 2. Create Instruction Files For Each Workflow

Under `.github/instructions`, create one instruction file per workflow.

This workspace uses:

- `test-analysis.instructions.md`
- `test-case-creation.instructions.md`
- `test-execution.instructions.md`
- `defect-logging.instructions.md`

Each file starts with YAML frontmatter similar to:

```md
---
description: "Use when performing QA test analysis from Jira and Confluence for a story."
applyTo: "**/*"
---
```

What matters:

- `description` is the discovery trigger for Copilot
- `applyTo` controls when the instruction is loaded
- The body should define the exact workflow, required confirmations, and expected output format

In this repo, the instruction files enforce numbered-option workflows and prevent Jira actions from happening without explicit user confirmation.

## 3. Add A Local Skill When A Task Needs Specialized Guidance

This workspace includes one skill at `.claude/skills/playwright-cli/SKILL.md`.

Use a skill when you want Copilot to load specialized task guidance only when the task matches that description. In this case, the skill documents browser automation patterns for Playwright CLI usage.

The skill frontmatter looks like this:

```md
---
name: playwright-cli
description: Automates browser interactions for web testing, form filling, screenshots, and data extraction. Use when the user needs to navigate websites, interact with web pages, fill forms, take screenshots, test web applications, or extract information from web pages.
allowed-tools: Bash(playwright-cli:*)
---
```

Use this pattern when you want a focused workflow that should not always be loaded for every chat request.

## 4. Optional: Enable Atlassian MCP Tools

If you want the custom agent to access Jira and Confluence, configure an MCP server in VS Code and include the MCP tool pattern in the agent's `tools` list.

The agent in this workspace already allows:

```text
com.atlassian/atlassian-mcp-server/*
```

If you want to add the workspace MCP config, create `.vscode/mcp.json` like this:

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

Then in VS Code:

1. Open the workspace.
2. Run `MCP: List Servers`.
3. Start `atlassian-mcp-server` if needed.
4. Trust the server when prompted.
5. Complete the Atlassian sign-in flow.

The main MCP details for this repo are documented in `README.md`.

## 5. How To Use The Agent In Chat

Once the files are in place, open Copilot Chat in VS Code and ask for a QA workflow using the custom agent.

Example prompts:

- `Use TestingHelperAgent to create a QA test analysis for story DT-1.`
- `Use TestingHelperAgent to generate test cases from an approved analysis.`
- `Use TestingHelperAgent to plan a manual test execution run.`
- `Use TestingHelperAgent to log defects for failing tests.`

The instruction files in this repo are written so the agent should:

- present numbered options
- wait for user confirmation before Jira updates
- create structured QA outputs for each phase

## 6. Recommended Setup Order

If you want to recreate this from scratch, use this order:

1. Create the `.github/agents` and `.github/instructions` folders.
2. Add `TestingHelperAgent.agent.md`.
3. Add the four workflow instruction files.
4. Add `.claude/skills/playwright-cli/SKILL.md` if you want browser-automation guidance.
5. Add `.vscode/mcp.json` if you want Jira and Confluence integration.
6. Reopen the workspace or restart Copilot Chat.

## 7. Troubleshooting

- If the agent is not discovered, tighten and clarify the `description` field in the agent and instruction files.
- If instructions are ignored, verify the YAML frontmatter is valid and `applyTo` is correct.
- If MCP tools do not appear, check that the server is configured in VS Code and trusted.
- If Atlassian actions fail, verify authentication and confirm the agent still includes `com.atlassian/atlassian-mcp-server/*` in `tools`.
- If a skill does not load, confirm the skill folder contains `SKILL.md` and that its `name` matches the folder intent.

## Files Used In This Repo

- `.github/agents/TestingHelperAgent.agent.md`
- `.github/instructions/test-analysis.instructions.md`
- `.github/instructions/test-case-creation.instructions.md`
- `.github/instructions/test-execution.instructions.md`
- `.github/instructions/defect-logging.instructions.md`
- `.claude/skills/playwright-cli/SKILL.md`

That is the full setup pattern used here for the custom QA agent workflow in VS Code.