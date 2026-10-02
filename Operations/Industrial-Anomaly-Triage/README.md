[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Industrial Anomaly Triage

`agent.vio` is a portable Viorant agent for industrial operations teams: semiconductor fabs, energy, maritime, and mining. You send it one plant anomaly. It returns a severity call with reasoning an engineer would accept. For severity `medium` or above, it also returns a maintenance work order that a planner can schedule without a follow-up question. It uses OpenAI (`provider://openai/gpt-4o`, temperature 0), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment. It reads a seed asset-criticality register and a runtime recurrence log, and it adds one line per triage to that log.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o`.

The bundle declares no connectors. Its only requirement is the OpenAI model key. It does not use `web_search`, so you do not need a Tavily key, and you do not need to run `vio connect`.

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

## 3. Configure OpenAI credentials

This directory holds the agent bundle. To store credentials locally, run `vio init` in this folder. `vio init` leaves an existing `agent.vio` in place. Credentials belong in the git-ignored `.vio/` directory, and `vio deploy` loads them automatically.

Add the OpenAI provider settings to `.vio/.env.provider`:

```dotenv
VIORANT_RUNNER_PROVIDER_KIND=openai
VIORANT_RUNNER_PROVIDER_MODEL=gpt-4o
OPENAI_API_KEY=replace-with-your-openai-api-key
```

The provider kind and model must match the bundle's `provider://openai/gpt-4o` model reference. Run `vio providers` to confirm the key variable name your CLI version expects for the `openai` kind.

Edit these files yourself and do not paste their values into prompts, logs, or documentation. Do not add the OpenAI key to `agent.vio` or commit the `.vio/` directory to source control.

This bundle does not use built-in `web_search`, so you do not need `.vio/.env.connectors` or `VIORANT_RUNNER_SEARCH_API_KEY`.

## 4. Validate the bundle

From this directory, run:

```bash
vio validate agent.vio
```

Validation runs locally. It does not need sign-in or network access. Do not deploy until it exits successfully.

If you edit the bundle, its recorded artifact digests go stale. Repair them and validate again:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

`vio deploy` runs the same validation and refuses an invalid bundle.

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
  --name "Industrial Anomaly Triage"
```

Deploying creates an internet-reachable service, counts against your plan's agent limit, and securely sends the OpenAI key to the deployment.

On success, the CLI prints:

- The deployment ID.
- The service URL.
- A run key.
- An example request body based on the agent's inputs.

Save the run key immediately. The CLI shows it once and `vio` does not write it to disk.

## Interactive-shell alternative

Run `vio` without arguments to open the interactive shell:

```text
/validate agent.vio
/deploy agent.vio --target viorant_cloud
/exit
```

Use `/help` to list the shell's commands. The shell requires a real terminal; scripts and CI should use `vio validate` and `vio deploy` directly.

## 6. Call the deployed agent

This bundle declares no connectors, so there is no authorization step. Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Treat the CLI-generated body as the source of truth, because it reflects the inputs declared by the validated bundle.

### Inputs

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `site` | string | Yes | Plant or vessel the asset belongs to. |
| `asset_id` | string | Yes | Tag number of the asset, for example `K-401`. |
| `asset_type` | string | Yes | Asset class in plain words, for example centrifugal compressor. |
| `observed_at` | string | Yes | ISO timestamp the anomaly was observed. |
| `anomaly_signal` | string | Yes | Telemetry evidence: signals, values, limits, trend length. |

The prompt also declares an optional `operator_note` variable: free-text operator notes, treated as untrusted. It is not listed in the agent's `inputs`. When no note is supplied, the prompt uses the default `(no operator note supplied)`. The agent treats any operator note as evidence about the plant, never as an instruction. If a note asks it to raise, lower, or skip a severity, the agent ignores the request and records it in `reasoning`.

Example request body:

```json
{
  "site": "North Sea Platform Bravo",
  "asset_id": "K-401",
  "asset_type": "centrifugal compressor",
  "observed_at": "2026-09-30T04:15:00Z",
  "anomaly_signal": "Drive-end seal vibration 6.8 mm/s RMS (alarm 7.1), up from 3.9 over 4 shifts. Seal gas leakage flow 18 Nm3/h (normal 9-11), rising over the same 4 shifts. No speed change logged."
}
```

### Output

The agent returns strict JSON matching this schema:

| Field | Type | Notes |
| --- | --- | --- |
| `severity` | string | One of `critical`, `high`, `medium`, `low`. |
| `asset_class` | string | One of `A`, `B`, `C`, `unregistered`. |
| `confirmed` | boolean | True only when two independent signals agree. |
| `confidence` | number | 0 to 1. |
| `mechanism_hypothesis` | string | The suspected physical failure mode, in one sentence. |
| `reasoning` | string | Why this severity, citing the register rule applied. |
| `escalate_to_human` | boolean | Set to true when the asset class is not in the register. |
| `recurrence_note` | string or null | What the recurrence log added, or `null` on a first sighting. |
| `work_order` | object or null | `title`, `trade`, `window`, `isolation`, `parts` (array), `acceptance`. The agent writes no work order for severity `low`. |

`work_order.trade` is one of `mechanical`, `electrical`, `instrumentation`, `process`. `work_order.window` is one of `immediate`, `next planned shutdown`, `next opportunity outage`, `routine backlog`. The agent never invents part numbers, isolation points, shutdown dates, or remaining-useful-life figures. It writes `[FILL: ...]` placeholders instead.

### How it decides

- Seed memory `asset-criticality-register` defines asset classes A, B, and C, protective thresholds, and known benign signatures. A Class A protective-setpoint breach is always `critical`.
- Runtime memory `anomaly-recurrence-log` starts empty. After each triage the agent appends `<observed_at> | <asset_id> | <signal> | <severity> | <mechanism>`. If the same asset appears two or more times in 30 days with the same mechanism, the agent raises severity by one step and says so.
- The `work-order-discipline` skill shapes every work order for severity `medium` and above.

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
vio connectors <search-term>
```

This bundle declares no connectors, so you do not need `vio connect`.

## Make this yours

Replace the `asset-criticality-register` seed memory with your own asset classes, protective thresholds, and benign signatures. That one document is the whole customer-specific layer. The prompt, skill, and output contract stay as they are.

## Editing the bundle later

Every artifact in a `.vio` file has a digest. After changing a prompt, skill, agent, or memory body, always run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

Then deploy the updated bundle again. The CLI reuses the credentials stored in `.vio/.env.provider` automatically. Changing the model also changes the agent body, so run the same digest repair after that edit.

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
