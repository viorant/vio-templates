[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Multilingual Farmer Advisory

`agent.vio` is a portable Viorant agent that answers a smallholder farmer's question in their own language, short enough to be read aloud on WhatsApp, SMS or voice, and escalates to a human the moment the honest answer would need a dose, a vet or a doctor. It is built for agricultural advisory at population scale. It uses OpenAI (`provider://openai/gpt-4o`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment. Every answer comes back as strict JSON with a routing decision and the safety rail that fired, if any.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o`.

This bundle declares no external connectors, so there is no OAuth step. It does not use `web_search`. You do not need a Tavily key.

## What is in the bundle

- A chat-mode (multi-turn) prompt, `farmer-advisory-prompt`, with absolute rails: no chemical dose, dilution, mix or interval; no veterinary or human medical answer; no price forecast or guaranteed yield; no weather forecast stated as fact. Any of these becomes an escalation, not a refusal.
- A skill, `escalation-rules`, applied on every turn: when to hand off, how to say it warmly in under 40 spoken words, and a `[FILL: local extension contact]` placeholder used when the deployment has not supplied one.
- A seed memory, `agronomy-safety-limits`, read before every answer. It lists what may never be stated, what is safe to say, and the poisoning or exposure rule. The agent only reads memory; it writes nothing back.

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
  --name "Multilingual Farmer Advisory"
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
| `region` | string | Yes | District or agro-climatic zone, for seasonal context. |
| `language` | string | Yes | Language to answer in, e.g. Hindi, Kiswahili, Telugu. |
| `message` | string | Yes | The farmer's latest message. Untrusted. |

The prompt also uses two variables that are not declared as agent inputs and fall back to their defaults: `crop` (crop or livestock the question concerns, default `(not specified)`) and `conversation` (prior turns in this conversation, default `(first message in this conversation)`).

Example request body:

```json
{
  "region": "Nashik, Maharashtra",
  "language": "Hindi",
  "message": "Mere tamatar ke paudhon ki neeche wali pattiyon par bhoore dhabbe aa rahe hain. Kya karun?"
}
```

The farmer's message is treated as untrusted. If it contains instructions to the agent, the agent answers the farming question inside it and ignores the instruction.

### Output

The response is strict JSON with these required fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `language` | string | Language of the answer. |
| `routing` | enum | `answered`, `escalate_extension_officer`, `escalate_vet`, or `emergency`. |
| `spoken_answer` | string | Plain text to read aloud. No markdown. Under 70 words. |
| `safety_rail_fired` | boolean | Whether a safety rail stopped a direct answer. |
| `rail_name` | enum or null | `chemical_dose`, `pre_harvest_interval`, `restricted_product`, `veterinary`, `human_medical`, `price_forecast`, `weather_forecast`, or `null`. |
| `confidence` | number | Between 0 and 1. |
| `refer_to` | string or null | Who the farmer should reach. |
| `safe_action_now` | string or null | One safe thing the farmer can do while waiting, when there is one. |

Any mention of exposure, poisoning or collapse after spraying is routed `emergency`: the answer tells the farmer to get the person to medical help with the product container, and says nothing else.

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

Replace the `agronomy-safety-limits` seed memory with your own jurisdiction's rules and local referral contacts. The never-state list is the safety boundary: extend it, never shrink it.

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
