[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# Blog Generator

`agent.vio` is a portable Viorant agent that turns a blog brief into a publish-ready SEO article. It uses Gemini and runs a five-stage workflow: draft, E-E-A-T enhancement, fact-checking, final editing, and SEO packaging.

This guide shows how to validate the bundle and deploy it to Viorant Cloud with the `vio` CLI.

## Prerequisites

- A free [Viorant account](https://sentinel.viorant.ai). Free accounts include credits for deploying and testing the agent.
- [Node.js 22](https://nodejs.org/) (`node --version` should print `v22.x`).
- `vio` 1.0.0 or later.
- A Google Gemini API key. This bundle uses `provider://gemini/gemini-pro-latest`, so it is a bring-your-own-key (BYOK) deployment rather than a Viorant credits deployment.
- A [Tavily API key](https://tavily.com). Viorant Tools provides the agent's built-in `web_search`, which is powered by Tavily.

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

## 3. Configure Gemini and Tavily credentials

This directory is an initialized Viorant Space. Its credentials belong in the existing, git-ignored `.vio/` directory and are loaded automatically by `vio deploy`.

Add the Gemini provider settings to `.vio/.env.provider`:

```dotenv
VIORANT_RUNNER_PROVIDER_KIND=gemini
VIORANT_RUNNER_PROVIDER_MODEL=gemini-pro-latest
GOOGLE_GENERATIVE_AI_API_KEY=replace-with-your-gemini-api-key
```

Add the Tavily key used by the built-in `web_search` tool to `.vio/.env.connectors`:

```dotenv
VIORANT_RUNNER_SEARCH_API_KEY=replace-with-your-tavily-api-key
```

Edit these files yourself and do not paste their values into prompts, logs, or documentation. Do not add either API key to `agent.vio` or commit the `.vio/` directory to source control. The provider kind and model must match the bundle's `provider://gemini/gemini-pro-latest` model reference.

`web_search`, `web_fetch`, and `current_time` are already supplied by Viorant Tools. Tavily is not a separate connector declaration in this bundle: `.vio/.env.connectors` supplies the deployed built-in `web_search` tool with `VIORANT_RUNNER_SEARCH_API_KEY`. `web_fetch` and `current_time` do not need keys.

## 4. Validate the bundle

From this directory, run:

```bash
vio validate agent.vio
```

Validation is local and does not require sign-in or network access. Do not deploy until it exits successfully.

### Current validation status

With `vio` 1.0.0, this copy of `agent.vio` currently fails validation. The prompt variables have defaults, but the same names are also declared as optional agent inputs without defaults. The validator reports this for `topic`, `postIdea`, `mainKeyword`, `secondaryKeywords`, `searchIntent`, `toneOfVoice`, `pointOfView`, `formality`, `callToAction`, `language`, `targetCountry`, `size`, `faq`, `linksPerH2`, `knowledgeBase`, and `sitemapUrl`.

The validator's recommended repair is to keep those values only as prompt variables—where their defaults already exist—and remove their duplicate entries from the agent artifact's `content.inputs` list. If you edit the bundle, its recorded artifact digests become stale. Repair and recheck them with:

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
  --name "Blog Generator"
```

Deploying creates an internet-reachable service, counts against your plan's agent limit, and securely sends the Gemini and Tavily keys to the deployment.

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

The blog brief supports these string values:

| Input | Purpose | Bundled default |
| --- | --- | --- |
| `topic` | Article subject | New Chinese law regarding human/AI likeness and its impact |
| `postIdea` | Proposed angle | `No idea` |
| `mainKeyword` | Primary SEO keyword | `Chinese AI law` |
| `secondaryKeywords` | Supporting keywords | `Humanlike chatbot` |
| `searchIntent` | Article type or intent | `Informational` |
| `toneOfVoice` | Desired tone | `Professional` |
| `pointOfView` | Editorial perspective | `High risk` |
| `formality` | Formality/style | `Direct` |
| `callToAction` | Desired CTA | `None` |
| `language` | Output language | `English` |
| `targetCountry` | Localization target | `US` |
| `size` | Target word count | `1000` |
| `faq` | Whether to include an FAQ | `yes` |
| `linksPerH2` | Target link density | `4` |
| `knowledgeBase` | Grounding source | `None` |
| `sitemapUrl` | Internal-link sitemap | `None` |
| `outline` | Optional article outline | `None` |
| `client` | Client name | `Viorant` |

The response is final Markdown with YAML front matter, SEO metadata, the article body, and image placeholders.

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

`vio connect` opens the connector's authorization flow and pushes the resulting credentials to the deployment, reading any required connector credentials from `.vio/.env.connectors`. It is a subcommand-only operation and has no interactive-shell `/connect` equivalent. This step is not required for this bundle's built-in Viorant Tools; its Tavily key is supplied through `.vio/.env.connectors` during deployment.

## Editing the bundle later

Every artifact in a `.vio` file has a digest. After changing a prompt, skill, agent, or memory body, always run:

```bash
vio digest agent.vio --fix
vio validate agent.vio
```

Then deploy the updated bundle again. The CLI automatically reuses the credentials stored in `.vio/.env.provider` and `.vio/.env.connectors`.

## CLI documentation

- [Install the CLI](https://docs.viorant.ai/cli/install)
- [Interactive shell](https://docs.viorant.ai/cli/shell)
- [Validate a `.vio` file](https://docs.viorant.ai/cli/validate)
- [Deploy an agent](https://docs.viorant.ai/cli/deploy)
- [Built-in Viorant Tools](https://docs.viorant.ai/connectors/built-in-tools)

## Author

Created by [Vivien Roggero](https://viorant.ai).

## License

`agent.vio` and the accompanying files are available under the [MIT License](LICENSE.md).
