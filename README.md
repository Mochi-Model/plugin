# Mochi Model for AI assistants

[Mochi Model](https://mochimodel.com) is the most powerful free financial planning tool: driver-based monthly models of any business, with real formulas, Scenarios, a dashboard and all three financial statements.

This repository connects AI assistants to Mochi. It holds the Mochi Model MCP connector, the `mochi-model` Agent Skill, and a Claude plugin that bundles both.

## What an assistant can do with it

Ask your assistant to model a business, and it builds the model in Mochi for you:

- "Build a 3-year financial model for my coffee shop: 2 locations, $6 average ticket, 400 customers a day."
- "When does my startup run out of cash if we hire two engineers in March?"
- "Add a slow-season Scenario to my bakery model and compare cash at the end of next year."

The assistant starts a Model (or opens one of yours), builds it from drivers such as orders, prices, churn and hires, reads the cash flow statement, income statement and balance sheet, and tells you what they show. Everything it builds is a normal Mochi Model you can open, change and share at [mochimodel.com](https://mochimodel.com). Every change is saved as a version you can restore.

## Connect

| Where | How |
| --- | --- |
| Claude (claude.ai, desktop, mobile) | Settings > Connectors > Add custom connector, URL `https://mochimodel.com/mcp/account`. Sign in to Mochi (or create a free account) and click Allow. |
| Claude Code | `/plugin marketplace add Mochi-Model/plugin`, then `/plugin install mochi-model@mochi-model`. Or `claude mcp add --transport http mochi-model https://mochimodel.com/mcp/account`. |
| ChatGPT and other MCP clients | Add a remote MCP server with the URL `https://mochimodel.com/mcp/account` (Streamable HTTP, OAuth). |
| Agents with no account | `https://mochimodel.com/mcp` needs no sign-in. `start_model` returns a claim link; the person opens it, signs in for free, and the Model becomes theirs. Unclaimed Models are deleted after 30 days. |
| Plain HTTP | The same tools at `POST https://mochimodel.com/api/v1/tools/<tool>`. See the [OpenAPI description](https://mochimodel.com/openapi.json). |

To disconnect an app, open Mochi's Settings > Account > Connected AI apps and click Disconnect.

## Tools

| Tool | What it does | Changes anything? |
| --- | --- | --- |
| `start_model` | Starts a new Model (in your account when signed in; otherwise an unclaimed one with a claim link). | Creates a Model |
| `list_models` | Lists your Models (signed in only). | No |
| `get_guide` | How Mochi Models work, the formula language and every change type. | No |
| `read_model` | The whole Model as an outline with sample values and any problems. | No |
| `inspect` | One Metric in detail, and why a month has the value it has. | No |
| `try_changes` | Runs a batch of changes on a copy and reports the result, without saving. | No |
| `apply_changes` | Applies a batch of changes, saved as a version you can restore. | Yes |
| `update_notes` | Rewrites the Model's notes about the business. | Yes |
| `read_outputs` | Cash flow statement, income statement and balance sheet by year or month, plus cash runway. | No |
| `get_claim_link` | The link that hands an unclaimed Model to its person, or the Model's address. | No |

The tools never use AI on Mochi's side: your assistant does the thinking, so building with it is free on every Mochi plan. Mochi's own AI Composer is a separate, paid feature in the app.

## Limits

- Free plans include 1 Model per Organization; Mega Mochi includes 3. Claiming or starting a Model beyond that asks you to upgrade.
- Up to 120 tool calls a minute per Model or account.

## Privacy and support

- Privacy policy: https://mochimodel.com/privacy
- Terms of use: https://mochimodel.com/terms
- Support: https://mochimodel.com/contact

Mochi only receives what your assistant sends it through these tools, never your conversation with the assistant.

## License

The skill and the files in this repository are MIT licensed. Mochi Model itself is a hosted service of Mochi Model LLC.
