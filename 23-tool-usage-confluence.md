# Tool Usage: Confluence

## Overview

Confluence is used for documentation, knowledge sharing, runbooks, architecture notes, and test reporting. It is where teams keep stable information that should outlive a single sprint. Unlike chat (which disappears), Confluence is searchable, updateable, and permanent.

## Why Confluence matters

In a growing team, knowledge needs to be:
- **Findable:** New person should find documentation in 30 seconds via search
- **Trusted:** Information should be current, not 6 months old
- **Structured:** Reader should understand without asking for clarification
- **Usable:** Include "how to do this" steps, not just "what this is"

Confluence is where permanent knowledge lives.

## What to document

- **Architecture diagrams** - System design, data flow, integration points
- **Build and deployment notes** - How to deploy to each environment
- **Partner onboarding** - Step-by-step for onboarding a new trading partner
- **Test plans and results** - Performance baselines, test procedures, known issues
- **Troubleshooting guides** - "When X happens, do Y"
- **Operational runbooks** - How to respond to specific incidents
- **Configuration examples** - Sample adapters, business processes, certificates
- **Known limitations** - What B2BI can/can't do for this use case
- **Change log** - What changed and why (after deployments)

## The documentation lifecycle

### Phase 1: Creation (During project setup)
Someone creates a page to capture knowledge while building the system.

```
Example page: "Retail Partner ABC - Onboarding"
Content:
- Partner name and contact
- SFTP server details
- EDI mapping rules
- Document types to handle
- Testing completed
- Go-live date
Created by: Integration Engineer John
Created date: 2024-04-01
```

### Phase 2: Active use (Team references it regularly)
Team members link to the page, use procedures, ask questions in comments.

```
Comment from QA tester: "Partner uploaded non-standard format. Following your troubleshooting section..."
```

### Phase 3: Update (After relevant changes)
When something changes, someone updates the documentation.

```
After a code deploy that fixes a mapping issue:
Edited: 2024-05-15
Change: Updated mapping rule for item 250 (now uses field X instead of Y)
Updated by: Engineer Sarah
```

### Phase 4: Archive (When no longer needed)
Old documentation marked as archived so people don't follow outdated steps.

```
Archive reason: "Partner Retail-ABC contract ended 2024-08-01"
Archived: 2024-08-05
Reference: See "Retail Partner XYZ" for new partner using similar flow
```

## Good page structure

Readers should understand in 60 seconds. Use:

### 1. Title
```
✓ GOOD: "Retail Partner ABC - SFTP Inbound Purchase Orders"
✗ VAGUE: "Partner Setup"
```

### 2. Quick summary (one paragraph)
```
This page documents the setup and operational procedures for Retail Partner ABC.
Partner sends daily purchase orders via SFTP in X12 format.
B2BI validates and delivers to our ERP system within 5 minutes.
For questions, contact: John (john@company.com) or the Integration team.
```

### 3. Table of contents
```
- Quick Facts
- Setup Steps
- Testing Results
- Troubleshooting
- Contacts
- History
```

### 4. Quick facts (reference box)
```
Partner Name: Retail Partner ABC
SFTP Server: sftp.retail-abc.com
Port: 22
Protocol: SFTP with SSH keys
Document format: X12 850 (Purchase Order)
Typical volume: 50-100 documents per day
Delivery SLA: Within 5 minutes
B2BI adapter: SFTP-ABC-InboundPO
Last updated: 2024-05-20
Owner: John Smith (john@company.com)
```

### 5. Purpose and context (why this matters)
```
## Purpose
Retail Partner ABC is one of our top-5 revenue customers. 
They use this integration to submit daily purchase orders independently 
without emailing us manually. This saves them 2 hours/day of work 
and lets us process orders faster.

## Business impact
- 100+ documents per day (revenue dependent)
- If this breaks, partner has to email orders manually (2-hour delay)
- Yearly revenue from this partner: $2.5M
- Platform uses this as a reference integration (training new partners on this model)
```

