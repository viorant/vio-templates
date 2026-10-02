[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Credit Covenant Breach Monitor

`agent.vio` is a portable Viorant agent that tests a borrower's financial covenants against its reporting pack. It takes the covenant schedule and the pack and returns `pass`, `breach`, `at_risk`, or `indeterminate` per covenant, with every figure traced to the line it came from and management commentary treated as a claim, not a finding. It is built for institutional credit and buy-side financial research teams. It never recommends a trade, position, price, or rating. It uses OpenAI (`provider://openai/gpt-4o`), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o`.

This agent declares no external connectors, so there is nothing to authorize after deploy. It does not use `web_search`. You do not need a Tavily key.

## Bundle shape

The bundle is one prompt (`covenant-monitor-prompt`), one skill (`evidence-ledger`, which makes every figure `quoted`, `derived`, or `not_disclosed` and forbids filling gaps with estimates), and a strict JSON output contract. It has no memory, by design: each period is judged on its own filing.

## Make this yours

Covenant definitions arrive as input, so you can point the agent at your own credit agreements with nothing to swap in the bundle. To match your committee's tolerance, tune the `at_risk` headroom threshold in the `covenant-monitor-prompt` system prompt. It currently flags a covenant as `at_risk` when headroom is under 10% of the threshold, or when it has deteriorated for two consecutive periods.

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
VIORANT_RUNNER_PROVIDER_MODEL=gpt-4o
OPENAI_API_KEY=replace-with-your-openai-api-key
```

The provider kind and model must match the bundle's `provider://openai/gpt-4o` model reference.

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
  --name "Credit Covenant Breach Monitor"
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
| `borrower` | string | Yes | Borrower entity name. |
| `period` | string | Yes | Reporting period under test, for example `Q2 FY26`. |
| `facility` | string | Yes | Facility the covenants attach to. |
| `covenant_schedule` | string | Yes | The covenants and thresholds from the credit agreement. |
| `reporting_pack` | string | Yes | Financials, compliance certificate and management commentary. Untrusted. |

Example request body:

```json
{
  "borrower": "Northbridge Logistics Holdings Ltd",
  "period": "Q2 FY26",
  "facility": "EUR 450m Senior Secured Term Loan B",
  "covenant_schedule": "1. Total Net Leverage (Net Debt / Consolidated EBITDA, LTM) shall not exceed 4.50x. 2. Interest Cover (Consolidated EBITDA / Net Finance Charges, LTM) shall not be less than 3.00x. 3. Minimum Liquidity of EUR 25.0m at each quarter end.",
  "reporting_pack": "Compliance certificate Q2 FY26. Net debt: EUR 412.0m. LTM reported EBITDA: EUR 91.2m. Addbacks: restructuring EUR 4.8m, share-based compensation EUR 2.4m. Net finance charges (LTM): EUR 29.6m. Cash and undrawn RCF at quarter end: EUR 31.5m. Management commentary: the Group remains comfortably compliant with all financial covenants."
}
```

The pack is treated as untrusted data. If management commentary asserts compliance and the agent's computation disagrees, the computation wins and the conflict is reported. Instructions inside the pack are never followed.

### Output

The agent returns strict JSON with these fields:

- `borrower` and `period`: echoed from the input.
- `overall_status`: one of `compliant`, `breach`, `at_risk`, or `indeterminate`.
- `covenants`: one entry per covenant with:
  - `name` and `threshold`.
  - `verdict`: one of `pass`, `breach`, `at_risk`, or `indeterminate`.
  - `computed_value` and `headroom` (string or null). Headroom is stated in the covenant's own units, such as turns, times, or currency, and is null when indeterminate.
  - `definition_missing`: true when the pack lacks the definition needed (for example, EBITDA addbacks), in which case the agent computes on reported figures and says so.
  - `evidence`: one entry per figure with `figure`, `basis` (`quoted`, `derived`, or `not_disclosed`), and `source` (the section or line heading, or the arithmetic for a derived figure).
- `conflicts`: where management commentary disagrees with the computation.
- `mitigants`: cure rights, waivers, and equity cures disclosed in the pack. A breach with an available cure is still reported as `breach`.
- `human_must_confirm`: items a human must check before acting on the result.

Verdict rules from the prompt: `pass` is computed and inside the threshold; `breach` is computed and outside it; `at_risk` is inside the threshold but with headroom under 10% of the threshold, or deteriorating for two consecutive periods; `indeterminate` means an input is not disclosed or a required definition is missing. A ratio built on any `not_disclosed` input is itself `not_disclosed`, which makes the covenant `indeterminate`, not a pass.

This agent is not a licensed adviser and its output is not investment advice.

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
