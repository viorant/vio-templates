[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Standup Updates

`agent.vio` is a portable Viorant agent that turns today's standup notes into one post in the private Engineering channel. Notes live in Google Drive as files named `daily stand up - viorant`, with the date in the title. If that day has no file, it posts that no notes were found. It groups the notes by person and, when a note names a Jira ticket or Confluence page, adds the current status. It does not invent people or tasks. It uses DeepSeek (`provider://deepseek/deepseek-reasoner`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own DeepSeek key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- A [DeepSeek API key](https://platform.deepseek.com). This bundle uses `provider://deepseek/deepseek-reasoner`.
- A Google account that can read the standup notes in Google Drive. This bundle declares the Google Drive MCP connector at `https://drivemcp.googleapis.com/mcp/v1` (OAuth).
- A Google Calendar on the same account. This bundle declares the Google Calendar MCP connector at `https://calendarmcp.googleapis.com/mcp/v1` (OAuth). The instructions never call it, but it must still be authorized.
- An Atlassian account on the Jira and Confluence site the notes refer to. This bundle declares the Atlassian MCP connector at `https://mcp.atlassian.com/v1/mcp` (OAuth).
- A Slack workspace and your own Slack app. Slack needs a client ID and client secret. This bundle declares the Slack MCP connector at `https://mcp.slack.com/mcp` (OAuth), and it posts to a private channel named `Engineering`.

This agent does not use `web_search`. You do not need a Tavily key. It uses the built-in `current_time` tool, which needs no key.

This bundle is personal to the Viorant standup file name, the `VIOR` Jira project, and the `Engineering` channel. If you reuse it, see [Make this yours](#make-this-yours), then run `vio digest agent.vio --fix` before you deploy.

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

Turn on Model Context Protocol under Agents & AI Apps. See the [Slack connector guide](https://docs.viorant.ai/connectors/slack). Because `Engineering` is private, the authorizing Slack user must be a member of it.

If `vio connect` reports that another connector also needs its own OAuth app, it prints the exact `<APP>_OAUTH_CLIENT_ID` and `<APP>_OAUTH_CLIENT_SECRET` names. Add them to `.vio/.env.connectors` the same way.

Edit these files yourself and do not paste their values into prompts, logs, or documentation. Do not add the DeepSeek key or Slack secrets to `agent.vio` or commit the `.vio/` directory to source control.

This bundle does not use built-in `web_search`, so `.vio/.env.connectors` does not need `VIORANT_RUNNER_SEARCH_API_KEY`. Google Drive, Google Calendar, and Atlassian use OAuth after deploy. You authorize all four connectors with `vio connect`.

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
  --name "Standup Updates"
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

## 6. Authorize Google Drive, Google Calendar, Atlassian, and Slack

This bundle declares four OAuth connectors. After deploy, authorize them from the Space:

```bash
vio connect <deployment-id> agent.vio
```

`vio connect` opens each connector's authorization flow in your browser, one at a time, then pushes connector tokens and the DeepSeek key to the deployment in one write. It is a subcommand-only operation and has no interactive-shell `/connect` equivalent.

For Slack, `vio connect` expects the client ID and secret from `.vio/.env.connectors`. For a BYOK agent, keep the same DeepSeek key you used at deploy. The push replaces every credential the agent holds.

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

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle. This agent declares no inputs, and its bundled user prompt is empty. The system prompt drives the whole run, and the agent always looks for today's notes.

The agent runs three skills in order and stops if one fails, saying which skill failed:

1. **`fetch-standup-notes`** calls `current_time`, then searches Google Drive for titles containing `daily stand up` and `viorant`, falling back to recent files that start with `daily stand up - viorant`. It keeps the file whose title date matches the day, taking the latest time if several match, and reads its content. If no file matches or the body is empty, it returns a "no notes found" line.
2. **`shape-standup-updates`** splits the notes by person, using only names that appear in the notes, and writes one or two lines per person on what they did, what they will do, and any blocker they named. When a note names a `VIOR` ticket or a Confluence page, it reads the current status and adds it in a few words. Lines with no name go under `Unassigned`. Greetings, timestamps, and side chatter are dropped.
3. **`post-standup-to-slack`** resolves the private channel named `Engineering` by name, never guessing an ID, and posts the update as written plus one line with the Drive file title and modified time. Messages stay under 5000 characters. If sending is blocked for review, it creates a Slack draft and returns the draft link instead.

The final answer is the Slack message link. If both send and draft fail, the agent says the update is ready and Slack posting failed. It never claims a post without a link.

The agent never edits Jira or Confluence, never posts to another channel, and never adds people, tasks, or blockers that are not in the notes.

This agent has no memory.

## Known gaps

Check these before relying on the agent. They are reported as found in this copy of `agent.vio`, which has not been changed.

- **Skill name typo.** The Slack skill's frontmatter name is `post-stnadu-to-slack`, while the system prompt calls it `post-standup-to-slack`. The agent may not match the step to the skill by name.
- **"No notes" wording does not match.** `fetch-standup-notes` returns `No notes found for that day.`, but the shape and post skills check for `No notes found for today`. The empty-day path may not be recognized, so check the post on a day with no file.
- **Calendar is declared but unused.** Google Calendar is in `requires`, and `search_events` is in the shape skill's `allowed-tools`, but no instruction calls it. It still adds an OAuth authorization.
- **Date cannot be passed.** `fetch-standup-notes` accepts a date named in the run, but the agent declares no inputs and the user prompt is empty, so in practice it always uses today.
- **Cosmetic.** Each skill carries a duplicated frontmatter block in its body, and the `fetch-standup-notes` description is cut off mid-quote.

## Make this yours

`agent.vio` has no header comments. These values are hard-coded in the system prompt and skills, and are personal to the Viorant team:

| Value | Where | Edit before reuse |
| --- | --- | --- |
| File title pattern `daily stand up - viorant - YYYY/MM/DD HH:mm WITA - Notes by Gemini` | `fetch-standup-notes` | Yes: change to your notes file name |
| Drive search `title contains 'daily stand up' and title contains 'viorant'` | `fetch-standup-notes` | Yes: match your file name |
| Private channel named `Engineering` | Prompt and `post-standup-to-slack` | Yes: change to your channel |
| `VIOR` ticket keys | `shape-standup-updates` | Yes, if your Jira project key differs |
| 5000-character Slack limit | `post-standup-to-slack` | Optional |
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

To post the standup automatically after each meeting, see [Schedule an agent](https://docs.viorant.ai/cli/schedule).

### Connector commands

The CLI can browse Viorant's connector catalogue:

```bash
vio connectors
vio connectors drive
vio connectors calendar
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
- [Built-in Viorant Tools](https://docs.viorant.ai/connectors/built-in-tools)
- [Bring your own key](https://docs.viorant.ai/providers/byok)

## Author

Created by [Vivien Roggero](https://viorant.ai).

## License

`agent.vio` and the accompanying files are available under the [MIT License](LICENSE.md).