### 6. System diagram (visual reference)
```
Partner SFTP Server
    ↓ (SSH, X12 file daily)
B2BI SFTP Listener
    ↓ (Validate, map, transform)
B2BI Business Process (ABC-PO-Inbound)
    ↓ (Convert to internal format)
Our ERP System
    ↓ (Process purchase order)
Fulfillment warehouse
    ↓ (Pick and ship)
Partner receives goods
```

Include this as a Mermaid diagram or image.

### 7. Setup procedures (step-by-step)
```
## Setup Steps

### Step 1: Create B2BI adapter
1. Log into B2BI console
2. Go to Adapters → SFTP
3. Create new adapter "SFTP-ABC-InboundPO"
4. Enter server: sftp.retail-abc.com, port 22
5. Upload SSH key: retail_abc_key.pem
6. Test connection → should show "Connection successful"

### Step 2: Create business process
1. Go to Business Processes → New
2. Name: "ABC-PO-Inbound"
3. Add steps:
   a. Receive (SFTP adapter, poll every 1 minute)
   b. Map X12 to internal format
   c. Route to ERP system
   d. Mark successful
4. Link error flow to support notification
5. Test with sample file

### Step 3: Add partner to B2BI
1. Go to Partners → New Trading Partner
2. Name: Retail ABC
3. Assign business process: ABC-PO-Inbound
4. Set document types: X12 850
5. Save and test
```

Include exact button names and expected screen outputs.

### 8. Testing results (proof it works)
```
## Validation

Tests run on: 2024-05-01
Tested by: QA Team

| Test | Input | Expected | Actual | Status |
|------|-------|----------|--------|--------|
| Single PO | 1 X12 file | Delivered in <1s | <0.5s | ✓ Pass |
| Bulk upload | 100 files | All delivered in 5s | 4.2s | ✓ Pass |
| Bad format | Malformed X12 | Rejected, logged | Rejected, error log | ✓ Pass |
| Server down | SFTP shut | Retry after 5 min | Reconnect successful | ✓ Pass |

Conclusion: Ready for production
```

### 9. Troubleshooting (help people fix problems)
```
## Troubleshooting

### Problem: "Documents not picked up"
Possible causes:
1. SFTP server is down → Check if you can ping sftp.retail-abc.com
2. Firewall blocked → Verify port 22 is open in firewall
3. SSH key expired → Check key expiry date, reupload if needed
4. B2BI listener crashed → Check if adapter is running (go to System → Adapters)

How to debug:
1. Check B2BI logs for error: grep "ABC-InboundPO" /logs/b2bi.log
2. Check if file exists on SFTP: Connect to SFTP manually, verify file
3. Check if listener is looking in right folder: Review adapter config
4. Restart B2BI listener: Go to Adapters → ABC-InboundPO → Restart

If still stuck: Contact John (john@company.com)
```

### 10. Contacts and escalation
```
## Contacts

| Role | Name | Email | Phone | Availability |
|------|------|-------|-------|--------------|
| Primary contact | John Smith | john@company.com | 555-0100 | M-F 8-5 EST |
| Backup support | Sarah Jones | sarah@company.com | 555-0101 | M-F 8-5 EST |
| Partner contact | Partner Manager | pm@retail-abc.com | 555-0200 | M-F 9-6 EST |
| Escalation | Support Manager | mgr@company.com | 555-0102 | 24/7 on-call |

When to contact:
- If documents aren't processing → Contact John
- If partner is down → Contact Partner Manager
- If B2BI is crashing → Contact Support Manager
```

### 11. Change history (audit trail)
```
## Page history

| Date | Change | Who | Reason |
|------|--------|-----|--------|
| 2024-05-20 | Updated SSH key info | John | Annual key rotation |
| 2024-04-15 | Added troubleshooting section | Sarah | Customer called with connection issue |
| 2024-04-01 | Initial page creation | John | Partner onboarded |
```

## Real example: A complete operational runbook

