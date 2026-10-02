[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Weekly Release Recap

`agent.vio` is a portable Viorant agent that says what was planned this week, what actually shipped, and whether usage moved. Jira and Confluence supply the plan. Slack supplies what was announced. A ticket counts as shipped only when the release channel names it. Supabase supplies new users and activity versus last week. The Slack channel and the two Supabase table names are still placeholders, so those checks say they are not set instead of guessing.

It uses Anthropic (`provider://anthropic/claude-sonnet-5`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

This guide shows how to prepare, validate, and deploy the bundle to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own Anthropic key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [Anthropic API key](https://console.anthropic.com). This bundle uses `provider://anthropic/claude-sonnet-5`.
- An Atlassian account with access to your Jira and Confluence site. This bundle declares the Atlassian MCP connector at `https://mcp.atlassian.com/v1/mcp` with OAuth.
- A Slack workspace and your own Slack app. Slack needs a client ID and client secret. This bundle declares the Slack MCP connector at `https://mcp.slack.com/mcp` with OAuth.
- A Supabase project with a table of users and a table of activity. This bundle declares the Supabase MCP connector at `https://mcp.supabase.com/mcp` with OAuth.

This agent does not use `web_search`. You do not need a Tavily key. It uses the built-in `current_time` tool, which needs no key. It has no memory, so each run starts fresh.

## Before you deploy

The bundle ships with three placeholders. Until you replace them, the Slack check reports that the release channel is not set, and the usage check reports that usage is not configured. The Jira and Confluence part still runs.

| Placeholder | What to put there | Where it appears in `agent.vio` |
| --- | --- | --- |
| `RELEASE_SLACK_CHANNEL` | Your release announcement channel, for example `#releases` | Prompt step 2; `check-what-shipped` skill description and step 1 |
| `SUPABASE_NEW_USERS` | The Supabase table that holds one row per new user, with a creation timestamp | Prompt step 3; `check-usage-movement` skill description, steps 3 and 4 |
| `SUPABASE_ACTIVITY` | The Supabase table that holds activity rows with a timestamp | Prompt step 3; `check-usage-movement` skill description, steps 3 and 4 |

Each check is written as "if this is still the placeholder, say it is not set". When you fill in a real value, also reword that sentence (for example "The release channel is `#releases`") so the agent does not read your real value as the placeholder and skip the check.

Also review these before the first run:

- **Supabase project.** The usage skill uses the project the run names, otherwise the only project. The agent declares no inputs, so a run cannot name one. If your Supabase account has several projects, write the project name into the `check-usage-movement` skill, or the check stops and says so.
- **Posting to Slack.** The prompt says not to post unless the run names a Slack channel, and no skill allows a Slack send tool. As shipped, the recap is returned as the run's answer and is never posted. To post it, add a channel and a send tool (in both `requires` and a skill's `allowed-tools`).
- **Tool names.** The `read-release-plan` skill's `allowed-tools` uses snake_case names such as `search_jira_issues_using_jql`, while its instructions call `searchJiraIssuesUsingJql` and `getAccessibleAtlassianResources`. Run `vio connectors atlassian` and `vio connectors slack` and make `allowed-tools` match the names they print exactly (also check `slack_list_user_channels`). A name the runner cannot match is skipped silently.

After any edit, run the digest and validate steps in step 4.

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

## 3. Configure Anthropic and Slack credentials

This directory holds the agent bundle. To store credentials locally, run `vio init` in this folder. `vio init` leaves an existing `agent.vio` in place. Credentials belong in the git-ignored `.vio/` directory and are loaded automatically by `vio deploy` and `vio connect`.

Add the Anthropic provider settings to `.vio/.env.provider`:

```dotenv
VIORANT_RUNNER_PROVIDER_KIND=anthropic
VIORANT_RUNNER_PROVIDER_MODEL=claude-sonnet-5
ANTHROPIC_API_KEY=replace-with-your-anthropic-api-key
```

The provider kind and model must match the bundle's `provider://anthropic/claude-sonnet-5` model reference.

Slack needs your own OAuth app. Add the Slack app credentials to `.vio/.env.connectors` before `vio connect`:

```dotenv
SLACK_OAUTH_CLIENT_ID=replace-with-your-slack-client-id
SLACK_OAUTH_CLIENT_SECRET=replace-with-your-slack-client-secret
```

Create the Slack app at [api.slack.com/apps](https://api.slack.com/apps). Add this exact redirect URI, with no trailing slash:

```text
https://api.viorant.ai/oauth/connector/callback
```

Turn on Model Context Protocol under Agents & AI Apps. See the [Slack connector guide](https://docs.viorant.ai/connectors/slack).

Edit these files yourself and do not paste their values into prompts, logs, or documentation. Do not add the Anthropic key or Slack secrets to `agent.vio` or commit the `.vio/` directory to source control.

This bundle does not use built-in `web_search`, so `.vio/.env.connectors` does not need `VIORANT_RUNNER_SEARCH_API_KEY`. Atlassian and Supabase use OAuth after deploy. You authorize Atlassian, Slack, and Supabase with `vio connect`.

## 4. Validate the bundle

From this directory, run:

```bash
vio validate agent.vio
```

Validation is local and does not require sign-in or network access. Do not deploy until it exits successfully. The placeholders above are plain words, not `{name}` variables, so validation does not flag them. Check them yourself.

If you edit the bundle, its recorded artifact digests become stale. Repair and recheck them with:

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
  --name "Weekly Release Recap"
```

Deploying creates an internet-reachable service, counts against your plan's agent limit, and securely sends the Anthropic key to the deployment.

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

## 6. Authorize Atlassian, Slack, and Supabase

This bundle declares three OAuth connectors. After deploy, authorize them from the Space:

```bash
vio connect <deployment-id> agent.vio
```

`vio connect` opens each connector's authorization flow in your browser, one at a time, then pushes connector tokens and the Anthropic key to the deployment in one write. It is a subcommand-only operation and has no interactive-shell `/connect` equivalent.

For Slack, `vio connect` expects the client ID and secret from `.vio/.env.connectors`. For a BYOK agent, keep the same Anthropic key you used at deploy. The push replaces every credential the agent holds.

Connect before the first test run and before setting a schedule. On success, the CLI reports that connectors are authorized and the agent is ready. If credentials are still pending, wait about a minute or start a run, then check with `vio show <deployment-id>`.

## 7. Call the deployed agent

Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle. This agent declares no inputs and its user prompt is empty.

A successful run:

1. Calls `current_time`. This week is Monday through today.
2. `read-release-plan`: finds this week's planned releases in Jira (issues with a fixVersion or due date this week) and a release plan page in Confluence. It never edits Jira or Confluence.
3. `check-what-shipped`: reads the release Slack channel for this week. A plan item counts as shipped only when a message names that release. Jira Done is not enough. If the channel is still the placeholder, it says the channel is not set and skips this check.
4. `check-usage-movement`: counts new users created this week, and compares activity this week with the previous week. If a table name is still a placeholder, it says that table is not set and does not invent numbers.

The final answer is a short recap: planned, shipped, missed, new users, and activity (up, flat, or down, with both numbers). Shipped items include their Slack message links. It is not posted to Slack (see "Before you deploy").

## Make this yours

The bundle has no header comments. The values to change live in the prompt and skill bodies:

| Value | Where | Shipped value |
| --- | --- | --- |
| Release Slack channel | Prompt step 2, `check-what-shipped` | `RELEASE_SLACK_CHANNEL` (placeholder) |
| New users table | Prompt step 3, `check-usage-movement` | `SUPABASE_NEW_USERS` (placeholder) |
| Activity table | Prompt step 3, `check-usage-movement` | `SUPABASE_ACTIVITY` (placeholder) |
| Supabase project | `check-usage-movement` step 2 | The only project in your account |
| Time window | Prompt rules and each skill | Monday through today; activity compared with the previous week |
| Jira query | `read-release-plan` step 3 | fixVersion or due date inside this week |
| Shipped rule | Prompt step 2, `check-what-shipped` step 4 | Named in the Slack channel; Jira Done is not enough |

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

After the first run, check `vio logs <deployment-id>` to confirm the Jira, Confluence, Slack, and Supabase tools were actually called.

To run the recap every week, see [Schedule an agent](https://docs.viorant.ai/cli/schedule).

### Connector commands

The CLI can browse Viorant's connector catalogue:

```bash
vio connectors
vio connectors atlassian
vio connectors slack
vio connectors supabase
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
- [Slack connector](https://docs.viorant.ai/connectors/slack)
- [Bring your own key](https://docs.viorant.ai/providers/byok)

## Author

Created by [Vivien Roggero](https://viorant.ai).

## License

`agent.vio` and the accompanying files are available under the [MIT License](LICENSE.md).
