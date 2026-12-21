# EveryInfra Router — Choose the right infrastructure API for an agent task

<!-- rq223-banner -->
<p align="center"><img alt="EveryInfra Router — Choose the right infrastructure API for an agent task" src="assets/banner-en.jpg" width="100%"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="A request to collect Amazon reviews and label the complaints is routed to EveryData and then EveryAI; the plan marks the paid step that needs a budget first." src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=everyinfra&config=eyJ1cmwiOiJodHRwczovL2FwaS5ldmVyeWluZnJhLmNvbS9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgPEFQSSBLZXk%2BIn19"><img src="https://img.shields.io/badge/Install_in_Cursor-2F363D?style=for-the-badge&logo=cursor&logoColor=white" alt="Install in Cursor"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=everyinfra&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.everyinfra.com%2Fmcp%22%2C%22headers%22%3A%7B%22Authorization%22%3A%22Bearer%20%3CAPI%20Key%3E%22%7D%7D"><img src="https://img.shields.io/badge/Install_in_VS_Code-0065A9?style=for-the-badge&logo=githubcopilot&logoColor=white" alt="Install in VS Code"></a>
  <a href="https://github.com/everyinfra/everyinfra-agent-plugins#claude-code"><img src="https://img.shields.io/badge/Claude_Code-one_command-B4532A?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code: one command"></a>
  <a href="https://github.com/everyinfra/everyinfra-agent-plugins#codex"><img src="https://img.shields.io/badge/Codex-one_command-2F363D?style=for-the-badge" alt="Codex: one command"></a>
</p>

<p align="center">
  <a href="https://github.com/everyinfra/everyinfra-agent-plugins/stargazers"><img src="https://img.shields.io/github/stars/everyinfra/everyinfra-agent-plugins?style=social" alt="GitHub stars of everyinfra-agent-plugins"></a>
</p>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a></p>

