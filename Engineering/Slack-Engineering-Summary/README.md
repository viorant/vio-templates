[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Slack Engineering Summary

`agent.vio` is a portable Viorant agent that summarizes the private `#engineering` channel and saves that summary in Notion. The window is yesterday at midnight through now, in India time. It reads the channel and important threads, keeps bugs, pull requests, deploys, blockers, and decisions, and drops chatter. It stores the summary under a Notion page called `Daily Slack Updates`. It uses DeepSeek (`provider://deepseek/deepseek-reasoner`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own DeepSeek key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- A [DeepSeek API key](https://platform.deepseek.com). This bundle uses `provider://deepseek/deepseek-reasoner`.
- A Slack workspace and your own Slack app. Slack needs a client ID and client secret. This bundle declares the Slack MCP connector at `https://mcp.slack.com/mcp` (OAuth), and it reads channel `C0B50UUNL83` (`#engineering`).
- A [Notion](https://www.notion.so) workspace for the `Daily Slack Updates` page. See [Known gaps](#known-gaps): the Notion connector is not declared in this copy of the bundle.

This agent does not use `web_search`. You do not need a Tavily key. It uses the built-in `current_time` tool, which needs no key.

This bundle is personal to the Viorant `#engineering` channel (`C0B50UUNL83`), India time, and the `Daily Slack Updates` page. If you reuse it, see [Make this yours](#make-this-yours), then run `vio digest agent.vio --fix` before you deploy.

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

## 3. Configure DeepSeek and Slack credentials

This directory holds the agent bundle. To store credentials locally, run `vio init` in this folder. `vio init` leaves an existing `agent.vio` in place. Credentials belong in the git-ignored `.vio/` directory and are loaded automatically by `vio deploy` and `vio connect`.

Add the DeepSeek provider settings to `.vio/.env.provider`:

```dotenv
VIORANT_RUNNER_PROVIDER_KIND=deepseek
VIORANT_RUNNER_PROVIDER_MODEL=deepseek-reasoner
DEEPSEEK_API_KEY=replace-with-your-deepseek-api-key
```

The provider kind and model must match the bundle's `provider://deepseek/deepseek-reasoner` model reference. `DEEPSEEK_API_KEY` is the likely key variable name. Confirm it with `vio providers`, which prints the exact `key_env` (and any `extra_env`) for the `deepseek` kind, and use that name if it differs.

Slack needs your own OAuth app. Add the Slack app credentials to `.vio/.env.connectors` before `vio connect`:

```dotenv
SLACK_OAUTH_CLIENT_ID=replace-with-your-slack-client-id
SLACK_OAUTH_CLIENT_SECRET=replace-with-your-slack-client-secret
```

Create the Slack app at [api.slack.com/apps](https://api.slack.com/apps). Add this exact redirect URI, with no trailing slash:

```text
https://api.viorant.ai/oauth/connector/callback
```

Turn on Model Context Protocol under Agents & AI Apps. See the [Slack connector guide](https://docs.viorant.ai/connectors/slack). Because `#engineering` is private, the authorizing Slack user must be a member of it.

Edit these files yourself and do not paste their values into prompts, logs, or documentation. Do not add the DeepSeek key or Slack secrets to `agent.vio` or commit the `.vio/` directory to source control.

This bundle does not use built-in `web_search`, so `.vio/.env.connectors` does not need `VIORANT_RUNNER_SEARCH_API_KEY`. You authorize Slack with `vio connect`.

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
  --name "Slack Engineering Summary"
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

## 6. Authorize Slack

This bundle declares one OAuth connector, Slack. After deploy, authorize it from the Space:

```bash
vio connect <deployment-id> agent.vio
```

`vio connect` opens the connector's authorization flow in your browser, then pushes the connector token and the DeepSeek key to the deployment in one write. It is a subcommand-only operation and has no interactive-shell `/connect` equivalent.

For Slack, `vio connect` expects the client ID and secret from `.vio/.env.connectors`. For a BYOK agent, keep the same DeepSeek key you used at deploy. The push replaces every credential the agent holds.

On success, the CLI reports that connectors are authorized and the agent is ready. If credentials are still pending, wait about a minute or start a run, then check with `vio show <deployment-id>`.

If you add the Notion connector (see [Known gaps](#known-gaps)), run `vio connect` again after redeploying so Notion is authorized too.

## 7. Call the deployed agent

Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle. This agent declares no inputs, and its bundled user prompt is empty. The system prompt drives the whole run.

A successful run:

1. Gets the current runtime date and time and sets the window from yesterday 00:00 through now. All times in the output are shown in IST (Asia/Kolkata, UTC+05:30).
2. Reads channel `C0B50UUNL83` directly with `slack_read_channel`, without resolving the channel again, and uses `slack_search_public_and_private` for targeted searches.
3. Opens important threads with `slack_read_thread`: decisions, blockers, investigations, and action items.
4. Keeps technical work (bugs, PRs, architecture, CI/CD, deployments, integrations, MCP and tools, testing, incidents, blockers, decisions, resolutions), consolidates duplicates, and drops chatter. It never invents owners, deadlines, status, or conclusions.
5. Stays within a maximum of 12 Slack tool calls, in this priority order: user mentions and actions, important engineering discussions, decisions, blockers and incidents, investigations, action items, general technical updates.
6. Returns the summary, then saves it in Notion as a new child page under `Daily Slack Updates`.

The response has this shape:

```text
# Engineering Summary
**Yesterday & Today — [IST date/time range]**

### User Mentions / Actions
### Key Updates
### Decisions
### Blockers / Investigations
### Action Items
### Priority Follow-ups
```

The prompt marks the `User Mentions / Actions` heading with a red-circle emoji in the actual output.

### Notion output

The prompt tells the agent to search for a root page named `Daily Slack Updates`, reuse it if it exists or create it once if not, and add exactly one new child page per run. Earlier pages are never overwritten. The child page title is:

```text
Slack Engineering Update — YYYY-MM-DD HH:mm IST
```

Each child page lists the generation date and time in IST, the coverage window, the channel name and ID, and the same summary sections as the response, with links to the relevant Slack messages when available.

### Memory

The agent reads and writes one runtime memory (`slack-updates-agent`, `01M3BN5W4GFWSVRDRP35097G2Z`), which is empty at deploy. It uses memory for continuity, re-verifies old blockers and decisions against current Slack messages, and treats current Slack as the source of truth. It does not expose memory contents in the output.

### Skills

| Skill | Use in this agent |
| --- | --- |
| `slack-channel-summarizer` | Grants `current_time` and the Slack tools the agent calls |

## Known gaps

Check these before relying on the agent. They are reported as found in this copy of `agent.vio`, which has not been changed.

- **Notion is not declared.** The prompt requires saving each summary to Notion (`Notion:search`, `Notion:fetch`, `Notion:notion-create-pages`), but `manifest.requires` has no Notion connector and the only skill lists no Notion tools. As shipped, the agent can produce the summary but cannot save it to Notion. To fix, find the connector with `vio connectors notion`, add it to `requires` with its exact tool names, add those names to the skill's `allowed-tools`, then run the digest and validate steps.
- **Skill disagrees with the prompt.** The `slack-channel-summarizer` skill tells the agent to also read `#announcements`, `#release`, and `#bee-swarming` and to structure the report by channel. The system prompt covers `#engineering` only, with a topic-based structure. The skill's `description` is also cut off mid-sentence (`(#engineering,`).
- **Timezone wording.** The prompt says to use the user's current local timezone, then says to convert everything to IST. The output follows IST.
- **Broad Slack access.** The skill grants Slack write tools (send message, canvases, lists, reactions, file upload) that a read-only summary does not need.

## Make this yours

`agent.vio` has no header comments. These values are hard-coded in the system prompt and skill, and are personal to the Viorant engineering team:

| Value | Where | Edit before reuse |
| --- | --- | --- |
| `#engineering`, channel ID `C0B50UUNL83` | Prompt | Yes: change to your channel name and ID |
| IST, Asia/Kolkata (UTC+05:30) | Prompt, output and Notion | Yes, if you work in another timezone |
| Window: yesterday 00:00 through now | Prompt | Optional |
| `Daily Slack Updates` root page, `Slack Engineering Update — ...` title | Prompt | Optional |
| 12 Slack tool calls per run | Prompt | Optional |
| `#announcements`, `#release`, `#bee-swarming` | Skill | Remove or change to match the prompt |
| `deepseek-reasoner` | Agent model | Optional: also update `.vio/.env.provider` |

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

To run the summary on a timer, see [Schedule an agent](https://docs.viorant.ai/cli/schedule).

### Connector commands

The CLI can browse Viorant's connector catalogue:

```bash
vio connectors
vio connectors slack
vio connectors notion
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
- [Built-in Viorant Tools](https://docs.viorant.ai/connectors/built-in-tools)
- [Bring your own key](https://docs.viorant.ai/providers/byok)

## Author

Created by [Vivien Roggero](https://viorant.ai).

## License

`agent.vio` and the accompanying files are available under the [MIT License](LICENSE.md).
