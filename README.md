# Sprint Invoice Workflow

Automates Oddball's sprint reporting and invoicing process using Claude Code, n8n workflows, and Slack.

The `/sprint-invoice` slash command in Claude Code walks you through the full end-of-sprint flow:

1. Collect sprint report URLs and confirm approvals
2. Email delivery reports to network contacts (via n8n)
3. Upload documents to SharePoint (manual — requires customer VPN)
4. Email SharePoint links to PO/Core team (via n8n)
5. Notify accounting to submit the invoice (via n8n)
6. Post confirmation to Slack (via Slack MCP)

Each step requires explicit confirmation before executing.

## Prerequisites

- **n8n instance** — self-hosted or cloud, with webhook triggers enabled
- **Claude Code** — with the `~/.claude/commands/` directory configured
- **Slack MCP** — connected in Claude Code (`mcp__claude_ai_Slack`)
- **n8n MCP** — connected in Claude Code (`mcp__claude_ai_n8n`)
- **Gmail/SMTP credentials** in n8n for sending emails
- **Customer VPN access** for manual SharePoint uploads

## n8n Workflow Setup

You must create these 3 workflows manually in the n8n UI. The n8n MCP can only execute existing workflows — it cannot create them.

> **Note:** SharePoint upload is a manual step (requires customer VPN) — there is no n8n workflow for it.

For each workflow below:
1. Create a new workflow in n8n with the specified name
2. Add a **Webhook** trigger node as the first node
3. Set the webhook method to **POST**
4. Add the processing nodes described
5. Activate the workflow
6. Copy the workflow ID from the n8n URL (the number after `/workflow/`) into `config.json`

---

### Workflow 1: `send-network-email`

**Purpose:** Email the delivery report package to network contacts.

**Webhook body schema:**
```json
{
  "contract_name": "VA CWF Holocron",
  "sprint_number": "Sprint 14",
  "delivery_report_url": "https://docs.google.com/...",
  "recipients": ["alice@example.com", "bob@example.com"]
}
```

**Nodes:**
1. **Webhook** (trigger) — receives the payload above
2. **Send Email** (Gmail or SMTP) — configure:
   - **To:** `{{ $json.recipients }}` (loop over array or join with commas)
   - **Subject:** `Delivery Report — {{ $json.contract_name }} — {{ $json.sprint_number }}`
   - **Body:** Include the delivery report URL and any standard language
3. **Respond to Webhook** — return:
```json
{ "success": true }
```

---

### Workflow 2: `send-po-links-email`

**Purpose:** Email SharePoint document links to the PO/Core team.

**Webhook body schema:**
```json
{
  "contract_name": "VA CWF Holocron",
  "sprint_number": "Sprint 14",
  "sharepoint_links": [
    { "name": "Sprint Report", "sharepoint_url": "https://..." },
    { "name": "Delivery Report", "sharepoint_url": "https://..." }
  ],
  "recipients": ["po@example.com", "cor@example.com"]
}
```

**Nodes:**
1. **Webhook** (trigger) — receives the payload above
2. **Send Email** (Gmail or SMTP) — configure:
   - **To:** `{{ $json.recipients }}`
   - **Subject:** `Sprint Documents — {{ $json.contract_name }} — {{ $json.sprint_number }}`
   - **Body:** List each document name with its SharePoint link
3. **Respond to Webhook** — return:
```json
{ "success": true }
```

---

### Workflow 3: `notify-accounting-email`

**Purpose:** Notify accounting to submit the invoice for the sprint.

**Webhook body schema:**
```json
{
  "contract_name": "VA CWF Holocron",
  "sprint_number": "Sprint 14",
  "sharepoint_links": [
    { "name": "Sprint Report", "sharepoint_url": "https://..." }
  ],
  "recipients": ["accounting@example.com"]
}
```

**Nodes:**
1. **Webhook** (trigger) — receives the payload above
2. **Send Email** (Gmail or SMTP) — configure:
   - **To:** `{{ $json.recipients }}`
   - **Subject:** `Invoice Ready — {{ $json.contract_name }} — {{ $json.sprint_number }}`
   - **Body:** Include contract/sprint info, SharePoint links, and instructions to submit the invoice
3. **Respond to Webhook** — return:
```json
{ "success": true }
```

---

## Config Setup

Copy the example config and fill in your values:

```bash
cp config.example.json config.json
```

`config.json` is gitignored — it contains your workflow IDs and email addresses.

### Slack Channel IDs

To find a Slack channel ID:
1. Open Slack in a browser
2. Navigate to the channel
3. The channel ID is in the URL: `https://app.slack.com/client/TXXXXX/CXXXXXXX` — the `C...` value is the channel ID
4. Or right-click a channel name → "Copy link" → extract the ID

```json
{
  "slack": {
    "po_cor_channel": "C0123456789",
    "accounting_channel": "C9876543210"
  }
}
```

### n8n Workflow IDs

After creating each workflow in n8n:
1. Open the workflow in the n8n editor
2. The URL will look like `https://your-n8n.com/workflow/42` — the number (`42`) is the workflow ID
3. Or use the n8n MCP: run `mcp__claude_ai_n8n__search_workflows` and find the IDs by name

```json
{
  "n8n_workflows": {
    "send_network_email": "42",
    "send_po_links_email": "43",
    "notify_accounting_email": "44"
  }
}
```

### Recipient Lists

Add email addresses for each recipient group:

```json
{
  "defaults": {
    "network_recipients": ["network-lead@example.com"],
    "po_core_recipients": ["po@va.gov", "cor@va.gov"],
    "accounting_recipients": ["accounting@oddball.io"]
  }
}
```

## Testing

### Dry-run the skill

1. In Claude Code, run `/sprint-invoice`
2. Provide test values when prompted (any contract name, sprint number, and URLs)
3. The skill will read `config.json` — if any value is still `"PLACEHOLDER"`, it will warn you before attempting that step
4. At each confirmation prompt, choose "no" or "skip" to walk through without executing

### Verify MCP connections

In Claude Code, confirm these tools are available:
- `mcp__claude_ai_n8n__search_workflows` — search n8n workflows
- `mcp__claude_ai_n8n__execute_workflow` — execute n8n workflows
- `mcp__claude_ai_Slack__slack_send_message` — send Slack messages

### End-to-end test

1. Create all 3 n8n workflows and fill in `config.json`
2. Run `/sprint-invoice` with real data
3. Confirm emails arrive, manually upload to SharePoint when prompted
4. Check the Slack channel for the confirmation message
