[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Granola to Notion Agent

`agent.vio` is a portable Viorant agent that copies new Granola meeting transcripts into a Notion database named `Granola Meetings`. It uses the Viorant-managed mid model (`provider://openai-compatible/viorant-managed-mid`), so it runs on Viorant credits rather than a bring-your-own-key (BYOK) provider. Memory stores already-synced meeting IDs so later runs do not create duplicate pages.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- A [Granola](https://granola.ai) account. This bundle declares the Granola MCP connector at `https://mcp.granola.ai/mcp`.
- A [Notion](https://www.notion.so) account that can create a database. This bundle declares the Notion MCP connector at `https://mcp.notion.com/mcp`.

This agent does not use `web_search`. You do not need a Tavily key.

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

## 3. Configure credentials

This directory holds the agent bundle. To store credentials locally, run `vio init` in this folder. `vio init` leaves an existing `agent.vio` in place. Credentials belong in the git-ignored `.vio/` directory and are loaded automatically by `vio deploy` and `vio connect`.

This bundle uses `provider://openai-compatible/viorant-managed-mid`. Leave `.vio/.env.provider` commented out. Do not add a Gemini, OpenAI, or Anthropic key. Runs spend credits from your Viorant wallet.

This bundle does not use built-in `web_search`, so `.vio/.env.connectors` does not need `VIORANT_RUNNER_SEARCH_API_KEY`. Granola and Notion use OAuth. You authorize them after deploy with `vio connect`. Do not put OAuth tokens in `agent.vio`.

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
  --name "Granola to Notion Agent"
```

Deploying creates an internet-reachable service and counts against your plan's agent limit. The CLI prints that runs on this agent spend credits from your wallet. The deploy itself spends nothing. Each run of the deployed agent does.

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

## 6. Authorize Granola and Notion

This bundle declares two OAuth connectors. After deploy, authorize them from the Space:

```bash
vio connect <deployment-id> agent.vio
```

`vio connect` opens each connector's authorization flow in your browser, one at a time, then pushes the resulting credentials to the deployment. It is a subcommand-only operation and has no interactive-shell `/connect` equivalent.

On success, the CLI reports that connectors are authorized and the agent is ready. If credentials are still pending, wait about a minute or start a run, then check with `vio show <deployment-id>`.

## 7. Call the deployed agent

Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle. This agent declares no inputs. The bundled user prompt is:

> Please synchronize the latest Granola meeting transcripts to my 'Granola Meetings' Notion database. Use memory to check which meetings have already been synced so we do not create duplicate entries.

A successful run:

1. Reads memory for meeting IDs that were already synced.
2. Lists recent Granola meetings and fetches transcripts for new ones.
3. Finds or creates a Notion database named `Granola Meetings` with `Title`, `Date`, and `Raw Transcript`.
4. Creates one Notion page per new meeting.
5. Writes the synced meeting IDs back to memory.

## After deployment

Useful management commands include:

```bash
vio list
vio show <deployment-id>
vio runs <deployment-id>
vio logs <deployment-id>
vio stop <deployment-id>
```

### Connector commands

The CLI can browse Viorant's connector catalogue:

```bash
vio connectors
vio connectors granola
vio connectors notion
```

To re-authorize after a token expires, run `vio connect <deployment-id> agent.vio` again.

## Editing the bundle later

Every artifact in a `.vio` file has a digest. After changing a prompt, skill, agent, or memory body, always run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

Then deploy the updated bundle again. Changing the model also changes the agent body, so run the same digest repair after that edit.

## CLI documentation

- [Install the CLI](https://docs.viorant.ai/cli/install)
- [Interactive shell](https://docs.viorant.ai/cli/shell)
- [Validate a `.vio` file](https://docs.viorant.ai/cli/validate)
- [Deploy an agent](https://docs.viorant.ai/cli/deploy)
- [Connectors and tools](https://docs.viorant.ai/cli/connectors)
- [Credits and the Viorant provider](https://docs.viorant.ai/providers/credits)

## Author

Created by [Bishal Jena](https://viorant.ai).

## License

`agent.vio` and the accompanying files are available under the [MIT License](LICENSE.md).
