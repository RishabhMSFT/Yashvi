# Performance Result Analysis and Reporting

## Overview

After a performance test, the real work is analysis. You need to understand what the numbers mean, what changed, and what should happen next. A test that "fails" might actually pass with better interpretation. A test that "passes" might hide a growing problem.

## Analysis workflow

### Phase 1: Collect Metrics
Run test and capture:
- Application response times
- System CPU, memory, disk I/O
- Database query times and lock time
- Application logs
- Error logs

### Phase 2: Compare to baseline
Ask: "Is this normal?"
- Does response time match previous runs?
- Are error rates consistent?
- Did something get worse?

### Phase 3: Find correlation
Ask: "What changed at the same time?"
- When latency spiked, what else happened?
- Did CPU spike at the same time?
- Did queue depth grow?

### Phase 4: Identify bottleneck
Ask: "What's the limiting factor?"
- Is it database? (high query time)
- Is it network?( high I/O)
- Is it application? (high CPU)
- Is it test? (test script is slow)

### Phase 5: Report
Create clear communication for decision makers.

## Key analysis questions

1. **Did the system meet acceptance criteria?**
   ```
   Example criteria: 
   - Handle 150 concurrent users
   - Maintain <2 second response time
   - Keep error rate <1%
   - Run for 4 hours without degradation
   
   Measure:
   - Max concurrent users achieved: 150 ✓
   - Average response time: 1.8s ✓
   - Peak response time: 4.2s (80th percentile)
   - Error rate: 0.5% ✓
   - System ran 4 hours without restart ✓
   Result: PASS (all criteria met)
   ```

2. **Where did the first bottleneck appear?**
   ```
   Analyze metrics timeline:
   - 0-30 min: Response time 1.2s, CPU 45%, all normal
   - 30-60 min: Response time steady 1.8s, CPU 65%, normal
   - 60-90 min: Response time spikes to 3-4s, CPU 95%
   - 90-100 min: Error rate rises to 5%
   
   First bottleneck: CPU hits 95% at 60-minute mark
   Root cause investigation:
   - Database is generating large temp tables (query plan inefficient)
   - Older tests with same workload showed CPU at 70%
   - Conclusion: Code change introduced inefficient query
   ```

3. **Did performance degrade over time (soak)?**
   ```
   Test duration: 4 hours
   Compare first hour to last hour:
   - Hour 1: Avg response 1.2s
   - Hour 2: Avg response 1.5s
   - Hour 3: Avg response 1.8s
   - Hour 4: Avg response 2.5s
   
   Trend: 108% increase = DEGRADATION
   Possible causes:
   - Memory leak (heap size growing)
   - Connection pool exhausted
   - Queue accumulation
   - Slow network startup
   ```

4. **Are issues tied to scripts, test data, or infrastructure?**
   ```
   Test A: With 1000 test documents
   - Average response: 0.5s
   - CPU: 30%
   - Memory: 2GB
   
   Test B: With 10000 test documents (10x scale)
   - Average response: 1.2s
   - CPU: 80% (NOT 10x, so not linear)
   - Memory: 8GB
   
   Root cause analysis:
   - If linear scaling: response should be 5s
   - Actual is 1.2s = BETTER than linear = GOOD
   - Conclusion: System scales well, scaling not the bottleneck
   
   vs.
   
   Test C: Rerun Test B
   - Average response: 4.5s (3.75x worse than Test B)
   - CPU: 95%
   - Memory: 16GB (out of 32GB available)
   
   Root cause: Larger test data hit memory limit
   Conclusion: Test data size is the issue, not code
   ```

## Real example: Analyzing a performance test

### Scenario
You ran a 2-hour load test on B2BI EDI processing. Partner sends 100 concurrent purchase orders/minute. Here's what you observed:

**Test parameters:**
- Load: 100 req/min (constant, 6000 total requests over 2 hours)
- Duration: 120 minutes
- Partner: Retail ABC
- Document type: X12 850 (purchase order)
- Environment: Staging (same as production)

**Raw metrics collected:**
```
Min 0-30:    Response 0.8s, Throughput 100/min, Errors 0%, CPU 40%, Memory 2.1GB
Min 30-60:   Response 0.9s, Throughput 100/min, Errors 0%, CPU 50%, Memory 2.3GB
Min 60-90:   Response 1.2s, Throughput 98/min, Errors 2%, CPU 75%, Memory 3.2GB
Min 90-120:  Response 2.5s, Throughput 85/min, Errors 8%, CPU 95%, Memory 4.5GB
```

