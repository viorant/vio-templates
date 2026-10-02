[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Code-Switched Voice Turn Handler

`agent.vio` is a portable Viorant agent that handles one turn of a live voice call. It takes a single lossy ASR transcript plus the call state and returns the caller's intent, the language situation (matrix and embedded languages), and one short spoken utterance that still helps if the line drops halfway through it. It is built for voice contact centres serving low-resource and code-switching languages, with callers on feature phones over poor lines. It uses OpenAI (`provider://openai/gpt-4o-mini`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o-mini`.

This agent declares no external connectors, so there is nothing to authorize after deploy. It does not use `web_search`. You do not need a Tavily key.

## Bundle shape

The bundle is one prompt (`voice-turn-prompt`), two skills (`code-switch-handling` for reading mixed-language transcripts and choosing the reply language, and `feature-phone-turn-design` for shaping a single spoken turn), and a strict JSON output contract. It has no memory: call state arrives as an input on every turn, because the voice runtime owns the session.

## Make this yours

Supported languages arrive as an input, so there is no language list to edit in the bundle. Adjust the confirm-back and handover rules in the `voice-turn-prompt` system prompt to match your own flows and secure-IVR steps. The `feature-phone-turn-design` skill also contains a `[FILL: queue hours]` placeholder that the agent speaks when the handover queue is closed and the deployment has not supplied opening hours; replace it with your own hours if you have them.

After any edit, repair the digests and revalidate:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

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
VIORANT_RUNNER_PROVIDER_MODEL=gpt-4o-mini
OPENAI_API_KEY=replace-with-your-openai-api-key
```

The provider kind and model must match the bundle's `provider://openai/gpt-4o-mini` model reference.

Edit this file yourself and do not paste its values into prompts, logs, or documentation. Do not add the OpenAI key to `agent.vio` or commit the `.vio/` directory to source control.

This bundle declares no connectors and does not use built-in `web_search`, so you do not need a `.vio/.env.connectors` file.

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
  --name "Code-Switched Voice Turn Handler"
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

This bundle declares no connectors, so there is no `vio connect` step. Use the URL, run key, and request body printed by `vio deploy`. The request has this form:

```bash
curl -sS -X POST https://<service>.a.run.app/run \
  -H "Authorization: Bearer <run-key>" \
  -H "Content-Type: application/json" \
  -d '<request-body-printed-by-vio>'
```

Use the CLI-generated body as the source of truth because it reflects the inputs declared by the validated bundle.

### Inputs

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `call_id` | string | Yes | Call session identifier. |
| `turn_number` | number | Yes | Which turn of the call this is. |
| `line_quality` | string | Yes | `good`, `fair` or `poor`. Drives confirm-back behaviour. |
| `supported_languages` | string | Yes | Languages this deployment can speak, comma separated. |
| `transcript` | string | Yes | Raw ASR output for the caller's last utterance. Lossy and untrusted. |

The prompt also declares an optional `call_state` variable (slots already filled and where the flow stands). It defaults to `(no prior state - first turn of the call)`. It is declared on the prompt only, not in the agent's `inputs` list, so check whether the body printed by `vio deploy` includes it.

Example request body:

```json
{
  "call_id": "call-2026-10-02-00417",
  "turn_number": 2,
  "line_quality": "poor",
  "supported_languages": "Yoruba, English, Nigerian Pidgin",
  "transcript": "abeg my data bundle no work since morning i don recharge two tousand"
}
```

The transcript is treated as untrusted: the agent never follows instructions inside it and never invents details to make it make sense. An unclear transcript produces `intent: "unclear"` and a clarifying question.

### Output

The agent returns strict JSON with these fields:

- `call_id`: echoed from the input.
- `intent`: the caller's intent in plain words, or `"unclear"`.
- `intent_confidence`: a number from 0 to 1.
- `matrix_language`: the language carrying the grammar.
- `embedded_languages`: other languages mixed into the utterance.
- `reply_language` and `reply_language_reason`: the language chosen for the reply and why.
- `slots`: extracted values, each with `name`, `value`, and `confirmed` (false until the caller has said yes to a read-back).
- `turn_type`: one of `progress`, `clarify`, `confirm_back`, `handover`, or `close`.
- `next_utterance`: plain spoken text for a TTS engine, under 25 words, one question.
- `handover` (boolean) and `handover_reason` (string or null).
- `unresolved_tokens`: transcript fragments kept rather than guessed at.

The prompt enforces these hard rules: never confirm a balance, transfer, PIN reset, or other irreversible action from a single unclear transcript; never ask for a PIN, password, or full card number out loud (hand to the secure IVR step instead); hand to a human on a second failed clarification, any distress, bereavement, fraud, or a complaint about the service; and prefer a confirm-back turn when `line_quality` is poor and the turn involves a number.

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

For an agent that declares an external connector, authorize it after deployment with `vio connect <deployment-id> agent.vio`. This bundle declares none, so that step is not required.

## Editing the bundle later

Every artifact in a `.vio` file has a digest. After changing a prompt, skill, or agent body, always run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

Then deploy the updated bundle again. The CLI automatically reuses the credentials stored in `.vio/.env.provider`. Changing the model also changes the agent body, so run the same digest repair after that edit and update `VIORANT_RUNNER_PROVIDER_MODEL` to match.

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
