# Troubleshooting

When a step fails, look here before re-reading the setup guide.

## Three things that cause most problems

### Copy and paste

* Copy **one command per code block.** Selecting across blocks can add a stray `/` or a line break.
* For any value you paste into Setup (a Consumer Key, a token): no leading or trailing space, no quotes, and no `Bearer` prefix. Use the source's **Copy button** rather than dragging to select.
* MCP endpoint addresses are exact. A trailing slash or an extra path segment is the classic failure.

### Use an incognito window for keys and secrets

Revealing a Consumer Key or Secret can loop on identity verification, fail with "insufficient privileges", or show an old MFA prompt, especially in trial orgs.

* **Fix:** open the org in an **incognito or private browser window** and reveal from there. A clean session usually works.
* Other options: complete the emailed verification code, or retry from a fresh `sf org open --target-org <alias>`.

### Mac and Windows differences

* The scripts are **bash.** PowerShell and CMD cannot run them. On Windows, use **Git Bash** or WSL2.
* Mac installs use Homebrew. Windows installs use the nodejs.org installer plus `npm install --global`.
* `curl` is included on macOS, Windows 10 and later, and in Git Bash.

## Setup problems

| What you see | Likely cause and fix |
|---|---|
| Agent will not deploy: "Not available for deploy" | Agentforce is not fully on yet. Turn it on in Setup, then **wait 1 to 2 minutes** before you deploy. |
| A permission set warning says assign failed on a re-run | The permission set is already assigned. This is harmless. |
| No fields or no tab for a custom object | The permission set is not assigned to **your** user. Assign it, then refresh. |
| `sf` or `claude` is "not found" after install | Close and reopen the terminal. On Windows, use Git Bash. Check `node --version` first. |
| A plugin will not install | `marketplace add` uses the GitHub repo path, but `install` uses `plugin@marketplace-name` (the marketplace name, not the repo). |

## MCP problems

| What you see | Likely cause and fix |
|---|---|
| `redirect_uri_mismatch` | A callback address is missing. Register **both** callback URLs, one per line, with no trailing slash. <!-- TODO(confirm): exact callback addresses for the current release. --> |
| Claude shows no Salesforce server in `/mcp` | Claude Code was launched from the wrong folder. The servers are project-scoped, so change into the project folder and relaunch. |
| `INVALID_JWT_FORMAT` or `INVALID_AUTH_HEADER` | The External Client App is missing the option to issue JWT-based access tokens for named users. Turn it on and sign in again. |
| `invalid_client_id` | The app has not propagated yet. Wait a few minutes and retry the same steps. |
| "does not support dynamic client registration" | Pass the Consumer Key as a static client ID when you add the server. Salesforce-hosted MCP does not support dynamic registration. |
| Connection breaks after adding a scope | Use only the MCP API scope plus refresh token or offline access. Remove extra scopes. |
| Empty server list from `sf agent mcp list` | By design. It lists only externally registered servers, not the Salesforce-hosted one. |

<!-- TODO: add MCP In problems (registering a partner MCP server with Agentforce) once the guided path is finished. -->

## Still stuck?

Open an issue or post in the program channel with: your computer (Mac or Windows), the exact command you ran, and the error text. **Do not paste secrets or tokens.**
