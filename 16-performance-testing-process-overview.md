# Performance Testing Process Overview

## Overview

Performance testing checks whether a system can handle expected and peak workloads with acceptable speed, stability, and resource usage. For B2BI, that means testing message throughput, latency, reliability, and platform health.

## Diagram

```mermaid
flowchart LR
	A[Define goal] --> B[Build workload]
	B --> C[Prepare environment]
	C --> D[Run test]
	D --> E[Collect metrics]
	E --> F[Analyze bottlenecks]
	F --> G[Report and retest]
```

## Main types of performance testing

- Baseline testing: measures normal behavior.
- Load testing: checks expected workload capacity.
- Stress testing: pushes beyond normal limits.
- Soak testing: runs long enough to detect leaks or degradation.
- Scalability testing: checks how the system behaves as demand grows.

## Process steps

1. Define objectives and acceptance criteria.
2. Model workload and data volume.
3. Prepare environment and monitoring.
4. Execute test scripts.
5. Collect metrics and logs.
6. Analyze bottlenecks.
7. Report findings and recommendations.

## What beginners should learn first

- A performance test without clear goals is just load generation.
- You need both application metrics and infrastructure metrics.
- Test data quality matters as much as test volume.

## Detailed testing lifecycle with examples

### Phase 1: Plan
Define what success looks like BEFORE you run the test.
**Example:** "Our system must process 500 inbound purchase orders per hour with no more than 5-second average latency and less than 1% error rate."

### Phase 2: Prepare environment
Set up a test environment that mimics production.
**Checklist:**
- Database is real and similar to production
- All adapters are configured
- Certificates are loaded
- Test partner is created
- Monitoring is enabled

### Phase 3: Prepare test data
Create realistic test documents.
**Example:** Generate 500 sample X12 purchase orders with realistic values.

### Phase 4: Build test script
Write or configure a script to send the documents.
**Example:** Using JMeter, create a loop that sends SFTP uploads until all files are sent.

### Phase 5: Execute the test
Run the script while monitoring real-time metrics.
**What to watch:** Response times, error messages, CPU, memory, database response time.

### Phase 6: Collect results
Capture logs, metrics, and error messages before they are lost.

### Phase 7: Analyze
Compare results against your plan.
**Example:**
- Plan said: 5-second average latency
- Actual: 4.2 seconds
- Conclusion: PASSED

### Phase 8: Report
Explain findings with evidence.

## B2BI-specific metrics to watch

**Throughput:** Documents processed per minute
- Example: 8 documents per minute = 480 per hour
- How to measure: count files that completed processing

**Latency:** Time from arrival to processing
- Example: Average 5 seconds, Max 12 seconds
- How to measure: compare timestamps in logs

**Error rate:** Percentage of documents that failed
- Example: 997 succeeded, 3 failed = 0.3% error rate

**Queue depth:** How many documents are waiting
- Example: If queue grows continuously, the system cannot keep up

**Database response time:** How long queries take
- Example: Average 50ms, Max 500ms

**Adapter error rate:** Protocol-specific failures
- Example: 2 failed SFTP uploads out of 500 = 0.4%

## Real example: Performance test for a new SFTP partner

**Scenario:** A new partner will send 200 purchase orders per day (50 at 9 AM peak). Verify B2BI can handle it.

**Plan:** Test at 50 documents per hour.

**Test data:** Create 100 sample purchase orders.

**Run:** Send all 100 as fast as possible (simulating 9 AM rush).

**Results:** 
- Time taken: 12 minutes
- All 100 processed: YES
- Average latency: 6 seconds
- Max latency: 18 seconds
- Errors: 0
- Queue peak: 5 files

**Conclusion:** PASSED. System can handle the load.

## Hands-on goals

- Define one performance target for an inbound flow.
- Identify the metrics you would watch during a test.
- Explain how you would know if the bottleneck is CPU, DB, network, or process logic.

## Quiz

1. What is the difference between load testing and stress testing?
2. Why do you need both application and infrastructure metrics?
3. What makes a performance test result trustworthy?

## Quiz answers

1. Load testing checks if the system can handle EXPECTED demand (e.g., normal peak volume). Stress testing pushes BEYOND that to find where it breaks.
2. The application can look slow because the database is slow (infrastructure issue), or infrastructure can look fine while the application code is the bottleneck.
3. Clear workload definition, stable environment, repeatable execution, comprehensive metrics, and baseline comparison.

## Common mistakes

- Running tests on an unstable or shared environment.
- Not warming up the system before measurement.
- Ignoring monitoring data and focusing only on response time.

## Checkpoint

You should be able to describe the full performance testing lifecycle in order.