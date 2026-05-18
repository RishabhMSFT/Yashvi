# B2BI Deployment and Environment Management

## Overview

Deployment and environment management cover how B2BI configurations move across development, test, UAT, and production environments without breaking partner integrations.

## Why this topic matters

In integration work, the code is only half the problem. The rest is configuration, certificates, endpoints, data, and environment-specific rules. If those are not controlled, a flow that works in test can fail in production.

## Diagram

```mermaid
flowchart LR
	A[Dev] --> B[Test]
	B --> C[UAT]
	C --> D[Prod]
	A --> E[Versioned Config]
	E --> B
	E --> C
	E --> D
```

## Key ideas

- Each environment should be isolated and purpose-built.
- Configuration should be versioned and documented.
- Promoting changes requires control over certificates, endpoints, partner data, and runtime settings.

## What to manage

- Business process definitions.
- Partner profiles.
- Protocol endpoints.
- Security artifacts.
- Database and application parameters.
- Logs, backups, and rollback plans.

## Beginner mental model

Think of deployment as moving not just code, but the complete integration behavior. A small config change can alter routing, trust, or delivery.

## Detailed environment lifecycle

### Development environment

Developers and integration engineers build the initial flow with sample data and mock partners. The goal is fast iteration and flexibility.

**What it looks like:**
- Lightweight database (sometimes even SQLite or in-memory)
- Mock SFTP server or file directories
- No real partner data
- Frequent restarts and resets
- Can break without impact

**Example:** A developer creates a purchase order inbound process. They use sample X12 files and test it locally 20 times in one day.

### Test environment

The test environment mirrors production structure but with test data and test partners. QA teams run functional and negative tests here.

**What it looks like:**
- Real database schema (but not production data)
- Real protocols (SFTP, HTTPS)
- Real partner setup (but test endpoints)
- Stable between test runs
- Issues found here should block promotion

**Example:** QA tests the same purchase order process with a real SFTP server and checks that valid files are processed and invalid files are rejected.

### UAT environment

Business users or partner representatives validate the actual behavior. This is where business rules are confirmed.

**What it looks like:**
- Very close to production setup
- Real partner endpoints (if possible) or partner-controlled test endpoints
- Real business documents (or very realistic test data)
- Very stable; changes are rare
- Issues found here often mean reworking the design

**Example:** The retail partner uploads real-looking purchase orders through SFTP and confirms that the order arrives in the ERP system correctly.

### Production environment

Real partners, real data, real risk. Changes are formal and carefully controlled.

**What it looks like:**
- Real redundancy and backup
- Comprehensive monitoring and alerts
- Real partner data flowing 24/7
- Change windows and rollback plans
- Ownership and escalation paths documented

**Example:** Daily purchase orders arrive in production, are routed to the ERP, and shipment confirmations go back to the partner.

## Change promotion checklist

Before promoting a change from one environment to the next:

1. **Version everything**
   - Tag the process definition with a version number
   - Tag certificates with expiry date
   - Document endpoint URLs
   - Document any data transformations

2. **Prepare the configuration**
   - Update endpoints to point to the target environment
   - Update mailbox names and paths
   - Update partner profiles
   - Verify certificates are valid in the target

3. **Test the promotion**
   - Import or deploy the configuration
   - Run a small sample (1-5 documents)
   - Verify the output in the target system
   - Check logs for errors

4. **Validate before going live**
   - Run with full expected volume if possible
   - Test failure scenarios
   - Verify alerts and notifications
   - Confirm rollback plan is ready

5. **Promote and monitor**
   - Switch to the new configuration
   - Watch logs and metrics closely
   - Be ready to rollback if issues appear
   - Document what went well and what didn't

## Real example: Promoting a new partner to production

A new retail partner needs to send purchase orders through B2BI.

### Dev phase
Developer creates the partner profile and process locally. Tests with sample X12 files.

### Test phase
QA imports the configuration to test environment. Tests with realistic X12 files. Confirms routing to mock ERP.

### UAT phase
Partner representative uploads a test file through their SFTP server. Confirms the file appears in the UAT "inbox" and processes correctly.

### Promotion decision
All three phases passed. Team meets to agree on production deploy date.

### Production prep
- Update endpoints to production SFTP server
- Load partner's production certificates
- Update partner mailbox to point to production
- Prepare rollback: old partner configuration backed up

### Go-live
Production partner uploads first file. B2BI receives, validates, routes to ERP. Team watches for 1 hour. No issues. Go-live successful.

## Troubleshooting deployment issues

- Works in dev but not test: check endpoints, certificates, data differences
- Works in test but not prodcheck firewall rules, partner settings, production-only restrictions
- Deployment succeeded but flow failed: check runtime configuration, missing dependencies
- Files stuck in queue: check downstream system connectivity and permissions
- Errors in logs after deploy: check configuration differences and certificate validity

## Hands-on goals

- Describe how a change should move from dev to production.
- Identify what must be different in each environment.
- Write a simple rollback checklist.

## Quiz

1. Why should each environment be isolated?
2. What should be versioned before promoting a change?
3. Why is rollback planning necessary?

## Quiz answers

1. To keep development, validation, and production behavior separate and reduce the risk of accidental impact. If a test fails in dev, it only affects the developer.
2. Process definitions, partner settings, certificates, endpoint details, and any configuration that affects runtime behavior.
3. Because integrations can fail in unexpected ways and you need a fast path back to the last known good state without impacting partners.

## Common mistakes

- Copying production settings into lower environments without adjustment.
- Not promoting certificates and endpoints carefully.
- Failing to test after each deployment stage.

## Checkpoint

You should be able to explain what makes environment parity important for integration testing.