[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Daily Standup Agent

`agent.vio` is a portable Viorant agent that writes Bishal's daily standup from Jira and posts that Slack mrkdwn to channel `C0B50UUNL83`. It uses Anthropic (`provider://anthropic/claude-sonnet-5`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment. After the Slack post, it writes one compact standup line to memory.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own Anthropic key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [Anthropic API key](https://console.anthropic.com). This bundle uses `provider://anthropic/claude-sonnet-5`.
- An Atlassian account on the Viorant Jira site. This bundle declares the Atlassian MCP connector at `https://mcp.atlassian.com/v1/mcp/authv2`.
- A Slack workspace and your own Slack app. Slack needs a client ID and client secret. This bundle declares the Slack MCP connector at `https://mcp.slack.com/mcp`, and it posts to channel `C0B50UUNL83`.

This agent does not use `web_search`. You do not need a Tavily key.

This bundle is personal to Bishal's Jira user (`currentUser()`), Adi as reviewer, and that Slack channel. If you reuse it, edit those values in `agent.vio`, then run `vio digest agent.vio --fix` before you deploy.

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

This bundle does not use built-in `web_search`, so `.vio/.env.connectors` does not need `VIORANT_RUNNER_SEARCH_API_KEY`. Atlassian uses OAuth after deploy. You authorize Atlassian and Slack with `vio connect`.

## 4. Validate the bundle

From this directory, run:

```bash
vio validate agent.vio
```

Validation is local and does not require sign-in or network access. Do not deploy until it exits successfully.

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
  --name "Daily Standup Agent"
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

## 6. Authorize Atlassian and Slack

This bundle declares two OAuth connectors. After deploy, authorize them from the Space:

```bash
vio connect <deployment-id> agent.vio
```

`vio connect` opens each connector's authorization flow in your browser, one at a time, then pushes connector tokens and the Anthropic key to the deployment in one write. It is a subcommand-only operation and has no interactive-shell `/connect` equivalent.

For Slack, `vio connect` expects the client ID and secret from `.vio/.env.connectors`. For a BYOK agent, keep the same Anthropic key you used at deploy. The push replaces every credential the agent holds.

On success, the CLI reports that connectors are authorized and the agent is ready. If credentials are still pending, wait about a minute or start a run, then check with `vio show <deployment-id>`.

## 7. Call the deployed agent

Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle. This agent declares no inputs. The bundled user prompt asks it to write Bishal's standup from Jira and post that exact text to Slack `C0B50UUNL83`.

A successful run:

1. Reads bound memory from earlier standups.
2. Runs five Jira searches for In Progress, In Review, Done since the start of yesterday, tickets waiting on someone else, and Prepped.
3. Reads comments on pending tickets to set wait tags.
4. Posts a five-section Slack report: closed recently, in progress, pending, prepped, and today's plan.
5. Writes one compact standup line to memory. That line is not included in the Slack message.

The final answer is the Slack report. If Slack send fails, the agent still returns the report plus one error line.

Ticket links use this Slack mrkdwn form:

```text
<https://viorant.atlassian.net/browse/VIOR-N|VIOR-N>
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

To run the standup on a timer, see [Schedule an agent](https://docs.viorant.ai/cli/schedule).

### Connector commands

The CLI can browse Viorant's connector catalogue:

```bash
vio connectors
vio connectors atlassian
vio connectors slack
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

Created by [Bishal Jena](https://viorant.ai).

## License

`agent.vio` and the accompanying files are available under the [MIT License](LICENSE.md).