### Analysis steps

**Step 1: Compare to baseline**
```
Previous test (same scenario): 
- Response time: 0.7-0.8s
- Error rate: 0%
- CPU: 35-40%

Current test trend is WORSE after 60 minutes
This is abnormal → Investigate
```

**Step 2: Find what changed at minute 60**
```
Look at application events around minute 60:
- Min 50: Database vacuum started (scheduled maintenance)
- Min 60: Database vacuum completed
- Min 61: Response time jumps, CPU rises, errors appear

Correlation: Response time spike happens RIGHT AFTER vacuum completes
Hypothesis: Vacuum locked tables, after unlock queries are slow
Further evidence: Query plans got worse (database stats were stale)
```

**Step 3: Check system metrics during spike**
```
CPU: 75% at min 70, 95% at min 90
Memory: 3.2GB at min 60, 4.5GB at min 120

Analyze memory:
- Expected heap size: < 2.5GB
- Actual at end: 4.5GB
- Growth: 1KB/sec over 30 minutes = MEMORY LEAK

Hypothesis: After vacuum, application is holding stale cache
Query plan change causes 10x more cache entries
Cache never evicted = OOM risk
```

**Step 4: Find the bottleneck**
```
Priority:
1. PRIMARY: Memory leak (heap growing unbounded)
   Evidence: 4.5GB with 32GB total → May hit OOM in 100+ hours
   
2. SECONDARY: Query performance after maintenance
   Evidence: CPU stays at 95%, response time grows
   Root cause: Stale statistics from outdated analyze run
   
3. TERTIARY: Cascading errors
   Evidence: Errors grow from 2% → 8% as CPU maxes
   Root cause: Application timeouts occur when CPU maxed
```

**Step 5: Report findings**
```
Test Summary:
✓ First 60 minutes: PASS (meets criteria)
✗ Minutes 60-120: DEGRADATION (fails under sustained load)

Key finding: System exhibits memory growth and performance degradation 
after database maintenance. This is a blocking issue for production.

Bottleneck identification (in order of severity):

1. MEMORY LEAK (NEW after database vacuum)
   - Heap size grows from 2.1GB to 4.5GB over 60 minutes
   - Rate: ~38MB/minute
   - Risk: Will OOM after ~180 minutes in production
   - Recommendation: (a) Fix cache eviction policy, (b) Add heap monitoring alert at 70%

2. STALE QUERY PLANS (exposed by vacuum)
   - Database statistics not updated properly after vacuum
   - Query response time increases by 3x
   - CPU stays at 95% (maxed out)
   - Recommendation: (a) Update statistics after maintenance, (b) Pre-optimize affected queries, (c) Add automated stats update

3. CASCADING ERROR RATE (symptom of above)
   - Errors = 0% when CPU <75%
   - Errors = 8% when CPU >95%
   - This is EXPECTED behavior (not a bug)
   - Recommendation: Fix primary bottleneck to keep CPU <75%

Next steps:
1. (This week) Add debug logging to identify what's filling cache
2. (This week) Retest with fix to verify memory leak is gone
3. (Before production) Establish post-maintenance statistics refresh procedure
```

## What a strong report includes

### 1. Executive Summary (one paragraph)
```
Test met performance acceptance criteria for the first hour but showed 
gradual degradation afterward. Memory usage grew by 100% and response time 
increased 3x by hour 2. Root cause identified as a cache eviction bug 
exposed by database maintenance. Recommended action: fix cache policy 
and implement post-maintenance statistics refresh.
```

### 2. Test Objective and Scope
```
Test objective: Validate B2BI can sustain 100 EDI documents/minute for 2 hours
Partner tested: Retail ABC
Load model: Constant 100 req/min with realistic X12 purchase orders
Environment: Staging (8 CPUs, 32GB RAM, PostgreSQL 13, 1TB SSD)
Date tested: 2024-05-20
Test tool: K6 1.45.0
Test script: purchase_order_load_test.js (sha256: abc123...)
Duration: 120 minutes
```

### 3. Environment Description
```
Hardware:
- Compute: 8 vCPU (Intel E5-2680), 32GB RAM
- Storage: 1TB SSD (Latency <1ms)
- Network: 10 Gbps Ethernet

Software:
- B2BI: v11.0.1 build 2024-05-15
- PostgreSQL: 13.5
- Java: OpenJDK 11.0.15
- OS: RHEL 8.5

Database state:
- Total tables: 127
- Used space: 450GB
- Indexes maintained: Yes (analyzed 2024-05-05) <- STALE after vacuum
```

