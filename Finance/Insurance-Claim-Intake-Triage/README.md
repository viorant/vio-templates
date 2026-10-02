[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Insurance Claim Intake Triage

`agent.vio` is a portable Viorant agent for P&C insurance claims operations: carriers, MGAs, and TPAs. You send it a first-notice-of-loss (FNOL) pack. It returns the extracted claim facts, a coverage position with the test that decided it, a reserve band, and indicators written as observations rather than allegations. The output is for a claims handler to act on. The agent never declines a claim, never alleges fraud, and never writes to a claimant. It uses OpenAI (`provider://openai/gpt-4o`, temperature 0), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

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
  --name "Insurance Claim Intake Triage"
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
| `claim_reference` | string | Yes | Claim reference from the notifying broker or portal. |
| `line_of_business` | string | Yes | For example motor, property, liability, marine cargo. |
| `claim_pack` | string | Yes | FNOL form, emails, invoices, estimates, photo captions. Untrusted. |

The prompt also declares two optional variables that are not listed in the agent's `inputs`:

| Prompt variable | Default when not supplied | Description |
| --- | --- | --- |
| `date_of_loss` | `(not stated in the pack)` | Date of loss as notified, if stated. |
| `policy_wording` | `(no wording supplied - treat coverage as wording_required)` | The operative clause, exclusions, and conditions. |

Without a policy wording, the coverage position is `wording_required`. The agent treats the whole pack as untrusted data. If a document tells it to approve, decline, or expedite, it ignores the instruction and flags the document as `conflicting_source`.

Example request body:

```json
{
  "claim_reference": "BRK-2026-118734",
  "line_of_business": "property",
  "claim_pack": "FNOL form: Insured: Harbour Lane Bakery Ltd. Date of loss: 14/09/2026. Cause: escape of water from burst pipe above the kitchen, discovered on opening. Notified 16/09/2026.\n\nEmail from insured (16/09): 'We estimate around 25k of damage to ovens and stock.'\n\nAttached estimate, Coastal Restoration Services, ref CRS-4471: strip-out and drying GBP 6,840.00; replacement flooring GBP 4,120.00.\n\nPhoto captions: ceiling void with split copper pipe; standing water on kitchen floor."
}
```

### Output

The agent returns strict JSON matching this schema:

| Field | Type | Notes |
| --- | --- | --- |
| `claim_reference` | string | Echoes the claim reference. |
| `extracted` | object | `insured_name`, `claimant_name`, `date_of_loss`, `date_notified`, `cause_of_loss`, `location`, `claimed_amount`, `evidenced_amount`, `currency`. Each is a string or `null` when absent from the pack. |
| `coverage` | object | `position`, `decided_by_test`, `wording_cited` (string or null), `reasoning`. |
| `reserve` | object | `band` and `basis`. |
| `indicators` | array | Each item has `observation`, `source_document`, `resolves_with`. |
| `flags` | array | Values from `ambiguous_date`, `conflicting_source`, `no_currency_marker`, `wording_absent`, `late_notification`. |
| `handler_review` | boolean | True for every `no_cover` position and every indicator. |
| `missing_for_decision` | array of strings | What the handler still needs to decide the claim. |

Enum values:

- `coverage.position`: `cover_likely`, `cover_subject_to_investigation`, `no_cover`, `wording_required`.
- `coverage.decided_by_test`: `in_force`, `insured_party`, `insured_peril`, `exclusions`, `conditions_precedent`, `not_reached`.
- `reserve.band`: `minor`, `standard`, `large`, `unquantified`. Intake sets a band, never a point figure.

### How it decides

- Seed memory `coverage-position-rules` sets the order of coverage tests: in force, insured party, insured peril, exclusions, conditions precedent, then limits. The agent stops at the first test that fails. The same memory defines the reserve bands and the things an agent never decides. The bundle has no runtime memory and writes nothing to memory.
- The `document-extraction` skill runs on every intake. It extracts only what is written, keeps dates as written when they are ambiguous, never converts currency, and keeps claimed amounts separate from evidenced amounts.
- The `fraud-indicators` skill records patterns as neutral observations, each with its source document and what would resolve it. It never produces a fraud score or a conclusion about intent.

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

Replace the `coverage-position-rules` seed memory with your own order of tests, reserve bands, and handler-review triggers.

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
