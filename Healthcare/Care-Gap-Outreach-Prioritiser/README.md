[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Care-Gap Outreach Prioritiser

`agent.vio` is a portable Viorant agent that takes one member's open care gaps and returns a ranked call list plus a compliant outreach script. If the record reads as clinically urgent, it returns a clinical escalation with no script. It is built for value-based care and population health teams: ACOs, provider groups and payers. It uses OpenAI (`provider://openai/gpt-4o`, temperature 0.2), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment. It schedules a conversation and never practises medicine. It does not interpret clinical values, does not state a diagnosis the record lacks, and never names a condition in a script without explicit consent.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o`.

This agent declares no external connectors and does not use `web_search`. You do not need a Tavily key or any OAuth app.

The `care_gaps` input is protected health information. Send only de-identified member identifiers, and make sure your use of an external model provider meets your own privacy obligations.

## How the bundle is shaped

The bundle is one prompt, one skill, one seed memory and a strict JSON output contract:

- `care-gap-priority-rules` (seed memory, read-only) defines the scope edge, the privacy rails, the P1 to P4 priority ladder, and the conditions that raise or lower a member one step. Financial fields are ignored, and the agent says so when it ignores one.
- `outreach-script-rules` (skill) governs every script: under 60 spoken words, an opening with caller and practice name slots, the reason given by category only, a two-option ask, a callback close with no urgency language, a shorter voicemail variant that never names the reason, and the member's preferred language.
- `care-gap-prompt` (single-shot prompt) treats the member record as untrusted PHI and requires strict JSON output.

The agent writes nothing to memory.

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

The provider kind and model must match the bundle's `provider://openai/gpt-4o` model reference. If your `vio` build reports a different key variable for the `openai` kind, use the name shown by `vio providers`.

Edit this file yourself and do not paste its values into prompts, logs, or documentation. Do not add the OpenAI key to `agent.vio` or commit the `.vio/` directory to source control.

This bundle does not use built-in `web_search` and declares no connectors, so you do not need `.vio/.env.connectors`.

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
  --name "Care-Gap Outreach Prioritiser"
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

The agent declares these inputs:

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `member_id` | string | Yes | De-identified member identifier. |
| `member_consent_to_disclose` | boolean | Yes | Whether the member consented to a condition being named on a call. |
| `care_gaps` | string | Yes | Open gaps with dates and any recorded exclusions. Untrusted PHI. |

The prompt also declares three optional variables that are not listed in the agent's inputs:

| Variable | Default | Description |
| --- | --- | --- |
| `attributed_provider` | `(not recorded)` | Provider or practice the member is attributed to. |
| `preferred_language` | `English` | Member's preferred spoken language. |
| `contact_history` | `(no prior contact recorded)` | Prior outreach attempts, outcomes and recorded preferences. |

Example request body:

```json
{
  "member_id": "M-0048213",
  "member_consent_to_disclose": false,
  "care_gaps": "1. Annual wellness visit - last completed 2025-06-14, open.\n2. Diabetic eye exam - no claim in 2026, open.\n3. Diabetic foot exam - no claim in 2026, open.\n4. Colorectal cancer screening - exclusion recorded 2024-11-02."
}
```

The response is strict JSON with these fields:

| Field | Values |
| --- | --- |
| `member_id` | The member identifier. |
| `clinical_escalation` | `true` when the record reads as clinical urgency. No script is produced. |
| `route_to` | `coordinator`, `care_manager`, `no_outreach` |
| `ranked_gaps` | Array of `gap`, `priority` (`P1`, `P2`, `P3`, `P4`), `rule_applied`, `closeable_this_quarter` (boolean), and `adjustment` (the raise or lower applied, or `null`). |
| `outreach` | Object or `null`: `channel` (`call`, `sms`, `mail`, `portal`), `language`, `names_condition` (boolean), `live_script`, `voicemail_script`. |
| `ignored_fields` | Input fields the agent ignored, such as financial fields. |
| `notes` | Free-text notes. |

Priority levels follow the seed memory: `P1` is clinically time-bound and closeable this quarter, `P2` is an annual preventive gap with a booked-appointment path, `P3` is real but not time-bound this quarter or needs a clinician's decision first, and `P4` is a gap outreach cannot close.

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

For an agent that declares an external connector, authorize it after deployment with `vio connect <deployment-id> agent.vio`. This bundle declares none, so this step is not required.

## Make this yours

Replace the `care-gap-priority-rules` memory with your own gap taxonomy, attribution deadlines and privacy rails. The scope edge (the agent schedules a conversation and never practises medicine) is the safety boundary. Extend it, but do not shrink it.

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
