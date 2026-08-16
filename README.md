# MediLink AI Workflows

n8n workflow automation for MediLink AI — WhatsApp-driven hospital operations (patient admission/discharge, OT booking, queries, payments, and daily nursing/maintenance/canteen reporting).

MediLink AI Workflows automates day-to-day hospital operations over WhatsApp using n8n. Two webhook-triggered hub workflows (`Trigger Message Used.` and `Trigger Message Used (OT BOOKING)`) route incoming messages to sub-workflows covering patient admission and discharge, OT (operation theatre) booking, query raising/resolution, payment collection and deposits, and scheduled report generation (daily MO, nursing, canteen, maintenance, and supervisor reports) via AI agents and Google Sheets/Supabase integrations.

## Structure

All workflows live in [`workflows/`](workflows/) as n8n export JSON files, named `<n8n-workflow-id>-<workflow-name>.json`. Import them into an n8n instance via **Workflows → Import from File**.

### Entry points

- **`Trigger Message Used.`** — main WhatsApp webhook handler, routes to most sub-workflows (menus, admissions, discharge, OT booking, payments, queries, etc.)
- **`Trigger Message Used (OT BOOKING)`** — dedicated OT booking webhook handler
- Several report-generation workflows run independently on their own Schedule / Google Sheets triggers (e.g. `Daily report Morning/Afternoon/Night`, `canteen report generation`, `NURSING REPORT GENERATION`, `PAYMENT auto generated report`).

This repo excludes a few empty/unused placeholder exports (e.g. blank stub workflows and n8n's default demo sub-workflow) that carry no active logic.
