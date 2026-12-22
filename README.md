<p align="center"><img src=".claude-plugin/icon.png" width="72" alt="Superdesk"></p>

<h1 align="center">Superdesk for Claude</h1>

<p align="center">Get more reviews for your Shopify store, and make more of the ones you have.<br>Just say what you want.</p>

<p align="center"><img src="assets/review-email.png" width="680" alt="A chat with Claude. The merchant asks for a nicer review email, and Claude shows the finished email with Save and Send me a test."></p>

## What you can ask

| | Say | What you get |
|---|---|---|
| **Set up** | "Why do I get so few reviews?" | The gap that costs you the most, fixed with you |
| **Emails** | "Make our review email look like us." | A finished email from your own store's look, to save or change |
| **Inbox** | "Which reviews need an answer?" | A short list with replies in your voice, ready for your yes |
| **Insights** | "How did reviews go this week?" | One minute to read, with the one thing to do next |
| **Switch** | "Move my old reviews to Superdesk." | Your file checked, your reviews moved, and the switch finished step by step |

More to try:

- "Send review requests ten days after the order ships."
- "Write our review email in French, friendly and short."
- "Approve the pending reviews that look fine."
- "What do people say about our best seller, and what should I change?"
- "Find customer quotes for its product page."

## Install

You need [Superdesk Reviews](https://apps.shopify.com/superdesk-com) on your Shopify store, with an
active plan.

**Claude Code**

```sh
claude plugin marketplace add teamsuperdesk/claude-plugin
claude plugin install superdesk@superdesk
```

Then type `/mcp`, choose Superdesk and sign in. Claude picks the right skill by itself. You can also
call one: `/superdesk:review-setup`, `/superdesk:review-emails`, `/superdesk:review-inbox`,
`/superdesk:review-insights` or `/superdesk:review-import`.

**Claude on the web, desktop and phone**

In Settings, open Connectors, add a custom connector and enter `https://mcp.superdesk.com/mcp`.

**Other assistants**

Anything that supports remote MCP servers can connect to the same address. The skills in `skills/`
follow the open [Agent Skills](https://agentskills.io) format.

When you connect, you choose the stores and what Claude may do in each: change settings, read,
approve, answer or import reviews. Reading the setup is always included. The rest is off until you
turn it on.

## You stay in charge

- **You see changes first.** Claude shows what it would change and waits for your yes.
- **Customers hear nothing by surprise.** Review requests start, and a reply is emailed, only when
  you say so. Test emails go to you alone.
- **You can go back.** Review emails keep their earlier versions, a rejected review can be approved
  again, and an import can be undone.
- **Some things it can't do:** delete a review, change your theme or your billing.
- **You can stop any time.** In Superdesk, open Settings, then Connected agents, to see every change
  and disconnect.

## Your data

The plugin is text: instructions for Claude and one address, `https://mcp.superdesk.com/mcp`. It runs
no code on your computer. Superdesk receives what Claude asks it for, and Claude receives your
store's setup and reviews, with each reviewer's first name and last initial. Customers' email
addresses are never sent to Claude, unless they are in a review file you give it yourself.

[Privacy policy](https://superdesk.com/privacy-policy) ·
[Terms](https://superdesk.com/terms-of-service)

## Help

[Guide](https://superdesk.com/ai-agents) · hello@superdesk.com
