[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Lead Scraper

`agent.vio` is a portable Viorant agent that finds leads from a plain request, scrapes them with Apify, and saves them in Notion. A request like restaurants in Pune or SaaS founders on LinkedIn is turned into a source, a location, and the fields to collect. It picks an Apify actor, scrapes, removes duplicates, and writes structured lead records to Notion, then reports what it saved.

It uses DeepSeek (`provider://deepseek/deepseek-reasoner`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment. The bundle's internal name is `apify-scrapper-agent`.

This guide shows how to prepare, validate, and deploy the bundle to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own DeepSeek key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- A [DeepSeek API key](https://platform.deepseek.com). This bundle uses `provider://deepseek/deepseek-reasoner`.
- A [Notion](https://www.notion.so) account that can create a database. This bundle declares the Notion MCP connector at `https://mcp.notion.com/mcp` with OAuth.
- An [Apify](https://apify.com) account. Actor runs are billed to your Apify account. See "Before you deploy": the Apify connector is not yet declared in this bundle.

This agent does not use `web_search`. You do not need a Tavily key. It has no memory, so it does not remember earlier runs; duplicate checks rely on what is already in the Notion database.

## Before you deploy

This copy of `agent.vio` needs the following changes before it can work end to end. Make them, then run the digest and validate steps in step 4.

1. **Declare the Apify connector.** The Apify skill (`apify-ultimate-scraper`) lists tools from a connector with the id `mcp-apify-com` (the Apify MCP server, `https://mcp.apify.com`), such as `search-actors`, `fetch-actor-details`, `call-actor`, `get-actor-run`, and `get-dataset-items`. The bundle's `manifest.requires` list only declares DeepSeek and Notion, so these Apify tools will not be available at runtime. Run `vio connectors apify` to get the exact connector URL, auth type, and tool names, add a matching `requires` entry, and keep the skill's `allowed-tools` line consistent with the names it prints.
2. **Give the lead request a way in.** The agent declares no inputs (`inputs: []`) and its user prompt is empty. Check the example request body that `vio deploy` prints. If it has no field for your plain-language request, add a required string input (for example `request`) to the agent artifact and reference it as `{request}` in the prompt's `user` text. Every `{name}` placeholder must be a declared input, or validation fails.
3. **Note on the Apify skill text.** The skill body was written for the Apify CLI (`apify login`, `APIFY_TOKEN`, `npm install -g apify-cli`) and refers to `references/` files that are not bundled. A deployed agent calls Apify through the connector tools, not a local CLI. You may want to trim those CLI steps so the agent does not try to run them.

## 1. Install the Viorant CLI

On macOS or Linux:

```bash
curl -fsSL https://dl.viorant.ai/cli/install.sh | sh
```

Open a new terminal and verify the installation:

```bash
vio --version
```

To update an existing installation:

```bash
vio update
```

Windows does not currently have an installer script. Follow the manual PowerShell steps in the [CLI installation guide](https://docs.viorant.ai/cli/install).

## 2. Sign in

Create a free account at [sentinel.viorant.ai](https://sentinel.viorant.ai), then connect the CLI:

```bash
vio login
vio status
```

`vio status` also shows whether your plan has room for another deployed agent.

## 3. Configure DeepSeek and connector credentials

This directory holds the agent bundle. To store credentials locally, run `vio init` in this folder. `vio init` leaves an existing `agent.vio` in place. Credentials belong in the git-ignored `.vio/` directory and are loaded automatically by `vio deploy` and `vio connect`.

Add the DeepSeek provider settings to `.vio/.env.provider`:

```dotenv
VIORANT_RUNNER_PROVIDER_KIND=deepseek
VIORANT_RUNNER_PROVIDER_MODEL=deepseek-reasoner
DEEPSEEK_API_KEY=replace-with-your-deepseek-api-key
```

The provider kind and model must match the bundle's `provider://deepseek/deepseek-reasoner` model reference. `DEEPSEEK_API_KEY` is the likely variable name. Confirm the exact name with `vio providers`, which reports each provider's key variable.

Notion uses OAuth and needs nothing in `.vio/.env.connectors`. If the Apify connector you add in "Before you deploy" uses an API key or its own OAuth app, `vio connect` names the variables it needs. Add them to `.vio/.env.connectors` yourself, with placeholders like:

```dotenv
# Only if vio connect asks for them. Use the exact names it prints.
APIFY_OAUTH_CLIENT_ID=replace-with-your-client-id
APIFY_OAUTH_CLIENT_SECRET=replace-with-your-client-secret
```

Edit these files yourself and do not paste their values into prompts, logs, or documentation. Do not add the DeepSeek key, an Apify token, or any connector secret to `agent.vio`, and do not commit the `.vio/` directory to source control.

This bundle does not use built-in `web_search`, so `.vio/.env.connectors` does not need `VIORANT_RUNNER_SEARCH_API_KEY`.

## 4. Validate the bundle

From this directory, run:

```bash
vio validate agent.vio
```

Validation is local and does not require sign-in or network access. Do not deploy until it exits successfully.

After the edits in "Before you deploy", the recorded artifact digests are stale. Repair and recheck them with:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

`vio deploy` repeats the same validation and will refuse an invalid bundle.

## 5. Deploy to Viorant Cloud

After validation succeeds:

```bash
vio deploy agent.vio \
  --target viorant_cloud
```

To give the deployment a custom name, use the subcommand-only `--name` option:

```bash
vio deploy agent.vio \
  --target viorant_cloud \
  --name "Lead Scraper"
```

Deploying creates an internet-reachable service, counts against your plan's agent limit, and securely sends the DeepSeek key to the deployment.

On success, the CLI prints:

- The deployment ID.
- The service URL.
- A run key.
- An example request body based on the agent's inputs.

Save the run key immediately. It is displayed once and is not written to disk by `vio`.

## Interactive-shell alternative

Run `vio` without arguments to open the interactive shell:

```text
/validate agent.vio
/deploy agent.vio --target viorant_cloud
/exit
```

Use `/help` to list the shell's commands. The shell requires a real terminal; scripts and CI should use `vio validate` and `vio deploy` directly.

## 6. Authorize Notion and Apify

After deploy, authorize the bundle's connectors:

```bash
vio connect <deployment-id> agent.vio
```

`vio connect` opens each connector's authorization flow in your browser, one at a time, then pushes connector tokens and the DeepSeek key to the deployment in one write. It is a subcommand-only operation and has no interactive-shell `/connect` equivalent.

Notion is declared with OAuth. Apify is authorized here only after you add it to `requires` (see "Before you deploy"). For a BYOK agent, keep the same DeepSeek key you used at deploy. The push replaces every credential the agent holds.

Connect before the first test run. An unauthorized connector fails the run when the agent first calls it. If credentials are still pending, wait about a minute, then check with `vio show <deployment-id>`.

## 7. Call the deployed agent

Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle. As shipped, the agent declares no inputs; see "Before you deploy" for adding one for the lead request. Example requests from the prompt:

- "Find 50 restaurants in Pune."
- "Find SaaS founders on LinkedIn."
- "Find real estate agents in Mumbai from Google Maps."

A successful run:

1. Interprets the request into lead type, source, location, industry, keywords, fields, and result count. The default is 50 leads.
2. Selects an Apify actor, preferring official actors, and inspects its input schema before running it.
3. Runs the actor, verifies the run status, and fetches the dataset.
4. Normalizes each lead (name, company, job title, website, email, phone, LinkedIn, address, rating, source URL, Apify run ID, and so on). Missing fields are left empty or set to `Not available`, never invented.
5. Removes duplicates by website or domain, then profile URL, listing URL, email, phone, and finally name plus location.
6. Searches Notion for a database named `Lead Database`. It reuses an existing compatible database, or creates `Lead Database` with properties such as Lead Name, Company, Website, Email, Phone, Source URL, Scraped At, Apify Run ID, Status, and Tags.
7. Creates or updates one Notion record per lead, titled `[Company] — [City]` or `[Person] — [Job Title] at [Company]`.

The final answer is a short Markdown report headed `Lead Generation Complete`, with the request, source, actor, counts (scraped, new, updated, duplicates removed, failed), the Notion destination, and the Apify run and dataset links. It does not dump every lead into the response. If Notion is unavailable, it returns the scraped results and says they were not saved.

The agent only collects publicly available business or professional information and avoids sensitive personal data.

## Make this yours

The bundle has no header comments and no personal IDs. The values you are most likely to change are in the prompt artifact (`type: prompt`):

| Value | Where | Default |
| --- | --- | --- |
| Notion database name | Section 8, "Notion Destination" | `Lead Database` |
| Database properties | Section 8 table | Lead Name, Company, Job Title, Industry, Website, Email, Phone, LinkedIn, Address, City, State, Country, Rating, Reviews, Source, Source URL, Search Query, Scraped At, Apify Run ID, Status, Tags |
| Default result count | Section 4, "Configure the Scrape" | 50 leads |
| Record title format | Section 9 | `[Company] — [City]`, `[Person] — [Job Title] at [Company]` |
| Report format | Section 15 | `Lead Generation Complete` summary |

To use a different model, change `model.ref` in the agent artifact and the model entry in `manifest.requires`, and update `.vio/.env.provider` to match.

After any edit, run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

## After deployment

Useful management commands include:

```bash
vio list
vio show <deployment-id>
vio runs <deployment-id>
vio logs <deployment-id>
vio stop <deployment-id>
```

After the first run, check `vio logs <deployment-id>` to confirm the Apify and Notion tools were actually called. A tool name the runner cannot match is skipped silently.

### Connector commands

The CLI can browse Viorant's connector catalogue:

```bash
vio connectors
vio connectors notion
vio connectors apify
```

To re-authorize after a token expires, run `vio connect <deployment-id> agent.vio` again.

## Editing the bundle later

Every artifact in a `.vio` file has a digest. After changing a prompt, skill, agent, or memory body, always run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

Then deploy the updated bundle again. The CLI automatically reuses the credentials stored in `.vio/.env.provider` and `.vio/.env.connectors`. Changing the model also changes the agent body, so run the same digest repair after that edit.

## CLI documentation

- [Install the CLI](https://docs.viorant.ai/cli/install)
- [Interactive shell](https://docs.viorant.ai/cli/shell)
- [Validate a `.vio` file](https://docs.viorant.ai/cli/validate)
- [Deploy an agent](https://docs.viorant.ai/cli/deploy)
- [Connectors and tools](https://docs.viorant.ai/cli/connectors)
- [Bring your own key](https://docs.viorant.ai/providers/byok)

## Author

Created by [Vivien Roggero](https://viorant.ai).

## License

`agent.vio` and the accompanying files are available under the [MIT License](LICENSE.md).
