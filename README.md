# Headless 360 Virtual Workshop

Set up your laptop and org, pick a small build, and connect your product to AI agents over MCP.

This repo holds the setup guide, a build worksheet, a troubleshooting page and a Claude Code skill for the **Headless 360 Virtual Workshop**, a cohort-based series for ISV partners.

> **Status: early draft.** Content is sparse on purpose and will grow with the series. Items marked `TODO` in the source are still being confirmed.

## What you will build

A small, working connection between your product and an agent, in one of two directions:

| Direction | What it is | A small build could be |
|---|---|---|
| **MCP In** | An outside service, such as your own MCP server, that Agentforce agents use as tools. | An Agentforce agent calls one tool on your MCP server and uses the answer. |
| **MCP Out** | MCP hosted on Salesforce, which external agents such as Claude use to work with Salesforce data. | Claude reads one object in your org through the Salesforce-hosted Headless 360 MCP server. |

## Start here

1. [Setup guide](docs/setup.md): install the tools, get an org ready, check you are ready.
2. [Small build worksheet](docs/small-build-worksheet.md): pick one build and plan it with your team.
3. [Troubleshooting](docs/troubleshooting.md): fixes for the problems people hit most.
4. [Setup-and-build skill](skills/h360-setup-and-build/SKILL.md): a Claude Code skill that checks your setup and walks you through the build.

## Repo layout

```
docs/                          setup guide, worksheet, troubleshooting
skills/h360-setup-and-build/   Claude Code skill (SKILL.md)
```

## Requirements

* A Mac or a Windows PC. On Windows, use **Git Bash** (or WSL2). The commands in these docs are bash.
* Node.js 18 LTS or newer, the Salesforce CLI (`sf`) and Claude Code.
* A Salesforce org where you can turn on Agentforce, such as a Partner Developer Edition org or a scratch org from your Dev Hub.

## Contributing and support

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Please do not post secrets, tokens or Consumer Secrets in issues.

## License

See [LICENSE.txt](LICENSE.txt).
