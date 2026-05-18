# Tool Usage: Jira

## Overview

Jira is commonly used to manage work items, defects, test tasks, and delivery status. In performance testing and B2BI projects, it helps track issues, owners, priorities, and progress.

## Why Jira matters

Jira creates a traceable workflow for problems found during development or testing. Instead of remembering issues in chat or email, you record them with evidence, priority, and ownership. This prevents critical bugs from being forgotten and helps teams learn from past issues.

## What to use Jira for

- **Defect tracking:** Bug found during testing or production
- **Test execution tasks:** "Run smoke test on Friday"
- **Change requests:** "Update partner endpoint" 
- **Sprint or release planning:** Organize and prioritize work
- **Issue triage and follow-up:** Track progress from discovery to resolution
- **Performance issues:** Document performance bottlenecks found during testing

## Real-world Jira workflow

Here's how a defect typically flows:

```
1. DISCOVERY (Test phase)
   - Tester runs performance test
   - Observes: Response time is 45 seconds (should be <5 seconds)
   - Opens Jira defect

2. TRIAGE (Support reviews)
   - Support engineer reads the ticket
   - Asks clarifying questions in comments
   - Assigns High priority (customers affected)
   - Assigns to Performance team

3. INVESTIGATION (Development)
   - Developer investigates
   - Finds: Database query missing index
   - Creates link: "This defect is caused by story ABC-100"
   - Adds comment with findings

4. RESOLUTION (Development)
   - Developer adds index to query
   - Tests locally: Response time now 1.2 seconds
   - Marks as "In Progress"
   - Creates pull request linked to this ticket

5. VERIFICATION (QA)
   - Tester runs same performance test
   - Confirms: Response time now 1.5 seconds (acceptable)
   - Verifies in staging environment
   - Marks as "Verified"

6. CLOSURE (Complete)
   - Ticket marked "Resolved"
   - Knowledge preserved for future reference
```

## What to include in a good ticket (structure)

A good Jira ticket has these sections:

### Title (Summary)
One clear sentence describing the problem.
```
BAD: "System not working"
GOOD: "SFTP inbound documents stuck in queue after partner server outage"
BETTER: "SFTP listener not reconnecting after partner server outage - 150 pending documents"
```

Why it matters: You'll search for this title 6 months later. Be specific.

### Description
Explain what happened and why it matters.
```
What happened:
- Retail partner's SFTP server was down for maintenance from 2-4 PM EST
- After it came back online at 4:05 PM, B2BI stopped picking up files
- Files uploaded at 4:10 PM are still not processed at 4:45 PM

What should happen:
- B2BI should automatically reconnect when partner server comes back
- Files should be processed within 5 minutes
- Retail partner depends on us for order processing (revenue impact)

Why it matters:
- 150+ pending purchase orders
- Partner has called twice about delays
- Risk of contract penalty if orders miss fulfillment deadline
```

### Steps to reproduce
Exact steps so anyone can verify the issue.
```
1. Take SFTP server offline at partner site
2. Wait 5 minutes
3. Bring SFTP server back online
4. Upload a test X12 purchase order file to the SFTP folder
5. Wait 10 minutes
6. Check B2BI application logs
7. Check SFTP pickup folder

Expected result:
- B2BI logs should show "Connection successful" 
- File should move to processed folder
- Log should say "Document delivered to ERP system"

Actual result:
- B2BI logs blank (no reconnection attempt)
- File still sitting in pickup folder, unprocessed
- No errors in log
```

### Environment/System Information
This helps reproduction.
```
B2BI version: 11.0.1
Database: PostgreSQL 13
Java: OpenJDK 11
Operating System: Red Hat Enterprise Linux 8
Partner: Retail-ABC
Test executed: 2024-05-18 PM
Date found: 2024-05-18 16:45 EST
```

### Evidence Attachments
Supporting proof:
- `b2bi_application_log_20240518.txt` - B2BI logs from 16:00-17:00
- `sftp_folder_screenshot.png` - Shows unprocessed file
- `test_order_incoming.x12` - The test file that wasn't processed
- `partner_email_escalation.txt` - Customer complaint

### Priority & Impact
```
Priority: High
Impact: 150+ documents delayed, partner escalating, revenue risk
Affected users: Retail partner procurement team
Business impact: May miss fulfillment SLA
```

## Jira fields template

When creating a new ticket, use these fields:

| Field | Example | Purpose |
|-------|---------|---------|
| Summary | SFTP listener fails to reconnect after partner outage | One-liner, searchable |
| Description | Detailed story (see above) | Full context |
| Type | Bug / Task / Story / Sub-task | Categorizes the work |
| Steps to Reproduce | 1. Stop SFTP server... | How to verify |
| Environment | B2BI 11.0, Linux, PostgreSQL 13 | Version info |
| Attachments | Logs, screenshots, sample data | Evidence |
| Priority | High / Medium / Low | Urgency |
| Severity | Blocker / Major / Minor | Impact |
| Assignee | Support - DB Team | Who fixes it |
| Due Date | 2024-05-19 | When it should be done |
| Sprint | Sprint 24 | Release context |
| Status | Open → In Progress → Resolved → Verified → Closed | Workflow |
| Resolution | Fixed / Won't Fix / Duplicate / Not reproducible | Outcome |

## Real example: A performance issue ticket

### BAD (vague, hard to debug)
```
Title: Performance is slow

Description: When we run performance tests, it's slow.

Attachment: (none)
```

**Problem:** No one can reproduce this or investigate without asking 10 questions.

