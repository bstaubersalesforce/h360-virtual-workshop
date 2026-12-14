# Build Headless on Salesforce: Technical Workshop

Set up your laptop and org, pick a small build, and connect your product to AI agents over MCP.

This repo holds the setup guide, a build worksheet, a troubleshooting page and a Claude Code skill for the **Build Headless on Salesforce** technical workshop, a cohort-based series for ISV partners. (The repo name keeps the working title, h360.) The series covers Why Headless, and Where to Start; MCP In and Out, Connecting Agents to Your App; and Show What You Built, Then Extend.

> **Status: early draft.** Content is sparse on purpose and will grow with the series. Items marked `TODO` in the source are still being confirmed.

## What you will build

A small, working connection between your product and an agent, in one of two directions:

| Direction | What it is | A small build could be |
|---|---|---|
| **MCP In** | An outside service, such as your own MCP server, that Agentforce agents use as tools. | An Agentforce agent calls one tool on your MCP server and uses the answer. |
| **MCP Out** | MCP hosted on Salesforce, which external agents such as Claude use to work with Salesforce data. | Claude reads one object in your org through the Salesforce-hosted Headless 360 MCP server. |

## The picture

![Where people and agents meet your product](docs/images/architecture.png)

Outbound (blue): your product shows up wherever agents and people work. Inbound (dashed): your capabilities become data and tools that agents can use.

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
* A Salesforce org where you can turn on Agentforce, such as a Partner Developer Edition org (default), a free Developer Edition with Agentforce, or, for advanced users, a scratch org. See the [setup guide](docs/setup.md).

## Contributing and support

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Please do not post secrets, tokens or Consumer Secrets in issues.

## License

See [LICENSE.txt](LICENSE.txt).
