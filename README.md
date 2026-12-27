# Mira: AI Project Intelligence Assistant

Mira is an n8n workflow that turns project files into plans, risk assessments,
status reports and milestone alerts. Capstone project for the Nexora / ABCDE Ltd. brief.

## Architecture

Router pattern: an Orchestrator sends each request to one specialist.

```
Chat -> Start Timer -> Orchestrator
  planner    -> Planner
  risk       -> Risk Assessor
  status     -> Status Reporter
  milestone  -> Milestone Tracker   (extended capability)
  needs_info -> Needs Info (asks for details)
-> Build Trace -> Langfuse -> Reply
```

## Tools

- n8n (workflow)
- Gemini 3.5 Flash-Lite (routing and writing)
- JavaScript Code nodes (counts, dates, flags)
- Langfuse (tracing)
- GitHub raw files (data source)

## Setup

1. Import `mira_workflow.json` into n8n.
2. Create a Google Gemini credential and select it in every Gemini node.
3. Create a Basic Auth credential for Langfuse (public key as user, secret key as password).
4. If your Langfuse account is in the US region, change the URL to `us.cloud.langfuse.com`.
5. Check that the HTTP Request nodes point to your copies of the data files.
6. Open the chat and ask, for example, `What are the top 3 risks for the ABCDE Ltd project?`

## Data files

`project_description.txt`, `project_timeline.csv`, `project_risks.csv`,
`sample_task_board.csv`

## Assumptions

- Report date: 24 April 2026
- Project start: 30 March 2026
- Tasks are linked to timeline phases by due date

## Testing

All 12 baseline tests passed. Details are in the Q2 write-up.

## Known limitations

- Token counts are not captured in traces.
- The report date is fixed.
- The task board is a CSV file, not a live API.
- Outputs need PM review before sharing.
