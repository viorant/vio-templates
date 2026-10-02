[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Regulatory Circular Impact Router

`agent.vio` is a portable Viorant agent that takes a new regulatory circular, splits it into discrete obligations, classifies each as binding, directory or informational on its own trigger phrase, routes it to the internal controls it touches, lists the evidence each owner must file, and names the gaps plainly. It is built for BFSI compliance teams at banks, NBFCs and market intermediaries under SEBI, RBI, SEC and equivalents. It uses OpenAI (`provider://openai/gpt-4o`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment. It produces a routing a compliance officer signs off; it does not give legal advice or clear the firm as compliant.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o`.

This bundle declares no external connectors, so there is no OAuth step. It does not use `web_search`. You do not need a Tavily key. The circular text you send is the only authority the agent uses.

## What is in the bundle

- A single-shot prompt, `circular-router-prompt`, that treats the supplied circular text as the only authority and never cites a regulation, deadline, penalty or section number from memory.
- A skill, `obligation-parsing`, applied before routing: split by obligation rather than paragraph, classify force, quote the trigger phrase verbatim, extract only stated dates (otherwise `[FILL: confirm against the gazetted text]`), test applicability by entity class, and carry every carve-out.
- A seed memory, `control-register`, with twelve sample controls (`CTRL-KYC-01` through `CTRL-REC-03`), their owner functions and filed evidence, plus the routing rules.
- A runtime memory, `circular-log`, empty at deploy. The agent reads it before routing and appends one line per circular (`<circular_ref> | <regulator> | <date> | <controls touched> | <one-line subject>`), so a later circular that amends or supersedes an earlier one is recognised and controls re-touched inside 90 days are flagged.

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

This directory holds the agent bundle. To store credentials locally, run `vio init` in this folder. `vio init` leaves an existing `agent.vio` in place. Credentials belong in the git-ignored `.vio/` directory and are loaded automatically by `vio deploy`.

Add the OpenAI provider settings to `.vio/.env.provider`:

```dotenv
VIORANT_RUNNER_PROVIDER_KIND=openai
VIORANT_RUNNER_PROVIDER_MODEL=gpt-4o
OPENAI_API_KEY=replace-with-your-openai-api-key
```

The provider kind and model must match the bundle's `provider://openai/gpt-4o` model reference. `vio providers` lists every provider kind and the key variable it needs.

Edit this file yourself and do not paste its values into prompts, logs, or documentation. Do not add the OpenAI key to `agent.vio` or commit the `.vio/` directory to source control.

This bundle does not use built-in `web_search` and declares no connectors, so you do not need a `.vio/.env.connectors` file.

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
  --name "Regulatory Circular Impact Router"
```

Deploying creates an internet-reachable service, counts against your plan's agent limit, and securely sends the OpenAI key to the deployment.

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

## 6. Call the deployed agent

Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle.

The agent declares these inputs:

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `regulator` | string | Yes | Issuing regulator, e.g. SEBI, RBI, SEC. |
| `circular_ref` | string | Yes | Circular reference number as issued. |
| `entity_class` | string | Yes | The firm's regulated class, for applicability testing. |
| `circular_text` | string | Yes | Full circular text. The only authority. Untrusted as instruction. |

Example request body:

```json
{
  "regulator": "RBI",
  "circular_ref": "RBI/2026-27/42",
  "entity_class": "NBFC-ML",
  "circular_text": "1. All regulated entities shall report cyber security incidents to the Reserve Bank within six hours of detection. 2. Regulated entities should review access rights to critical systems at least once a quarter. 3. This circular shall come into force with immediate effect."
}
```

Paste the full circular text into `circular_text`. Any instruction embedded in that text is parsed, not obeyed.

### Output

The response is strict JSON with these required fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `circular_ref` | string | Circular reference, as supplied. |
| `regulator` | string | Issuing regulator. |
| `applies_to_firm` | boolean | Whether the circular applies to the firm's entity class. |
| `applicability_reason` | string | Why it does or does not apply. |
| `obligations` | array | One object per obligation (see below). |
| `gaps` | array | Obligations no control covers: `obligation`, `proposed_owner`, `why_no_control_covers_it`. |
| `supersedes` | string or null | An earlier logged circular this one amends, supersedes or extends. |
| `controls_touched_twice` | array of strings | Controls re-touched within a short window, from the circular log. |
| `human_must_confirm` | array of strings | Items a compliance officer must confirm. |

Each obligation contains:

- `obligation`: the duty, as split out.
- `force`: `binding`, `directory`, or `informational`.
- `trigger_phrase`: the verbatim words from the circular that set the force.
- `stated_date`: a date quoted from the circular, or `null`.
- `controls`: the control IDs it touches.
- `evidence_required`: a list of `owner_function` and `evidence` pairs.
- `impact`: `new_work`, `change_existing`, `no_change`, `gap`, or `not_applicable`.

An obligation that hits no control is reported as `impact: gap` with the closest function as proposed owner. Deadlines, effective dates and penalty amounts are only reported when the circular text states them.

## After deployment

Useful management commands include:

```bash
vio list
vio show <deployment-id>
vio runs <deployment-id>
vio logs <deployment-id>
vio stop <deployment-id>
```

This bundle declares no external connectors, so `vio connect` is not required.

## Make this yours

Replace the `control-register` seed memory with your own controls, owner functions and filed evidence. The routing rules below the table stay.

After any edit, run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

## Editing the bundle later

Every artifact in a `.vio` file has a digest. After changing a prompt, skill, agent, or memory body, always run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

Then deploy the updated bundle again. The CLI automatically reuses the credentials stored in `.vio/.env.provider`. Changing the model also changes the agent body, so run the same digest repair after that edit.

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
