# Viorant Course Deadline Extractor

Extract dated course deliverables from named syllabi and announcements.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Google Drive if the evidence lives in that service.

## Output

Capture assignments, exams and required submissions with date, time, timezone, course and source. Prefer newer explicit revisions when supported by dates and flag conflicting entries. Keep dates with unclear years or timezones as tentative. Return a sorted deadline table.

## Connector setup

Use a Google Drive account with read access to the named evidence. Configure the OAuth client requested by `vio connect` before staging authorization. Stage the account and confirm that it exposes the declared tools before deploying.

```bash
vio connect google-drive
vio validate agent.vio --check-tools
```

Declared tools: `read_file_content`.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Extract deadlines from syllabus Drive file ID FILE456 and reconcile the instructor note that moves the first quiz to October 12."
}
```