```
# SFTP Connection Troubleshooting Runbook

## Purpose
Rapid diagnosis and fix for SFTP connection issues between B2BI and partners.

## When to use this
- Partner reports "Files not being picked up"
- B2BI logs show "Connection refused" to partner SFTP
- Monitor alert: "SFTP adapter disconnected for >5 min"

## Diagnostic checklist (do in order)

1. Can you reach the SFTP server?
   Command: ping sftp.partner.com
   ✓ Success: Move to step 2
   ✗ Fails: Network issue → Escalate to Network team

2. Is port 22 open in your firewall?
   Command: telnet sftp.partner.com 22
   ✓ Success: Prompt appears → Move to step 3
   ✗ Fails: Firewall issue → Escalate to Security team

3. Can you connect with SSH key?
   Command: ssh -i /path/to/key sftp.partner.com
   ✓ Success: You get a shell → Move to step 4
   ✗ Fails: Key issue → Check key permissions and expiry

4. Is the B2BI adapter running?
   In B2BI console: Go to Adapters, search for the adapter name
   ✓ Status = "Active" → Move to step 5
   ✗ Status = "Inactive": Click "Start" → Re-test

5. Check if files exist on remote SFTP
   After SSH connection: ls -la /incoming/
   ✓ Files exist: Move to step 6
   ✗ No files: Partner hasn't uploaded → Wait or ask partner

6. Check B2BI logs for this specific adapter
   Command: tail -f /b2bi/logs/adapter.log | grep PARTNER_NAME
   ✓ Sees "Polling..." and file IDs: Connection working, move to data flow
   ✗ Sees errors: Note error message → Move to error resolution below

## Error resolution

If you see "Connection refused":
   - Check partner SFTP server is running
   - Contact partner to verify server is online

If you see "Authentication failed":
   - SSH key may be expired → Regenerate and deploy new key
   - Key permissions might be wrong (should be 600)
   - Partner may have rotated their key → Ask them for new key

If you see "Permission denied":
   - B2BI user may not have read access to remote folder
   - Ask partner to verify /incoming folder permissions

## Escalation

If none of the above resolves it:
1. Collect: Error logs, partner SFTP connection details, timeline of when it broke
2. Contact: Integration team lead (lead@company.com)
3. Include: Checklist results above so they don't repeat steps

Typical resolution time: 15-30 minutes if partner is responsive
```

## Search and discoverability

Write pages so people can find them:

### Use meaningful titles
```
✓ "Retail Partner ABC - SFTP Inbound PO Setup"
✗ "ABC Setup"
```

### Link related pages
If you reference another page, create a link.
```
Related pages:
- SFTP Adapter Configuration
- X12 Message Mapping
- Trading Partner Setup Template
- General Troubleshooting Guide
```

### Tag pages appropriately
Add labels like: "B2BI", "Partner-Retail-ABC", "Production", "SFTP", "Runbook"

### Use consistent naming
```
All partner pages: "[Partner Name] - [Document Type] - [Direction]"
- Retail ABC - Purchase Orders - Inbound
- Manufacturing XYZ - Invoices - Outbound
- Supplier NEW - ASN - Inbound
```

## Common mistakes

### ❌ Mistake 1: Mixing old and new procedures
```
BAD: "Step 3: Go to Adapters (old console) → Use Adapter Manager (new console)"
WHY: Reader doesn't know which to follow
FIX: Remove old procedure, keep only current procedure
```

### ❌ Mistake 2: Documentation doesn't match reality
```
BAD: "Click Adapt button" but button is actually called "Configure"
WHY: Reader gets confused, thinks steps are wrong
FIX: Test procedures by actually doing them
```

### ❌ Mistake 3: No context—just steps
```
BAD: "1. Go to setup. 2. Click add. 3. Enter name."
WHY: Reader doesn't understand why they're doing this
FIX: Add "Purpose: Create a new SFTP adapter. See diagram below."
```

### ❌ Mistake 4: Outdated information not marked
```
BAD: Page still says "Old process for Partner ABC" but partner is gone
WHY: New team member wastes time on irrelevant info
FIX: Mark "ARCHIVED - See Partner XYZ for current example"
```

### ❌ Mistake 5: No update after changes
```
BAD: Deploy happens, but page still describes old flow
WHY: Team follows old procedures, waste time troubleshooting
FIX: Update page during deployment checklist
```