### 4. Workload Model
```
Load profile:
- Ramp-up: 0-5 minutes (0 to 100 req/min)
- Steady state: 5-120 minutes (100 req/min constant)
- Ramp-down: Not tested

Request composition:
- 100% X12 850 purchase orders
- Size: 500-2000 bytes per document
- Total documents: ~6000 over 2 hours

Think time: 0 (no delay between requests, max load)
```

### 5. Key Results (measured facts)
```
| Metric | Min 0-30 | Min 30-60 | Min 60-90 | Min 90-120 | Acceptance | Result |
|--------|----------|-----------|-----------|------------|------------|--------|
| Response (avg) | 0.8s | 0.9s | 1.2s | 2.5s | <2s | FAIL |
| Response (95th %ile) | 1.2s | 1.3s | 2.8s | 5.5s | <5s | FAIL |
| Throughput | 100/min | 100/min | 98/min | 85/min | 100/min | FAIL |
| Error rate | 0% | 0% | 2% | 8% | <1% | FAIL |
| CPU usage | 40% | 50% | 75% | 95% | <80% | FAIL |
| Memory | 2.1GB | 2.3GB | 3.2GB | 4.5GB | <3GB | FAIL |

Overall: FAIL (multiple criteria not met)
```

### 6. Bottleneck Analysis (cause, not just symptoms)
```
The test failed due to three compounding issues:

ISSUE 1: MEMORY LEAK (Primary bottleneck)
Evidence:
- Heap growth of 0.6MB/sec during steady-state load
- Continuous growth without plateau
- Memory size at 2h: 4.5GB (exceeds 3GB target by 50%)

Timeline:
- Min 0-60: Grows from 2.1GB to 3.2GB (0.35MB/sec - acceptable)
- Min 60-90: Grows from 3.2GB to 4.0GB (0.75MB/sec - accelerated)
- Min 90-120: Grows from 4.0GB to 4.5GB (0.5MB/sec)

Analysis:
- Growth accelerates after vacuum (min 60)
- Suspect: Cache doesn't evict old entries after database statistics change
- Cache object count at min 60: 50K objects
- Cache object count at min 120: 120K objects (still growing)

Recommendation:
1. Add cache statistics logging (entry count, memory size, hit rate)
2. Implement LRU eviction with max entry limit
3. Alert if memory >70% of heap
```

### 7. Recommendations (prioritized)
```
IMMEDIATE (before production deployment):
1. Investigate cache eviction in application code
2. Fix to ensure cache size is bounded
3. Retest with fix to verify memory leak gone

SHORT-TERM (this week):
1. Add automated statistics refresh after database maintenance
2. Create runbook: "Post-maintenance validation checklist"
3. Monitor production for similar patterns

LONG-TERM (next sprint):
1. Implement cost analysis (can we reduce cache size?)
2. Add metrics dashboard: memory trend, cache hit rate
3. Set up continuous performance testing (weekly baseline)
```

### 8. Appendix (supporting evidence)
- Raw metrics CSV file
- K6 test results JSON
- PostgreSQL slow query log
- Application logs during spike (tar.gz)
- Previous baseline results (for comparison)

## How to correlate metrics to find root cause

### Example: Response time spike

```
OBSERVATION: Response time jumps from 1.2s to 3.5s at minute 65

Then investigate in this order:

1. Did DATABASE get slow?
   Check: Query time in database logs
   If yes: Find slow query → Fix query
   If no: Go to #2

2. Did NETWORK get slow?
   Check: I/O latency, network saturation
   If yes: Check network queue, ask ops team
   If no: Go to #3

3. Did application CPU max out?
   Check: CPU% at minute 65
   If yes: Application bottleneck → Optimize code
   If no: Go to #4

4. Did something ELSE start?
   Check: Scheduled maintenance, backups, other processes
   If yes: Reschedule or optimize
   If no: Unknown → Collect more data

Real example:
```
Minute 65 observed response time = 3.5s

Metric check:
- Database query time = 2.8s (yes, slower than before 1.1s)
- Network latency = 0.3ms (no, normal)
- CPU = 85% (yes, high but not maxed)
- Processes: backup started at 64:55 (yes!)

