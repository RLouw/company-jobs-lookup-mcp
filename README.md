# Company job lookup (ATS)

Remote MCP metadata for looking up a company's open jobs from Greenhouse, Lever, Ashby, Workable, or SmartRecruiters.

## Links

- [Apify Store listing](https://apify.com/attentive_sunshine_2r9/company-jobs-lookup)
- Remote MCP endpoint: `https://mcp.apify.com/?tools=attentive_sunshine_2r9/company-jobs-lookup`
- [Landing page for both MCP servers](https://company-data-mcp.vercel.app/)
- [Glama listing](https://glama.ai/mcp/connectors/io.github.RLouw/company-jobs-lookup)

## Authentication

The hosted Apify MCP server requires an Apify API token. Do not commit tokens or other secrets to this repository.

1. Create a token in the [Apify Console](https://console.apify.com/settings/integrations) under Settings → API & Integrations.
2. Send it as a Bearer token in the `Authorization` header when you connect to the remote endpoint.
3. The hosted MCP server also supports OAuth.

## Official MCP Registry

This repository holds the `server.json` metadata for `io.github.RLouw/company-jobs-lookup` (version 0.1.2) and a GitHub Actions workflow that publishes it to the [official MCP Registry](https://registry.modelcontextprotocol.io) with GitHub OIDC. No registry secrets are stored here.
