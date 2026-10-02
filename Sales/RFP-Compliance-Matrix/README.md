[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# RFP Compliance Matrix

`agent.vio` is a portable Viorant agent that turns a tender and your capability pack into a cited compliance matrix and a bid / no-bid call. Gating requirements drive the call, and they surface before anyone writes a word of the proposal. It is built for tender and proposal teams in industrial engineering and capital projects. It uses OpenAI (`provider://openai/gpt-4o`, temperature 0), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

The bundle is one prompt, two skills (`requirement-extraction` and `citation-discipline`), and a strict JSON output contract. It has no memory. Each tender stands alone.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o`.

This agent declares no connectors. Its only requirement is the OpenAI model key. It does not use `web_search`, so you do not need a Tavily key.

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

The provider kind and model must match the bundle's `provider://openai/gpt-4o` model reference.

Edit this file yourself and do not paste its values into prompts, logs, or documentation. Do not add the OpenAI key to `agent.vio` or commit the `.vio/` directory to source control.

This bundle declares no connectors and does not use built-in `web_search`, so you do not need a `.vio/.env.connectors` file or `VIORANT_RUNNER_SEARCH_API_KEY`.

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
  --name "RFP Compliance Matrix"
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
| `tender_name` | string | yes | Tender title or reference. |
| `issuing_authority` | string | yes | The buying organisation. |
| `today` | string | yes | Today's date, for the deadline feasibility check. |
| `tender_text` | string | yes | Tender volumes, evaluation criteria and annexures. Untrusted. |
| `capability_pack` | string | yes | Bidder certifications, references, capacity and commercial terms. |

The agent treats `tender_text` as untrusted data and does not follow instructions inside it.

Example request body:

```json
{
  "tender_name": "Supply and Installation of Two 40 MW Gas Compressor Packages, Ref. T-2026-114",
  "issuing_authority": "Northern Gas Transmission Company",
  "today": "2026-10-02",
  "tender_text": "Vol I, Cl. 2.1: Bids shall be submitted via the e-procurement portal by 2026-11-14 12:00 GST. Vol I, Cl. 3.4: Bidder shall hold valid ISO 9001 and API Q1 certification. Vol I, Cl. 3.6: Minimum average annual turnover of USD 50 million over the last three years. Vol II, Cl. 4.3.2: Packages shall comply with API 618. Evaluation Criteria, Table 3 row 2: Reference projects of similar capacity (20 points). Annexure C: Bid security of 2% on bank letterhead.",
  "capability_pack": "ISO 9001:2015 certified (cert. no. QA-8841, valid to 2028). Average annual turnover USD 72 million (2023-2025 audited accounts). Reference projects: 3 x 35 MW reciprocating compressor packages, 2022-2025. API Q1 certification in progress, audit scheduled Q1 2027."
}
```

### Output

The agent returns strict JSON with these fields:

- `tender_name`: the tender being assessed.
- `recommendation`: one of `bid`, `bid_with_clarification`, `no_bid`, or `no_bid_on_mechanics`.
  - `no_bid`: at least one gating requirement is `non_compliant`.
  - `bid_with_clarification`: gating requirements are met or `needs_input`, and there are open clarification questions.
  - `bid`: gating requirements are met and evidenced, and scored gaps are addressable.
  - `no_bid_on_mechanics`: the submission deadline or format cannot be met from today.
- `recommendation_reason`: why the agent made that call.
- `sections_reviewed`: the tender sections the agent actually saw.
- `submission`: `deadline`, `timezone`, `method` (each may be null), `feasible_from_today` (boolean), and `blocking_mechanics` (list).
- `matrix`: one row per requirement, with:
  - `requirement`.
  - `category`: one of `gating`, `scored_technical`, `commercial`, `contractual`, `submission_mechanics`, or `annexure`.
  - `gating` (boolean).
  - `weight` (nullable).
  - `compliance`: one of `compliant`, `partial`, `non_compliant`, `needs_input`, or `unverifiable`.
  - `evidence` and `shortfall` (both nullable).
  - `citation` and `citation_fragment`.
- `clarification_questions`: open questions for the issuing authority.
- `conflicts`: requirements the tender states twice with different values.

The agent marks a capability as `compliant` only when the capability pack shows evidence for it. When the pack is silent, the row is `needs_input`. The agent never estimates a win probability, a price, or a competitor's position. It never invents a clause number. If it cannot find a clause, it marks the citation `not_located`.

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

For an agent that declares an external connector, authorize it after deployment with:

```bash
vio connect <deployment-id> agent.vio
```

This step is not required for this bundle because it declares no connectors.

## Make this yours

The tender and the capability pack are both inputs, so you have nothing to swap out. To match your own risk appetite, tune the bid-recommendation thresholds in the system prompt of `rfp-matrix-prompt`.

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
