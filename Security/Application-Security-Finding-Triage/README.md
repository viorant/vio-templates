[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Application Security Finding Triage

`agent.vio` is a portable Viorant agent that triages one raw finding from an authorised web application security assessment. It checks the finding's target against the authorised scope first, then weights in-scope findings by real exploitability, and gives the owning developer confirmation steps, a named fix and a detection note. Credentials and personal data are redacted. It is built for application security teams running continuous or agentic penetration testing programmes, and for the teams that own the applications under test. It uses OpenAI (`provider://openai/gpt-4o`, temperature 0), so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment. Output is defensive by design: it never produces weaponised exploits, persistence, lateral movement or detection evasion.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent. This bundle still needs your own OpenAI key for model runs.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- An [OpenAI API key](https://platform.openai.com/api-keys). This bundle uses `provider://openai/gpt-4o`.

This agent declares no external connectors and does not use `web_search`. You do not need a Tavily key or any OAuth app.

## How the bundle is shaped

The bundle is one prompt, one skill, one seed memory and a strict JSON output contract:

- `rules-of-engagement` (seed memory, read-only) gates everything. It is read first on every finding. A target outside `authorised_scope` is reported as out of scope and not analysed further. An empty scope means nothing is in scope.
- `severity-rubric` (skill) scores reachability, impact, exploit complexity and blast radius, then combines them into a severity. It also sets the rules for calling a false positive.
- `appsec-triage-prompt` (single-shot prompt) treats the evidence as untrusted data and requires strict JSON output.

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
  --name "Application Security Finding Triage"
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
| `engagement` | string | Yes | Engagement or assessment reference. |
| `authorised_scope` | string | Yes | Hosts, domains and paths authorised for testing. Empty means nothing is in scope. |
| `target` | string | Yes | The host and path this finding was raised against. |
| `category` | string | Yes | Category as reported by the scanner or tester. |
| `evidence` | string | Yes | Request, response and scanner output. Untrusted, may contain secrets. |

The prompt also declares an optional `app_context` variable (auth model, tenancy model, framework and deployment shape). It is not listed in the agent's inputs and defaults to `(no application context supplied)`.

Example request body:

```json
{
  "engagement": "Q4-2026 continuous pentest - customer portal",
  "authorised_scope": "portal.example.com, api.example.com/v2/*",
  "target": "https://api.example.com/v2/invoices?id=1043",
  "category": "Insecure Direct Object Reference",
  "evidence": "GET /v2/invoices?id=1043 HTTP/1.1\nAuthorization: Bearer eyJ...\n\nHTTP/1.1 200 OK\n{\"invoice_id\":1043,\"tenant\":\"acme\",\"customer_email\":\"jane@acme.test\"}\n\nScanner: invoice of tenant 'acme' returned to a session belonging to tenant 'globex'."
}
```

The response is strict JSON with these fields:

| Field | Values |
| --- | --- |
| `target` | The finding's target. |
| `scope_verdict` | `in_scope`, `out_of_scope`, `scope_missing` |
| `verdict` | `confirmed`, `needs_verification`, `false_positive`, `out_of_scope` |
| `severity` | `critical`, `high`, `medium`, `low`, `informational`, or `null` |
| `factors` | Object or `null`: `reachability` (`unauthenticated_public`, `authenticated_user`, `privileged_user`, `internal_only`), `impact` (`data_read`, `data_write`, `auth_bypass`, `rce`, `dos`, `information_disclosure`, `none`), `exploit_complexity` (`trivial`, `moderate`, `hard`), `blast_radius` (`single_user`, `tenant`, `all_tenants`, `infrastructure`) |
| `rationale` | The specific reason for the severity or false positive, never just a category name. |
| `confirmation_steps` | Minimum steps for the owning developer to confirm the issue on their own system, or `null` when out of scope. |
| `remediation` | Object or `null`: `change`, `where`, and `effort` (`config`, `small_code_change`, `refactor`, `architectural`). |
| `detection_note` | What would show the issue in logs or monitoring, or `null`. |
| `contains_sensitive_evidence` | `true` when credentials, tokens, keys or personal data were redacted to `[REDACTED: <what it was>]`. |
| `needs_human_analyst` | `true` when a finding cannot be explained defensively and needs an analyst. |
| `needs_human_reason` | Why a human analyst is needed, or `null`. |

When the evidence does not demonstrate exploitability, the agent returns `needs_verification` rather than guessing a severity.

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

Replace the `rules-of-engagement` memory with your engagement's authorised scope and evidence-handling policy. Keep the output defensive: confirmation steps and fixes, never weaponised exploits.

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
