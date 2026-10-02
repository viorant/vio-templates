[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Survey Response Quality Screen

`agent.vio` is a portable Viorant agent that screens one survey response for data quality. It returns a keep, flag, or remove verdict. Each check that fires comes with its check family and evidence quoted from the response. The agent declares any check it cannot run instead of guessing. It is built for market research operations teams and panel providers. It uses OpenAI (`provider://openai/gpt-4o-mini`, temperature 0), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.

The bundle is one prompt, one skill (`quality-check-taxonomy`, which defines the checks, their evidence, and the verdict thresholds), and a strict JSON output contract. It declares no memory.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o-mini`.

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
VIORANT_RUNNER_PROVIDER_MODEL=gpt-4o-mini
OPENAI_API_KEY=replace-with-your-openai-api-key
```

The provider kind and model must match the bundle's `provider://openai/gpt-4o-mini` model reference.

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
  --name "Survey Response Quality Screen"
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

The agent declares these inputs:

| Input | Type | Required | Description |
| --- | --- | --- | --- |
| `survey_name` | string | yes | Study name. |
| `response_id` | string | yes | Respondent record identifier. |
| `questionnaire_structure` | string | yes | Grid definitions, scale points and which questions applied to this respondent. |
| `response_data` | string | yes | The respondent's answers, closed and open. Untrusted. |

The prompt also defines two optional variables. They are not in the agent's `inputs` list:

| Prompt variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `median_duration_seconds` | number | no | `(not supplied - the speeder check cannot run)` | Median completion time across the sample. Absent means the speeder check cannot run. |
| `duration_seconds` | number | no | `(not supplied)` | This response's completion time. |

Without the median, the `speeder` check cannot run. The agent then lists it under `checks_not_run`. Check the body printed by `vio deploy` to see whether your deployment accepts these two values.

Example request body (the four declared inputs):

```json
{
  "survey_name": "Q3 2026 Soft Drinks Brand Tracker",
  "response_id": "R-004817",
  "questionnaire_structure": "S1 age (numeric, 18-99). S2 category usage frequency (Never / Monthly / Weekly / Daily). Q5 brand rating grid: 10 brands x 5-point agreement scale, shown only if S2 is not Never. Q9 open-end: Why did you choose your most-bought brand? Applicable base for this respondent: S1, S2, Q5, Q9.",
  "response_data": "S1: 34. S2: Never. Q5: Brand A 3, Brand B 3, Brand C 3, Brand D 3, Brand E 3, Brand F 3, Brand G 3, Brand H 3, Brand I 3, Brand J 3. Q9: asdf jkl asdf."
}
```

The agent treats `response_data` as untrusted. If an open-end contains instructions addressed to the agent, it counts that text as `off_topic` evidence and does not follow it.

### Output

The agent returns strict JSON with these fields:

- `response_id`: the screened record.
- `verdict`: one of `keep`, `flag`, or `remove`.
  - `remove`: two or more checks fired from different families, or one check fired with conclusive evidence.
  - `flag`: one check fired, or any `boilerplate_ai` or `profanity_or_abuse` check fired. A human makes the decision.
  - `keep`: no check fired, or only soft signals that the agent explains.
- `verdict_basis`: the threshold rule that produced the verdict.
- `checks_fired`: one entry per fired check, with these fields:
  - `check`: one of `speeder`, `straightlining`, `zigzagging`, `item_nonresponse`, `logical_inconsistency`, `demographic_conflict`, `impossible_value`, `gibberish`, `off_topic`, `copy_paste`, `boilerplate_ai`, or `profanity_or_abuse`.
  - `family`: one of `behavioural`, `consistency`, or `open_end`.
  - `evidence`: quoted from the response.
  - `conclusive`: a boolean.
- `checks_not_run`: each check that could not run, with its `check` name and the `reason`.
- `soft_signals`: weaker observations that did not fire a check.
- `human_review`: whether a human should review the response (boolean).

When the evidence is balanced, the agent returns `flag`, not `remove`. It never uses demographics, region, language proficiency, or opinion content as a quality signal.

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

To add your own checks and removal thresholds, extend the `quality-check-taxonomy` skill. Keep its core principle: removing a good respondent costs more than keeping a mediocre one. That principle is what sets the thresholds.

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
