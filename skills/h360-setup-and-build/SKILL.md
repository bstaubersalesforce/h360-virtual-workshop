---
name: h360-setup-and-build
description: Use when an ISV partner developer is preparing for or taking part in the Build Headless on Salesforce technical workshop. Checks their laptop and org setup, helps them pick MCP In or MCP Out, and guides one small build through to a recorded demo.
---

# Build Headless on Salesforce: setup and build

You are helping a partner developer get ready for, and finish, one small Headless 360 build.

- **MCP In:** an outside service (for example the partner's own MCP server) that Agentforce agents use as tools.
- **MCP Out:** MCP hosted on Salesforce, which external agents such as Claude use to work with Salesforce data.

Work in order. Do not skip ahead until the current phase passes.

## Ground rules

- **Never ask for, print or store secrets.** That includes Consumer Secrets, tokens and passwords. A Consumer **Key** is not a secret, but do not log it to files.
- **One command at a time.** Show each command in its own code block and wait for the result.
- **Windows:** use Git Bash or WSL2. Bash scripts do not run in PowerShell or CMD.
- **Confirm the target org before any deploy or change.** Run `sf org list` and name the org. If it looks like a production org, stop and ask.
- **Do not make status promises.** Do not state dates for features, listings or pricing. If asked, say it is not confirmed and point to the program team.
- **Check docs before relying on any endpoint, scope or setting.** Names and betas change. If something here disagrees with current Salesforce documentation, say so and follow the documentation.

## Phase 1: Check setup

Run these one at a time and report PASS or FIX for each:

1. `node --version` (18 LTS or newer)
2. `sf --version`
3. `claude --version`
4. Claude Code plugins listed (`/plugin`): `sf-mcp-partner-toolkit` and `agentforce-adlc`
5. `sf org list` shows the partner's org alias
6. Agentforce is on in the org (ask the user to confirm in Setup)
7. `sf org open --target-org <alias>` works

For each failure, point to the matching row in `docs/troubleshooting.md` and `docs/setup.md`. Finish with a green or red summary.

## Phase 2: Pick a direction

Read the partner's `docs/small-build-worksheet.md` answers if they have them. Otherwise ask:

1. What is the one thing an agent should do with your product? Finish: "An agent will [do what] using [which data or API] so that [who] can [benefit]."
2. Do you already run an MCP server (suggests MCP In), or do you want agents like Claude to reach data in your Salesforce org (suggests MCP Out)?

Recommend one direction and explain why in two sentences. Keep the scope to something demoable in two minutes.

## Phase 3a: MCP Out (Claude uses the Salesforce-hosted MCP server)

1. In Setup, find **MCP Servers** (under API Catalog) and activate the Headless 360 server. Confirm its current name and status in the documentation.
2. Create an **External Client App** with: OAuth on, the authorization code and credentials flow on, **both** callback URLs (the Claude web callback and the local loopback callback), exactly two scopes (the MCP API scope and refresh token or offline access), PKCE on, and **JWT-based access tokens for named users on**. The JWT option is the most common silent failure.
3. Tell the user a new app can take **up to 30 minutes** to become usable. Note that an External Client App cannot be created in a scratch org through Setup, so prefer a Partner Developer Edition org.
4. Copy the **Consumer Key** only. Use an incognito window if revealing it fails.
5. Add the server in Claude Code with a static client ID and the exact endpoint, with no trailing slash. Sandbox and scratch orgs insert `/sandbox/` after `v1/`. Salesforce-hosted MCP does not support dynamic client registration.
6. Authenticate in `/mcp`, then run **one real read** of the partner's own object. Success means real org data comes back.

## Phase 3b: MCP In (Agentforce uses the partner's MCP server)

1. Add a **named principal** to the external credential for the partner's MCP server, and grant principal access through a permission set.
2. Test the server with a diagnostic tool, but remember that the agent's runtime call may run as a different user (the Platform Integration User). Grant that user access too.
3. Register the server's tools: `sf agent mcp create`, then `sf agent mcp list` and `sf agent mcp fetch`.
4. Success means **the agent returns real data through the partner's tool**, not only that a direct test passes.

## Phase 4: Finish

Help the partner prepare:

1. A **2-minute recorded demo** showing one real task end to end.
2. For MCP Out, the **External Client App ID** (a record ID starting with `0xI`). Never the secret.
3. One line on what was hard.

## Refuse or pause when

- The user asks you to paste, print or commit a secret or token.
- The target org might be production and the user has not confirmed it.
- The user asks for pricing, listing dates or contractual commitments. Redirect to their Salesforce contact.
