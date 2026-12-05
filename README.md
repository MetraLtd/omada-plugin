# Omada for Google Antigravity

Connect your [Omada](https://www.omada.ws) workspace to Google Antigravity across the Antigravity App, CLI, IDE extensions, and Remote Agents.

## Capabilities

- **Issues & Tickets**: Search, read, create, update, comment on, and organize tasks, stories, bugs, epics, and sub-issues by display ID (e.g., `STY-068`, `BUG-014`).
- **Documents & Knowledge**: Search and read workspace documents, specs, and notes.
- **Workspaces & Collaboration**: Scope queries to your default workspace or pass a `spaceCode` to work across spaces.

## Prerequisites

- An Omada account with API / MCP access enabled for your workspace.

## Authentication

Omada uses **OAuth 2.1** with open **RFC 7591 Dynamic Client Registration (DCR)** over Streamable HTTP (`https://www.omada.ws/api/mcp`).

1. Install and enable the **Omada** plugin in Antigravity.
2. When prompted, complete the OAuth sign-in flow in your browser and approve access.
3. No manual API keys or client IDs are required.

## Example Workflows

- *"List the open issues assigned to me in Omada"*
- *"Fetch `BUG-014` and summarize its comments and sub-issues"*
- *"Search Omada for recent documents related to authentication"*
- *"Create a new story in Omada under `EPC-011`"*

## Installation

Install directly from GitHub with the Antigravity CLI:

```bash
agy plugin install https://github.com/MetraLtd/omada-plugin
```

## Local Validation & Testing

Before submitting updates to the Antigravity Marketplace, validate and test locally with the Antigravity CLI:

```bash
agy plugin validate --strict ./clients/agy
agy plugin install ./clients/agy
agy plugin list
```