> [!TIP]
> **This repository holds one skill: EveryInfra Router.** The complete EveryInfra plugin (10 skills, the remote MCP server at `https://api.everyinfra.com/mcp`, and setup for Claude Code, Codex, Cursor and VS Code) lives in **[everyinfra/everyinfra-agent-plugins](https://github.com/everyinfra/everyinfra-agent-plugins)**. The buttons above connect the MCP server; the per-host plugin installs are in the main repo.

[Setup](docs/setup.md) · [Workflow](docs/workflow.md) · [Prompts](examples/prompts.md) · [Capability reference](docs/reference.md) · [API documentation](https://api.everyinfra.com/docs)

> **Update (2026-10-09):** the two data cleanup tools have been retired. To clean, classify,
> extract or summarize the data you collect, use the [AI API](https://everyinfra.com/en/market/ai?utm_source=github&utm_medium=readme&utm_campaign=everyinfra-router-plugin&utm_content=intro):
> OpenAI-compatible `POST /api/v1/chat/completions`, also available as the MCP tool
> `everyinfra_chat`. It is free for accounts that have topped up, with per-minute limits that follow
> cumulative top-ups.

EveryInfra Router is a standalone agent skill for selecting the right EveryInfra infrastructure API. It maps a requested outcome to structured data, web search, AI, email or proxy workflows, then checks the applicable MCP or REST contract before execution.

An agent request such as “collect public information and notify my team” is not one API operation. It mixes data access, research and an external message. EveryInfra Router separates these decisions, selects the relevant product contract and identifies the point where a paid call or an outgoing action needs approval.

Use this skill when you know the outcome but not the product to call. It is a dispatch guide, not a replacement for a data source, an email transport or a proxy client.

## What you can do

- Distinguish a structured platform-data request from a current-web search.
- Plan a multi-product workflow without treating permission to research as permission to send.
- Explain which part of a request is blocked by a missing capability, scope or configuration.

## Quick start

This is a standalone, one-skill **MCP and REST routing** package, not a new API service. It requires a compatible agent host and the configured access described in [setup](docs/setup.md). Local package validation does not establish live API availability.

Install the source repository in Codex after reviewing its contents. These commands add a GitHub-backed repository catalog, not an official marketplace endorsement:

```bash
codex plugin marketplace add everyinfra/everyinfra-router-plugin
codex plugin add everyinfra-router@everyinfra-router-plugin
```

For a local checkout, replace the first command's source with `.`. [Setup](docs/setup.md) also covers Claude Code and the separate service connection.

Configure access once, then ask:

> I need public data about a set of businesses. Decide whether this is an EveryData or EverySearch task; inspect capabilities before proposing calls.

This initial prompt is scoped to inspection or preparation. Review any paid operation or external side effect before proceeding. Claude Code instructions and Cursor packaging boundaries are in [setup](docs/setup.md).

## How the workflow works

1. Describe the requested result, destination and permitted side effects.
2. Map each operation to a product: EveryData for structured public data, EverySearch for web retrieval, EveryAI for text processing, EveryMail for email, or EveryProxy for traffic.
3. Use live MCP discovery for the four MCP-enabled products; inspect the free REST catalog for the other three.
4. Present the smallest execution plan, with required parameters and separate approval points.
5. Execute only authorized operations and report results, billing evidence and unfinished external actions separately.

### What a useful result contains

A routing decision with one product per operation, the discovery step, required inputs, side effects and any blocked prerequisite. A plan is not proof that the later operations have succeeded.

## When to use this skill

Choose Router to decide which product fits. Choose a product skill when the service is already known. Choose Research for an evidence-backed conclusion or Data Export for a bounded file-delivery workflow.

## Limits and safety

- Installing the router does not install the other nine skills or configure their services.
- A shared API key does not imply that every product scope is enabled.
- A product appearing in a catalog is not evidence that an account can complete a paid operation.

The package contains one skill and does not grant permissions or register a duplicate MCP connection. Never put credentials in prompts, checked-in files, screenshots or shared logs. Discovery, API execution, billing and a final external result are separate states. See [security](SECURITY.md).

## Frequently asked questions

### Does this run every product automatically?

No. It separates intent, discovery and execution. Sending a message, allocating a paid resource or delivering credentials still requires the relevant authority.

### Is a second plugin required?

The router instructions are self-contained. Executing a chosen service requires the corresponding configured MCP or REST access, not another repository checkout.

### What happens if an API scope is missing?

The skill reports the denied scope or configuration. It must not broaden permissions or substitute a different service silently.

### Where does text processing go?

Router sends cleaning, labeling, extraction and summaries to the AI API (`everyinfra_chat` /
`POST /api/v1/chat/completions`), free for accounts that have topped up with per-minute limits that
follow cumulative top-ups, and keeps paid data calls and outgoing actions behind
explicit approval.

## Validate and contribute

```bash
python3 scripts/validate.py
```

This offline check validates packaging, local documentation links, the single-skill boundary, metadata and fixtures. It does not send messages, allocate resources or verify a production account. [Contribution guidance](CONTRIBUTING.md) and [the release checklist](RELEASING.md) describe the remaining checks.

Source publication, tagged releases, official marketplace acceptance and live service verification are separate milestones. Maintained by [EveryInfra](https://everyinfra.com/en/mcp-server?ref=d1-repo-router-b1). Licensed under [Apache-2.0](LICENSE).

<!-- ecosystem-shelf -->
## Official EveryInfra Ecosystem (138 Platforms · 1,142 Structured APIs)

- **Cloud CLI** (no local Chrome/cookies): [`everyinfra/everyinfra-cli`](https://github.com/everyinfra/everyinfra-cli) (`npx @everyinfra/cli` · `uvx --from everyinfra-cli everyinfra`)
- **Dify Marketplace Official Plugin**: [EveryInfra on Dify Marketplace](https://marketplace.dify.ai/plugins/everyinfra/everyinfra)
- **n8n Verified Community Node**: [`n8n-nodes-everyinfra@0.2.3`](https://github.com/everyinfra/n8n-nodes-everyinfra)
- **Official Chrome Extension**: [EveryInfra on Chrome Web Store](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)
- **MCP Server & SDKs** (Node · Python · Go · Ruby · LangChain · CrewAI · LlamaIndex · Haystack · PydanticAI · OpenAI Agents · Vercel AI): [`everyinfra/everyinfra-agent-plugins`](https://github.com/everyinfra/everyinfra-agent-plugins)
- **Full API Docs & Console**: [everyinfra.com/en/docs](https://everyinfra.com/en/docs?ref=d1-repo-router-b1)
<!-- /ecosystem-shelf -->

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com](https://everyinfra.com/en/mcp-server?ref=d1-repo-router-b1)
<!-- /company-info -->