### GOOD (complete, actionable)
```
Title: Load test shows 45-second latency spike at 150 req/sec under sustained load

Description:

## What happened
- Ran 4-hour soak test simulating 150 concurrent users
- After 90 minutes, average response time jumped from 1.2s to 45s
- During this time, error rate increased to 12% (timeout errors)
- Test stopped because latency became unacceptable

## Expected behavior
- System should maintain <5 second response time
- Error rate should stay <1%
- System should sustain 150 concurrent users for 4 hours

## Root cause (suspected)
- Database query cache was full
- New queries triggered cache eviction
- Each eviction added 5-10 second query time
- Downstream calls started timing out

## Steps to reproduce
1. Clear database query cache
2. Run K6 load test with 150 VU for 4 hours
3. Send 100 sequential purchase order requests per user
4. Monitor metrics via Prometheus

Expected: Steady 1-2 second latency
Actual: Latency degrades after 90 minutes to 40+ seconds

## Environment
- B2BI: 11.0.1
- Load tool: K6 1.45.0
- Database: PostgreSQL 13 (8 GB RAM, cache=2GB)
- Test file: purchase_order_load_test.js
- Date tested: 2024-05-18 10:00-14:00 EST

## Attachments
- k6_results_full.json (complete metrics)
- postgresql_metrics_90min_to_120min.txt (CPU, query time during slowdown)
- app_log_slowdown_period.txt (application logs from 11:30-11:45)

Priority: High (blocks release if not resolved)
Assigned to: Performance Engineering
```

**Result:** Clear issue, includes metrics, includes test flow, includes evidence. Anyone can investigate.

## Linking Jira tickets

Connect related items to trace context:

**Linking types:**
- **"causes"** - This defect is caused by a code change
- **"is duplicated by"** - This is the same as another issue
- **"relates to"** - This is connected to another issue
- **"blocks"** - This ticket prevents another ticket from closing

**Example:**
```
DEF-456 (This ticket)
  ↓ caused by
STORY-123 (Code change that introduced the bug)
  ↓ relates to
DEF-450 (Similar issue reported by another customer)
  ↓ blocked by
INFRA-200 (Database schema change needed as permanent fix)
```

This creates a chain showing the full context: what changed, what broke, what's related, what's needed to fix it.

## Workflow collaboration in Jira

### Comments (Use for back-and-forth questions)
```
Engineer: "Can you share the exact test parameters used?"
Tester: "Sure, attached test_config.yaml. Used 150 users, 300s ramp-up."
Engineer: "Thanks. I see the issue. Adding index now..."
```

### Status transitions
```
Open (Newly reported)
  ↓ (Developer assigned)
In Progress (Someone is working on it)
  ↓ (Developer tested locally)
Resolved (Developer thinks it's fixed)
  ↓ (QA verifies)
Verified (QA confirmed fix)
  ↓
Closed (Done)
```

Each step communicates progress to everyone watching the ticket.

## Common mistakes and how to avoid them

### ❌ Mistake 1: Vague summaries
```
BAD: "B2BI error"
WHY: Can't search for it later. Multiple errors exist.
FIX: "SFTP adapter fails when certificate expires"
```

### ❌ Mistake 2: Missing reproduction steps
```
BAD: "Sometimes documents don't process"
WHY: Developer can't test if the fix works
FIX: Include exact steps, data, and timing
```

### ❌ Mistake 3: No attachments or links
```
BAD: "See the chat from yesterday about this"
WHY: Chat messages disappear or get buried
FIX: Attach logs, screenshots, files directly to ticket
```

### ❌ Mistake 4: Forgetting to update status
```
BAD: Ticket sits "In Progress" forever
WHY: Team doesn't know if it's abandoned or done
FIX: Update status weekly at minimum
```

### ❌ Mistake 5: Describing symptoms instead of facts
```
BAD: "Everything is broken"
GOOD: "Inbound X12 documents fail with 'Queue full' error after 1000 docs processed"
```

## Hands-on practice

Try creating a Jira ticket following this template:

1. **Title:** Describe one specific issue you observed
2. **Steps:** List 3-5 exact steps to reproduce
3. **Evidence:** Attach a log file or screenshot
4. **Priority:** Rate it (High/Medium/Low) with reasoning
5. **Link:** Relate it to another ticket if applicable

## Quiz

1. What are the five key sections of a good defect ticket?
2. Why should you link related Jira tickets?
3. What's the difference between a vague ticket and a good ticket, in one sentence?

## Quiz answers

1. **Summary/Title** (one clear sentence), **Description** (what happened + expected + actual), **Steps to reproduce** (exact steps anyone can follow), **Environment** (version, OS, date), **Evidence** (logs, screenshots, attachments).

2. Linking shows the context chain—what caused the issue, what's related, what it blocks—so the next person investigating understands the full picture without asking questions. It also prevents duplicate work.

3. A vague ticket requires follow-up questions to investigate; a good ticket includes everything needed for someone to act immediately.

## Common patterns in B2BI projects

### When defect is "Partner can't connect"
Include:
- Partner SFTP/FTPS server address
- Port number used
- SSL/TLS version
- Certificate details
- Exact error message from B2BI logs
- When it started happening
- Was it working before?

### When defect is "Performance degradation"
Include:
- Number of documents being processed
- Response time baseline vs. current
- When degradation started
- Changes in the system before it happened
- Database size / query metrics
- Load test results showing the issue

### When defect is "Document not delivered"
Include:
- Document ID or sample file
- Partner name
- Expected destination (ERP, folder, system)
- What the document was supposed to trigger
- B2BI logs showing what happened
- Steps to find that specific document's flow

## Checkpoint

You should be able to:
- Write a defect ticket that someone 6 months later can act on
- Link tickets to create a chain of context
- Include evidence without needing follow-up questions