Hypothesis: Backup process competing for I/O with database
Evidence: Backup log shows heavy disk I/O
Solution: Reschedule backup to off-peak hours or increase I/O provisioning
```

## Common mistakes in analysis

### ❌ Mistake 1: Reporting only averages
```
BAD: "Average response time is 1.5s. Test PASSES."
WHY: Hides spikes and outliers
FIX: Report average + 95th percentile + max
    "Avg 1.5s, 95th %ile 2.8s, max 4.2s"
```

### ❌ Mistake 2: Ignoring test conditions changed
```
BAD: "Test A was 1.2s, Test B is 2.5s, so it's worse"
WHY: Maybe environment was different
FIX: Note environmental differences
    "Test A: 8 CPUs, Test B: 4 CPUs (and response is worse) → CPU-bound"
```

### ❌ Mistake 3: Confusing correlation with causation
```
BAD: "CPU is high and response time is high, so CPU is the problem"
WHY: Maybe response time being high CAUSES CPU to be high (retries, etc)
FIX: Check timeline—which happened first?
    "Response time spiked at min 60, CPU spiked at min 61 → Response time caused CPU"
```

### ❌ Mistake 4: Missing context
```
BAD: "Error rate increased from 0% to 5%"
WHY: Is 5% acceptable? Did we expect it? Why did it happen?
FIX: Compare to baseline and explain
    "Error rate baseline: 0-1%. This test: 5%. Root cause: CPU maxed at min 80."
```

### ❌ Mistake 5: Not linking back to business goals
```
BAD: Report says "Memory is 4.5GB, CPU is 95%"
WHY: Decision makers don't know if this matters
FIX: Connect to acceptance criteria
    "Memory at 4.5GB exceeds 3GB target, so production OOM risk. CPU at 95% exceeds 80% target."
```

## Reporting checklist

- [ ] Test objective is clear (what were we testing?)
- [ ] Acceptance criteria are stated (what counts as pass/fail?)
- [ ] Environment details included (version, size, date)
- [ ] Results include both averages and percentiles
- [ ] Bottleneck is identified (what caused the issue?)
- [ ] Root cause is hypothesized (why did that happen?)
- [ ] Evidence supports the conclusion (attach charts, logs)
- [ ] Recommendations are actionable (specific next steps)
- [ ] Compared to baseline or previous results
- [ ] No vague language (specific numbers, not "slow" or "high")
- [ ] Appendix includes supporting data (can someone verify this?)

## Quiz

1. Why should analysis include both averages and spikes (percentiles)?
2. What evidence should a strong report include?
3. Why is correlation between metrics important?
4. Which bottleneck takes priority: high CPU or memory growing?

## Quiz answers

1. **Averages hide problems.** If average response is 1.5s but 95th percentile is 5.8s, some customers experience unacceptable performance. Report both to show the full picture.

2. **Raw data (CSV metrics), visualizations (charts), logs (errors and timing), timeline (when things changed), and comparison to baseline.** This lets readers verify your conclusions without asking follow-up questions.

3. **Correlation helps find root cause, not just symptoms.** If latency and CPU spike at the same time, it's likely the same issue. If latency spikes but CPU is normal, it's a different problem (network, database, etc.).

4. **Growing memory** takes priority—if it's a leak, production will OOM in hours, which is a hard failure. High CPU can be mitigated (code optimization, scaling). Growth is linear and predictable; CPU can be variable.

## Common patterns in B2BI performance tests

### Pattern 1: "Perfect for first hour, then degrades"
Common causes:
- Memory leak (cache filling up)
- Connection pool exhaustion
- Log file filling disk
- Scheduled maintenance kicked in
Debug: Check heap size, connection count, disk space during test

### Pattern 2: "Error rate correlates with high CPU"
Meaning: This is EXPECTED (not a bug)
When CPU maxes, application can't handle new requests → timeouts = errors
Fix: Reduce load or optimize to lower CPU

### Pattern 3: "Response time is good but throughput is low"
Meaning: Application is CPU-bound, not responding fast
Evidence: CPU near 100%, fewer req/sec completed
Fix: Optimize CPU-intensive code, not network or database

### Pattern 4: "Throughput is good but response time is high"
Meaning: Application is queuing requests
Evidence: Queue length growing, CPU not maxed
Fix: Add parallelism, increase worker threads, or reduce request size

## Checkpoint

You should be able to:
- Trace a performance spike back to its root cause (not just observe it)
- Explain why a test passed or failed using specific evidence
- Present findings to non-technical stakeholders (execs, business)