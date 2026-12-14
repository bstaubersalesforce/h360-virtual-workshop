# Setup guide: get your laptop and org ready

Setup has three ordered parts:

1. [Install your tools](#part-1-install-your-tools) (about 30 minutes)
2. [Get your org ready](#part-2-get-your-org-ready) (about 20 minutes)
3. [Check that you are ready](#part-3-check-that-you-are-ready)

> **Do this before the first live session.** The build window is short, so there is no time to install tools after it starts. If something is blocked by IT policy, tell the program team early.

When a command fails, check [troubleshooting](./troubleshooting.md) first.

## Part 1: Install your tools

### Choose your terminal

| Your computer | Use | Note |
|---|---|---|
| Mac | Terminal or iTerm | Everything below works as written. |
| Windows | **Git Bash** (installed with Git for Windows). WSL2 (Ubuntu) also works. | The scripts are bash. PowerShell and CMD cannot run them. Use Git Bash for every command here. |

Copy **one command at a time** from each code block. Pasting across blocks can add a stray slash or line break that silently breaks a command.

If you do not have admin rights on your laptop, use the per-user installers or ask IT for the software-center version. Do not work around your company's policy.

### Mac

```bash
brew install node
```

```bash
npm install --global @salesforce/cli @anthropic-ai/claude-code
```

### Windows

1. Install **Node.js 18 LTS or newer** from [nodejs.org](https://nodejs.org).
2. Install **Git for Windows** from [git-scm.com](https://git-scm.com/download/win), then open **Git Bash**.
3. In Git Bash:

```bash
npm install --global @salesforce/cli @anthropic-ai/claude-code
```

### Verify (Mac and Windows)

Run these one at a time. Each should print a version number.

```bash
node --version
```

```bash
sf --version
```

```bash
claude --version
```

### Editor and AI coding assistant

* **Editor:** VS Code is recommended.
* **AI coding assistant:** Claude Code (installed above). <!-- TODO(confirm): Agentforce Vibes as supported alternative and which free option each partner type gets. -->
* **PEAK (Partner Ecosystem Agentic Kit):** a guided path for building with a coding assistant. Start at [sfdc.co/PEAK](https://sfdc.co/PEAK) or the [GitHub repo](https://github.com/forcedotcom/partner-ecosystem-agentic-kit). <!-- TODO(confirm): PEAK skills check, from the PEAK team. -->

### Add the Claude Code plugins

In Claude Code, run these one at a time:

```
/plugin marketplace add mvogelgesang/sf-mcp-partner-toolkit
```

```
/plugin install sf-mcp-partner-toolkit@mvogelgesang-plugins
```

Also add `agentforce-adlc` from the marketplace, then type `/plugin` to confirm both are listed.

**Name gotcha:** `marketplace add` takes the GitHub repo path. `install` takes `plugin@marketplace-name`, and the marketplace name is `mvogelgesang-plugins`, not the repo name. <!-- TODO(confirm): plugin and marketplace names are current before publishing. -->

## Part 2: Get your org ready

### Read first

These Salesforce docs cover the prerequisites. Skim them before you start:

* [Prepare Your Org for the Headless Toolkit App](https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_org_prep.htm&type=5)
* [Hosted MCP server setup overview](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/setup-overview.html)
* [Headless 360 MCP server](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/headless-360-mcp.html)

### Which org to use

| Option | When | Notes |
|---|---|---|
| **Partner Developer Edition (PDE)** (default) | You have a Partner Business Org (PBO). | Create it from the PBO through Environment Hub. This is where your product lives, so your build carries into packaging. |
| **Developer Edition with Agentforce** (fallback) | You have no PBO, or you are an AI-native partner. | Free. [Sign up here](https://www.salesforce.com/form/developer-signup/?d=pb). |
| **Scratch org** (advanced) | You already work in a Dev Hub and want a disposable org. | See the caveats below. Not the best choice for MCP Out. |

#### Scratch org notes

Salesforce supports Agentforce and hosted MCP in scratch orgs. A starting definition file:

```json
{
  "orgName": "h360-workshop",
  "edition": "Partner Developer",
  "features": ["Einstein1AIPlatform", "SalesforceHostedMCP"],
  "settings": {
    "einsteinGptSettings": { "enableEinsteinGptPlatform": true }
  }
}
```

Check the current [scratch org features reference](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-scratch-orgs-def-file-config-values.html) and [Agentforce in scratch orgs](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/pd-dev2gp-scratch-orgs-agentforce.html), because feature names change.

* An **External Client App cannot be created in a scratch org through Setup.** Create it in your Dev Hub org, add it to a package and install the package in the scratch org. This is why a PDE is easier for MCP Out.
* Data Cloud in a scratch org needs a Partner Community case. You do not need Data Cloud for this workshop.
* Sandbox and scratch orgs use a different MCP endpoint. See [troubleshooting](./troubleshooting.md).

### Turn on Agentforce

The agent will not deploy until Agentforce is on. Without it you get a cryptic "Not available for deploy" error.

1. In Setup, search for **Agentforce** and open **Agentforce / Einstein Setup**.
2. Turn **Agentforce** on.
3. **Wait 1 to 2 minutes.** Agent metadata appears in the org asynchronously, and deploying too early fails.

### Log in from the command line

```bash
sf org login web --alias myorg
```

Use an alias you will remember. Later commands use `--target-org myorg` (or your alias).

### Other features and permissions

* **MCP Out** needs the hosted MCP servers activated in Setup (search for MCP Servers under API Catalog), and rights to create an External Client App (a System Administrator profile is simplest). The Headless 360 server needs API version 67.0 or later.
* **Plan for a wait:** a new External Client App can take **up to 30 minutes** to become usable. Create it ahead of time, not during a live session.
* <!-- TODO(confirm): any further per-org permission or feature, and a check for each. -->

If your org shows "insufficient privileges" when you reveal a Consumer Key or Secret, open the org in an **incognito or private browser window** and try again. See [troubleshooting](./troubleshooting.md).

## Part 3: Check that you are ready

<!-- TODO: replace this manual list with a setup checker script (Windows and macOS) once built. -->

Run the checks, then tick every box:

- [ ] `node --version`, `sf --version` and `claude --version` all print a version.
- [ ] `sf org list` shows your org alias.
- [ ] Agentforce is on in your org.
- [ ] Both Claude Code plugins appear in `/plugin`.
- [ ] You can open your org from the command line: `sf org open --target-org myorg`.

When everything is ticked, fill in the [small build worksheet](./small-build-worksheet.md) with your team.

Prefer a guided check? The [setup-and-build skill](../skills/h360-setup-and-build/SKILL.md) can run these checks with you.
