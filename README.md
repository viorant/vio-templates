[![Viorant](https://raw.githubusercontent.com/viorant/vioformat/refs/heads/main/VioBanner.png)](https://viorant.ai)

# vio-templates

A library of ready-to-deploy [Viorant](https://viorant.ai) agents. Each agent is a portable `agent.vio` bundle with its own README and license. Agents are grouped by use case, and `repository.json` indexes all of them so a website, the `vio` CLI or a hub can search the library and fetch an agent.

## Layout

```text
vio-templates/
├── repository.json            # machine-readable index of every agent
├── README.md
└── <Category>/                # one folder per use case, no spaces
    └── <Agent-Name>/
        ├── agent.vio          # the bundle
        ├── README.md          # prerequisites, credentials, deploy and call steps
        └── LICENSE.md         # MIT
```

Folder names never contain spaces. Words are joined with `-`.

## Agents

| Category | Agent | What it does |
| --- | --- | --- |
| Compliance | [Regulatory Circular Impact Router](Compliance/Regulatory-Circular-Impact-Router) | Splits a regulatory circular into obligations, classifies them binding or directory, and routes them to internal controls. |
| Customer-Support | [Code-Switched Voice Turn Handler](Customer-Support/Code-Switched-Voice-Turn-Handler) | Handles one lossy voice transcript and replies with a short utterance that survives a dropped line. |
| Customer-Support | [Multilingual Farmer Advisory](Customer-Support/Multilingual-Farmer-Advisory) | Answers farmers in their own language and escalates when a safe answer needs a dose, a vet or a doctor. |
| Engineering | [Daily Standup Agent](Engineering/Daily-Standup-Agent-Bishal) | Writes a daily standup from Jira and posts it to Slack. |
| Engineering | [Day Work Plan](Engineering/Day-Work-Plan) | Builds the previous working day's update from Jira, Confluence, Slack and GitHub, and posts it to Slack. |
| Engineering | [Slack Engineering Summary](Engineering/Slack-Engineering-Summary) | Summarises the engineering Slack channel and saves it to Notion. |
| Engineering | [Standup Updates](Engineering/Standup-Updates) | Turns standup notes from Google Drive into one grouped Slack post. |
| Engineering | [Weekly Release Recap](Engineering/Weekly-Release-Recap) | Compares what was planned, what shipped and whether usage moved. |
| Finance | [Credit Covenant Breach Monitor](Finance/Credit-Covenant-Breach-Monitor) | Checks a reporting pack against covenants, with every figure traced to its source. |
| Finance | [Insurance Claim Intake Triage](Finance/Insurance-Claim-Intake-Triage) | Extracts claim facts, gives a coverage position and a reserve band, and records fraud indicators as observations. |
| Healthcare | [Care-Gap Outreach Prioritiser](Healthcare/Care-Gap-Outreach-Prioritiser) | Ranks open care gaps into a call list with a compliant script, or escalates clinically. |
| Marketing | [Blog Post Generator](Marketing/Blog-Post-Generator) | Turns a brief into a publish-ready SEO article in five stages. |
| Operations | [Industrial Anomaly Triage](Operations/Industrial-Anomaly-Triage) | Gives a plant anomaly a severity call and a schedulable maintenance work order. |
| Productivity | [Granola to Notion Agent](Productivity/Granola-to-Notion-Agent-Bishal) | Copies new Granola meeting transcripts into a Notion database without duplicates. |
| Research | [Survey Response Quality Screen](Research/Survey-Response-Quality-Screen) | Screens a survey response as keep, flag or remove, with quoted evidence. |
| Sales | [Lead Scraper](Sales/Lead-Scraper) | Turns a plain lead request into an Apify scrape and saves the leads to Notion. |
| Sales | [RFP Compliance Matrix](Sales/RFP-Compliance-Matrix) | Builds a cited compliance matrix and a bid or no-bid call from a tender. |
| Security | [Application Security Finding Triage](Security/Application-Security-Finding-Triage) | Triages one security finding with a scope gate, a severity, a fix and a detection note. |

## Use an agent

1. Pick an agent folder and read its `README.md`. It lists the model provider, API keys, connectors and any values you must edit first.
2. Install the CLI and sign in, as described in each README.
3. From the agent folder, validate and deploy:

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Most agents are bring-your-own-key (BYOK), so you need a key for the provider named in the agent's README. Agents that declare connectors (Slack, Jira, Notion and others) also need `vio connect <deployment-id> agent.vio` after deploy.

Some agents have known gaps, such as undeclared connectors or unfilled placeholders. Each README lists them under "Known gaps" or "Before you deploy".

## repository.json

`repository.json` is the search index. It has a `schema_version` and an `agents` array. Each entry has these fields:

| Field | Description |
| --- | --- |
| `uid` | The agent's `manifest.id` from its `agent.vio`. Unique and stable. |
| `name` | Display name. |
| `description` | One-sentence summary, written for search results. |
| `category` | Use-case category. Matches the top-level folder name. |
| `directory` | Path to the agent folder from the repository root. The bundle is `<directory>/agent.vio`. |
| `created` | `manifest.created` from the `agent.vio`, in ISO 8601. |
| `author` | Always `Viorant`. |
| `sha` | SHA-256 of `agent.vio`, as lowercase hex. Clients use it to verify a download. |

Example entry:

```json
{
  "uid": "rfp-compliance-matrix",
  "name": "RFP Compliance Matrix",
  "description": "Builds a cited compliance matrix and an honest bid or no-bid call from a tender and a capability pack.",
  "category": "Sales",
  "directory": "Sales/RFP-Compliance-Matrix",
  "created": "2026-09-23T00:00:00.000Z",
  "author": "Viorant",
  "sha": "<sha256 of agent.vio>"
}
```

## Adding or changing an agent

1. Put the agent in `<Category>/<Agent-Name>/` with `agent.vio`, `README.md` and `LICENSE.md`. Use an existing category when one fits.
2. After any edit to `agent.vio`, run `vio digest agent.vio --fix` and `vio validate agent.vio`.
3. Add or update the entry in `repository.json`. Recompute `sha` whenever `agent.vio` changes, because every edit invalidates it:

```bash
shasum -a 256 <directory>/agent.vio
```

4. Never commit credentials. The `.vio/` folder an agent creates locally holds `.env.provider` and `.env.connectors`, and it must stay out of source control.

## License

Each agent is available under the [MIT License](Marketing/Blog-Post-Generator/LICENSE.md), copyright Viorant Inc. A copy sits in every agent folder.