## Versioning and archiving

### When to version a page
Create a version when:
- A major process change happens
- You need to support two parallel procedures temporarily
- A partner uses an older configuration (keep reference)

Example:
```
- Retail ABC - PO Inbound (CURRENT) - v3.2
- Retail ABC - PO Inbound (ARCHIVED) - v2.1 [SFTP SSH key auth]
- Retail ABC - PO Inbound (ARCHIVED) - v1.0 [FTP plaintext - deprecated 2023]
```

### When to archive a page
Mark as Archived when:
- Process is retired (partner contract ended)
- Technology is no longer used
- Major workflow redesigned

Example:
```
[ARCHIVED] Legacy MSO Partner D - FTP Integration
Archived: 2024-08-01
Reason: Partner contract ended, transitioned to new vendor
Reference: See Active partners in main index
Status: Kept for historical reference only
```

## Real-world documentation workflow

### For a new feature deployment:

**Before deployment (day before):**
- Create a page: "Feature X Deployment - [Date]"
- Document the change, what's different, what team needs to know
- Include rollback steps

**During deployment:**
- Update page with "In progress" banner
- Add any changes that differ from plan
- Document start/end times

**After deployment:**
- Mark "Completed" and timestamp
- Add "What changed" section for operations team
- Link to any Jira tickets if issues happened

**One week later:**
- Review lessons learned
- Update permanent documentation if procedures have changed
- Archive the deployment page or move to historical reference section

### For onboarding a new team member:

**Create or link these pages:**
1. "New Team Member - First Week" → Overview checklist
2. "Development Environment Setup" → How to build locally
3. "B2BI Basics for Developers" → Architecture, common workflows
4. "How to Onboard a New Partner" → Step-by-step procedures
5. "Common errors and troubleshooting" → Self-service problem solving

**Make them searchable:**
- Tag with "onboarding"
- Link from main team page
- Update when processes change

## Quiz

1. What should a good Confluence page include, in order?
2. Why is it important to update documentation after a deployment?
3. What's the difference between a runbook and an architecture page?

## Quiz answers

1. **Title** (clear, specific), **Quick summary** (one paragraph), **Diagram** (visual reference), **Purpose** (why it matters), **Setup steps** (exact procedures), **Testing proof** (validation results), **Troubleshooting** (help when things break), **Contacts** (who to ask), **History** (when it changed).

2. If you don't update docs after changes, new team members and operators will follow old procedures, waste time troubleshooting, and make mistakes. Documentation that doesn't match reality loses trust.

3. A **runbook** is "What do I do right now when X breaks?" (diagnostic steps, quick fixes, escalation). **Architecture page** is "How is this system designed?" (components, data flow, design rationale). Runbooks are action-oriented; architecture is understanding-oriented.

## Common patterns in B2BI projects

### Partner documentation template
```
# [Partner Name] - [Document Type] - [Direction]

Quick facts: [table with partner, protocol, volume, SLA]
Purpose: [why this partner matters]
Diagram: [visual flow]
Setup: [steps to implement]
Testing: [proof it works]
Operations: [running it day-to-day]
Troubleshooting: [when things break]
Contacts: [who to ask]
History: [when changed]
```

### Performance test documentation template
```
# Performance Test: [Partner] [Document Type]

Objective: [what we're testing]
Baseline: [current performance numbers]
Test scenario: [load profile, duration, data]
Tools: [K6, JMeter, etc.]
Results: [before/after comparison]
Analysis: [what we learned]
Recommendations: [what to optimize next]
```

### Architecture documentation template
```
# [System Name] Architecture

Purpose: [why this exists]
Diagram: [system flow]
Components: [each piece explained]
Data flow: [how information moves]
Technologies: [stack used]
Known limitations: [what it can't do]
Future improvements: [roadmap]
```

## Checkpoint

You should be able to:
- Find any procedure in under 60 seconds using search
- Create a page that a new team member can follow without asking questions
- Update documentation after a change so it stays accurate
- Link pages to create a searchable knowledge base