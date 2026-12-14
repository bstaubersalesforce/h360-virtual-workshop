# Small build worksheet

A one-page worksheet to fill in with your team (about 60 minutes) before the build window starts.

Builds are small by design. Teams that decide **what they will build** up front have the best chance of finishing something they can show.

## 1. Your team

* Company and product:
* Who is building (names and roles). At least one developer should be able to commit about 3 hours a week:
* Region:

## 2. Pick your direction

| Direction | What it is | A small build could be |
|---|---|---|
| **MCP In** | An outside service, such as your own MCP server, that Agentforce agents use as tools. | An Agentforce agent calls one tool on your MCP server and uses the answer, for example looking up the status of a record in your product. |
| **MCP Out** | MCP hosted on Salesforce, which external agents such as Claude use to work with Salesforce data. | Claude reads (and optionally updates) one object in your org through the Salesforce-hosted Headless 360 MCP server. |

**Our choice:** [ ] MCP In  [ ] MCP Out  [ ] Not sure yet

**Why this fits our product:**

## 3. The one thing it will do

Finish this sentence in one line:

> An agent will **[do what]** using **[which data or API]** so that **[who]** can **[benefit]**.

## 4. What it will use

* The data, API or MCP server it will connect to:
* Who owns access to it, and is it ready?
* Credentials or approvals needed before you start. **Do not paste secrets here.**

## 5. Done means

Pick the smallest version you can show live in 2 minutes.

- [ ] The agent or external tool is connected and responds.
- [ ] It completes one real task end to end.
- [ ] You can show it without extra setup.
- [ ] You know the next step toward a package and a listing.

## 6. Plan your build window

| When | What we will do | Who |
|---|---|---|
| Day 1 | Confirm direction, set up the connection | |
| Day 2 | Build the core | |
| Weekend or buffer | Finish and test | |
| Last day | Final fixes, record a 2-minute demo | |

## 7. Risks and where we need help

* What could block us (access, credentials, an org feature, time)?
* Who do we need help from?

## 8. Share your build

* Are we willing to show our build to the cohort? [ ] Yes  [ ] Maybe  [ ] Not yet
* One sentence on what we will show:

## What to send when you finish

1. A **2-minute recorded demo** of your build.
2. If you built MCP Out: your **External Client App ID** (a record ID that starts with `0xI`). Never share a Consumer Secret or token.
3. One line on **what was hard**, so we can improve this guide.
