# fasttrack

A public knowledge base of hands-on articles distilled from real engagements — patterns, integrations, and end-to-end walkthroughs that were verified in a working environment.

## What this repo is

- **Practitioner notes, not marketing.** Each article is a step-by-step walkthrough that was executed end-to-end at least once, with the caveats, prerequisites, and gotchas that actually mattered.
- **Vendor-agnostic and generic by default.** Content is written so that anyone with the same product entitlements can reproduce the result. No identifying details about the engagements that inspired an article are included.
- **Living documents.** Portal labels, licensing, and product behavior drift. Every article carries a "last verified" date; treat anything older than a few months as needing a re-check.

## What this repo is not

- Not official product documentation. Always defer to the vendor's current docs for authoritative behavior, pricing, and licensing.
- Not a support channel. Articles describe what worked in a specific lab configuration — your entitlements and tenant features may differ.

## Articles

| Article | Summary |
| --- | --- |
| [Salesforce ↔ Microsoft Cowork via federated MCP connector](articles/sfdc-cowork-mcp-connector/) | Connect a Salesforce org to Microsoft Cowork through a hosted MCP server and a Microsoft 365 federated connector, from OAuth setup to a working read-only pilot. |
| [Send Agent 365 agent traces to Application Insights](articles/agent-activity-sync/) | Use Agent activity sync to stream prompts, responses, tool calls and token counts from Agent 365 agents into your own Application Insights, including the five blockers that most often stop the setup. |

## Contributing

This is a personal knowledge base. If you spot an error or an out-of-date step, open an issue with the article path and what you observed.
