---
name: sprint-invoice
description: Orchestrate Oddball's sprint reporting and invoicing workflow
---

# Sprint Invoice Workflow

You are orchestrating Oddball's sprint reporting and invoicing workflow. Follow each step sequentially, confirming with the user before any external action.

## Setup

First, read the configuration file:

```
Read file: /Users/robwilkinson/dev/pm-workflow/config.json
```

Store the config values for use throughout this workflow.

## Step 1: Collect Inputs

Ask the user for the following information (accept as arguments if already provided: $ARGUMENTS):

1. **Contract name** (e.g., "VA CWF Holocron")
2. **Sprint number** (e.g., "Sprint 14")
3. **Sprint Report URL(s)** — Google Doc/Sheet links for the sprint report
4. **Manpower/GFE Report URL** — Google Sheet link
5. **Are all reports approved?** (yes/no — do not proceed unless yes)

Summarize the collected inputs and ask the user to confirm they are correct before proceeding.

## Step 2: Delivery Report

Ask the user:
- **Delivery Report Google Doc URL** — the compiled delivery report document
- **Falfurrias Report link** (if applicable, otherwise skip)

Confirm these URLs are correct.

## Step 3: Send to Network

**Action:** Trigger the n8n "send-network-email" workflow to email the delivery report package to network contacts.

Before executing, show the user:
- Recipients (from `config.json` → `defaults.network_recipients`)
- Documents being sent
- Ask: "Ready to send delivery report to network contacts? (yes/no)"

Execute using n8n MCP:
```
Use tool: mcp__claude_ai_n8n__execute_workflow
- workflow_id: (from config.json → n8n_workflows.send_network_email)
- payload: {
    "contract_name": "<contract>",
    "sprint_number": "<sprint>",
    "delivery_report_url": "<url>",
    "recipients": <network_recipients from config>
  }
```

Report the result. If it fails, show the error and ask if the user wants to retry or skip.

Mark: ✅ Step 3 complete (or ⏭️ skipped)

## Step 4: Upload to SharePoint (Manual)

**This step requires VPN access to the customer network and must be done manually.**

Remind the user to upload the following documents to SharePoint:
- Sprint Report
- Manpower/GFE Report
- Delivery Report

Then ask them to paste the SharePoint links for each uploaded document. Collect them in this format:
- **Document name** → **SharePoint URL**

Example:
```
Sprint Report → https://yourorg.sharepoint.com/sites/.../Sprint%20Report.pdf
Manpower/GFE Report → https://yourorg.sharepoint.com/sites/.../Manpower.pdf
Delivery Report → https://yourorg.sharepoint.com/sites/.../Delivery%20Report.pdf
```

**Save these SharePoint links** — they are needed for Steps 5 and 6.

If the user wants to skip and come back later, allow it but warn that Steps 5 and 6 depend on these links.

Mark: ✅ Step 4 complete (or ⏭️ skipped)

## Step 5: Send Links to PO/Core Team

**Action:** Trigger the n8n "send-po-links-email" workflow to email SharePoint links to PO/Core team.

Before executing, show the user:
- Recipients (from `config.json` → `defaults.po_core_recipients`)
- SharePoint links being sent
- Ask: "Ready to send SharePoint links to PO/Core team? (yes/no)"

Execute using n8n MCP:
```
Use tool: mcp__claude_ai_n8n__execute_workflow
- workflow_id: (from config.json → n8n_workflows.send_po_links_email)
- payload: {
    "contract_name": "<contract>",
    "sprint_number": "<sprint>",
    "sharepoint_links": <links from step 4>,
    "recipients": <po_core_recipients from config>
  }
```

Report the result.

Mark: ✅ Step 5 complete (or ⏭️ skipped)

## Step 6: Notify Accounting

**Action:** Trigger the n8n "notify-accounting-email" workflow to tell accounting to submit the invoice.

Before executing, show the user:
- Recipients (from `config.json` → `defaults.accounting_recipients`)
- Contract and sprint details
- Ask: "Ready to notify accounting to submit invoice? (yes/no)"

Execute using n8n MCP:
```
Use tool: mcp__claude_ai_n8n__execute_workflow
- workflow_id: (from config.json → n8n_workflows.notify_accounting_email)
- payload: {
    "contract_name": "<contract>",
    "sprint_number": "<sprint>",
    "sharepoint_links": <links from step 4>,
    "recipients": <accounting_recipients from config>
  }
```

Report the result.

Mark: ✅ Step 6 complete (or ⏭️ skipped)

## Step 7: Slack Notifications (Manual)

**Craft messages for the user to copy/paste into Slack.**

Display a ready-to-send message for the **PO/COR channel**:

```
📋 Invoice submitted for *<contract_name>* — *<sprint_number>*

Delivery report and supporting documents have been uploaded to SharePoint and sent to the PO/Core team. Accounting has been notified to submit the invoice.

SharePoint links:
<list each document name + sharepoint_url>
```

And a message for the **accounting channel**:

```
📋 Invoice ready for submission — *<contract_name>* — *<sprint_number>*

Sprint deliverables have been uploaded to SharePoint and the PO/Core team has been notified.

SharePoint links:
<list each document name + sharepoint_url>
```

Remind the user to post these in the appropriate Slack channels.

Mark: ✅ Step 7 complete (or ⏭️ skipped)

## Summary

After all steps, display a final summary:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Sprint Invoice Workflow Complete
  Contract: <contract_name>
  Sprint:   <sprint_number>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Step 1: Collect Inputs        ✅
  Step 2: Delivery Report       ✅
  Step 3: Send to Network       ✅ / ⏭️
  Step 4: Upload to SharePoint  ✅ / ⏭️
  Step 5: Send to PO/Core       ✅ / ⏭️
  Step 6: Notify Accounting     ✅ / ⏭️
  Step 7: Slack Notification    ✅ / ⏭️

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Error Handling

- If any n8n workflow call fails, display the error clearly and offer to retry or skip
- If config.json is missing or malformed, prompt the user for values manually
- Never proceed with an external action without explicit user confirmation
- If a workflow ID is "PLACEHOLDER", warn the user that the n8n workflow hasn't been configured yet and offer to skip
