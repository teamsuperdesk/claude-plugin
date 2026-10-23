# Superdesk for Claude

Set up and run [Superdesk](https://superdesk.com) product reviews for your Shopify stores with
Claude. This plugin adds the Superdesk MCP server (`https://mcp.superdesk.com/mcp`) and a skill
that guides Claude through setting up a store.

## Install

### Claude Code

```sh
claude plugin marketplace add teamsuperdesk/claude-plugin
claude plugin install superdesk@superdesk
```

The first time Claude uses a Superdesk tool, your browser opens Superdesk's Allow screen. Pick
your stores and what Claude may do. Then ask, for example, "Set up Superdesk reviews for my store."
The server's `set_up_store` prompt starts the same guided setup.

### Claude.ai and Claude Desktop

Add Superdesk as a custom connector with the URL `https://mcp.superdesk.com/mcp`.

### Other agents

Any MCP client can connect to `https://mcp.superdesk.com/mcp` (Streamable HTTP, OAuth). The skill
in `skills/superdesk-reviews` follows the Agent Skills format.

## What Claude can do

- Read and change the review setup: logo, language, review request emails and workflow, form,
  widgets, notifications, review reward.
- Copy a setup from one store to another.
- Import reviews from Judge.me, Loox, Okendo, Junip, Stamped, Fera or Shopify Product Reviews.
- Search, approve, reject, feature and reply to reviews.

Every change is shown first and saved only when you agree. Claude can't change your theme, billing
or anything outside Superdesk, and can't email anyone except you (test emails) and, when you ask, a
reviewer it replies to. Disconnect any time in Superdesk under Settings, Connected agents.

Privacy: https://superdesk.com/privacy-policy · Questions: hello@superdesk.com
