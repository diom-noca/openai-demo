# OpenAI: update a request status and download the record

The [OpenAI integration](https://noca.ai/integrations/openai/) connects Noca to OpenAI requests. This demo is a public page with three fictional requests. It does not sign in to a live OpenAI account.

## What the demo does

The list has three fictional requests for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  list[OpenAI request list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one status and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=openai-demo).

## The exact prompt

```text
Create a public page that shows a OpenAI request list. Prefill three fictional requests for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live OpenAI account. No login.
```

## How it works

The prompt asks for the request list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the OpenAI API. A real OpenAI connection can replace the records after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the request page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live OpenAI account?

No. It uses three fictional requests so the demo does not need a paid OpenAI account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated request record. A dialog with only Done is not enough for this demo.

### Can I run OpenAI actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real OpenAI connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a OpenAI token into this repo.

### Why is there no OpenAI API script?

A local script would not show the Noca OpenAI integration. The published page is the demo. A live account can replace the sample requests later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows OpenAI requests and statuses, using fictional data.

## Related Noca products

- [OpenAI Integration](https://noca.ai/integrations/openai/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
