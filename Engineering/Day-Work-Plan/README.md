[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Day Work Plan

`agent.vio` is a portable Viorant agent that builds Rajpal's daily work update for the previous working day, then posts it to Slack. It reads Jira for every relevant ticket, Confluence pages linked from those tickets, Slack for updates on the same work, and GitHub for open pull requests and ones that need rework. Done means the ticket moved to Done that day, not that a pull request was approved. Each ticket appears once, under its current status, with blockers and pending decisions called out separately. It uses Anthropic (`provider://anthropic/claude-sonnet-4-6`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own Anthropic key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [Anthropic API key](https://console.anthropic.com). This bundle uses `provider://anthropic/claude-sonnet-4-6`.
- An Atlassian account on the Jira and Confluence site Rajpal works in. This bundle declares the Atlassian MCP connector at `https://mcp.atlassian.com/v1/mcp` (OAuth).
- A Slack workspace and your own Slack app. Slack needs a client ID and client secret. This bundle declares the Slack MCP connector at `https://mcp.slack.com/mcp` (OAuth), and it posts the plan to `#engineering`.
- GitHub read access to the `viorant` org repos `viorant-hub`, `viorant-control`, `viorant-runner`, `viorant-cli`, and `viorant-helix`. See [Known gaps](#known-gaps): the GitHub connector is not declared in this copy of the bundle.

This agent does not use `web_search`. You do not need a Tavily key.

This bundle is personal to Rajpal, the five `viorant` repos above, and the `#engineering` channel. If you reuse it, see [Make this yours](#make-this-yours), then run `vio digest agent.vio --fix` before you deploy.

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
VIORANT_RUNNER_PROVIDER_MODEL=claude-sonnet-4-6
ANTHROPIC_API_KEY=replace-with-your-anthropic-api-key
```

The provider kind and model must match the bundle's `provider://anthropic/claude-sonnet-4-6` model reference.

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
  --name "Day Work Plan"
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

Connect before the first test run. An unauthorized OAuth connector fails the run on that connector, not at deploy time.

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

1. Gets today's date and picks the reporting day: the previous working day. Monday reports Friday, Tuesday to Friday report the day before, and Saturday and Sunday both report Friday.
2. Pulls every Rajpal ticket that was worked, changed status, was commented on, blocked, waiting on a decision, or is In Progress, In Review, or Prepared / Ready with context that explains current work.
3. Places each ticket in exactly one section by its current Jira status. A ticket counts as Completed only if it moved to Done on the reporting day. A pull request or an approval does not make it Done. In Review beats In Progress.
4. Notes explicit blockers and decisions from ticket comments only. A normal review wait is not a blocker.
5. Checks Rajpal's open pull requests on the five `viorant` repos: waiting, needs rework (changes requested or failing CI), or approved, each tied to its `VIOR` ticket. It does not merge or submit reviews.
6. Reads Confluence only where a ticket links a page that changes scope or a decision, and Slack only for updates on the same tickets and pull requests.
7. Posts the plan to `#engineering`, confirms Slack accepted it, and retries once. If posting still fails, it says the plan is ready and posting failed. It never claims a post without confirmation.

The plan has this shape, with empty sections omitted:

```text
# Rajpal — Day Work Plan
**Date:** YYYY-MM-DD

## Summary
## Completed
## In Review
## In Progress
## Prepared / Ready
## Pull requests
## Blocked
## Decision Pending
## Today
```

Each ticket gets one to two lines. `Today` is ordered: decisions, unblockable blockers, review follow-up, ready tickets, then in-progress work.

### Memory

The agent reads one seed memory (`Memory 1`, `01M2MPQK74B1K8Z79AHWR6H8E5`), which ships empty, and writes to one runtime memory (`agent-1`, `01M2MPQMFZFX8YRTAV8ZSNP3WQ`). The prompt tells it to store only a lasting blocker, dependency, or pending decision, never routine daily activity. Live sources win over memory.

### Skills

| Skill | Use in this agent |
| --- | --- |
| `generate-status-report` | All Jira facts: status, transitions, comments, assignee, review, blockers, decisions |
| `viorant-github` | Open PRs and PRs that need rework on the five `viorant` repos |
| `slack-messaging` | Posts the finished plan only, after it is validated |

Confluence has no separate skill. Linked pages are read through Atlassian.

## Known gaps

Check these before relying on the agent. They are reported as found in this copy of `agent.vio`, which has not been changed.

- **GitHub is not declared.** The `viorant-github` skill lists GitHub tools (connector id `api-githubcopilot-com`), but `manifest.requires` has no GitHub connector. Until one is added, the agent cannot read pull requests and should report that GitHub cannot see the repos. To fix, find the connector with `vio connectors github`, add it to `requires` with its exact tool names, then run the digest and validate steps.
- **No date tool.** The prompt tells the agent to call a `viorant-tools` skill for today's date, but no such skill is bundled, and none of the three skills lists the built-in `current_time` tool in its `allowed-tools`. Once an agent has skills, it can only call tools named there, so the date step may fail or fall back to a guess. Adding `current_time` to a skill's `allowed-tools` would resolve it.
- **Memory is not read back.** The agent writes lasting blockers to the runtime memory but only reads the seed memory, so later runs do not see what earlier runs stored.
- **Generic skill text.** The `generate-status-report` body is cut off mid-sentence, tells the agent to ask the user questions and offer Confluence publishing, and grants Jira and Confluence write tools (create, edit, transition, comment). The system prompt keeps the run read-only and unattended, but review the skill if you want strict read-only access. The `slack-messaging` skill also carries a duplicated frontmatter block in its body.

## Make this yours

`agent.vio` has no header comments. These values are hard-coded in the system prompt and skills, and are personal to Rajpal and the Viorant team:

| Value | Where | Edit before reuse |
| --- | --- | --- |
| `Rajpal` | Prompt title, ticket scope, PR scope | Yes: change to your name |
| Repos `viorant-hub`, `viorant-control`, `viorant-runner`, `viorant-cli`, `viorant-helix` in org `viorant` | Prompt and `viorant-github` skill | Yes: change to your repos |
| `VIOR` ticket keys | Prompt and `viorant-github` skill | Yes, if your Jira project key differs |
| `#engineering` | Prompt, Slack destination | Yes: change to your channel |
| Status names `In Review`, `In Progress`, `Prepared / Ready`, `Done` | Prompt | If your Jira workflow uses other names |
| Previous-working-day table | Prompt | If your working week differs |
| `claude-sonnet-4-6` | Agent model | Optional: also update `.vio/.env.provider` |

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

To run the plan every working morning, see [Schedule an agent](https://docs.viorant.ai/cli/schedule).

### Connector commands

The CLI can browse Viorant's connector catalogue:

```bash
vio connectors
vio connectors atlassian
vio connectors slack
vio connectors github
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
