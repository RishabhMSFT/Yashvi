# OCP Monitoring and Impact of OCP on Performance Tests

## Overview

Monitoring in OCP helps determine whether performance results are caused by the application, the container platform, or the underlying infrastructure. Without monitoring, you risk measuring infrastructure artifacts instead of application performance. It is essential for trustworthy performance testing.

**Core insight:** A slow performance test might not be a code problem—it might be OCP platform throttling, pod restarts, resource contention, or cluster saturation.

## Why OCP affects test results

### Problem 1: Resource Limits Invisible to Application
```
Application thinks it has 4 CPUs available (requests: 4)
Actually has CPU limits: 2
Result: Threads spawn expecting speed, but throttled
Symptom: Latency increase (not from code, from throttling)
```

### Problem 2: Pod Restarts mid-test
```
Test running: 100 req/sec processing
At min 45: Pod memory hits limit → OCP kills pod
At min 46: New pod starts (no capacity for requests)
At min 47: New pod ready, throughput recovers
Result: Error spike + latency spike visible in test results
But cause: Infrastructure, not application
```

### Problem 3: Noisy neighbors (other pods on same node)
```
Your B2BI pod: Requests 2 CPUs
Monitoring agent: Requests 1 CPU
Database pod: Requests 1 CPU
Scheduler: All fit on 8-CPU node, all scheduled there

During your test:
- B2BI pod needs full 2 CPUs
- Monitoring needs 0.2 CPUs (spiky)
- Database query gets expensive: needs 1.5 CPUs

Total needed: 3.7 CPUs, only 8 available
Result: One or more pods get throttled
Your test latency spikes, but it's NOT about B2BI code
```

### Problem 4: Cluster-wide bottleneck
```
Test starts: 150 req/sec
Node capacity exhausted: New pods can't be scheduled
HPA tries to scale: No nodes available → Pods pend
Result: Throughput plateaus below target, looks like app bug
Actually: Cluster out of capacity
```

## Comprehensive monitoring during tests

### Phase 1: BEFORE test (establish baselines)

```bash
# Record node state
oc top nodes > nodes_before.txt
  NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
  worker-01  3            20%    16Gi            50%
  worker-02  2            13%    18Gi            56%
  worker-03  1            6%     8Gi             25%

# Record available resources
oc describe nodes | grep -E "Allocatable|Allocated" > capacity_before.txt

# Get pod baseline
oc get pods -n b2bi-prod > pods_before.txt

# Check HPA state
oc describe hpa b2bi-autoscaler > hpa_before.txt
  Desired Replicas: 3
  Current Replicas: 3
```

### Phase 2: DURING test (collect metrics)

**On each of 3 intervals (start, middle, end):**

```bash
# Interval 1: At test start (t=0)
oc top pods -n b2bi-prod --containers > metrics_t0.txt
oc top nodes > nodes_t0.txt
oc get events -n b2bi-prod > events_t0.txt

# Interval 2: At test middle (t=60min)
oc top pods -n b2bi-prod --containers > metrics_t60.txt
oc top nodes > nodes_t60.txt
oc get events -n b2bi-prod > events_t60.txt

# Interval 3: At test end (t=120min)
oc top pods -n b2bi-prod --containers > metrics_t120.txt
oc top nodes > nodes_t120.txt
oc get events -n b2bi-prod > events_t120.txt
oc get pods -n b2bi-prod > pods_t120.txt

# Continuous collection during test (separate terminal)
oc top pods -n b2bi-prod --containers -w > continuous_metrics.log &
```

### Phase 3: AFTER test (save results)

```bash
# Pod restart history
oc describe pods -n b2bi-prod | grep -A 5 "Name:" > pod_states_end.txt

# Final resource state
oc top pods -n b2bi-prod --containers > metrics_final.txt

# All cluster events during test window
oc get events -n b2bi-prod --sort-by='.lastTimestamp' > cluster_events_full.txt
```

## Key metrics to monitor during perf test

### 1. Pod CPU and Memory

Track for **each B2BI pod**:
```
Pod Name          CPU Requests  CPU Limit  Current CPU  % of Limit  Memory Requests  Memory Limit  Current Memory  % of Limit
b2bi-processor-1  2 cores       4 cores    2.8 cores    70%         4Gi              8Gi           5.2Gi           65%
b2bi-processor-2  2 cores       4 cores    3.2 cores    80%         4Gi              8Gi           6.1Gi           76%
b2bi-processor-3  2 cores       4 cores    1.5 cores    37%         4Gi              8Gi           3.8Gi           47%
```

**What it means:**
- Pod-1: CPU near limit (80%) → Getting throttled
- Pod-2: CPU even higher (80%) → Severely throttled
- Pod-3: Low CPU (37%) → Can handle more, but others can't
- Issue: Uneven load distribution OR CPU limit too low

### 2. Node saturation

Track for **each node hosting B2BI**:
```
Node Name   CPUs Total  CPU Reserved (system)  CPU Allocated (pods)  CPU Free  CPU Available for Burst
worker-01   8 cores     1 core                3 cores               4 cores   4 cores
worker-02   8 cores     1 core                3 cores               4 cores   2 cores (one pod throttled)
worker-03   16 cores    2 cores               4 cores               10 cores  10 cores
```

**What it means:**
- worker-02: Even though 4 cores free, one pod throttled (uneven distribution)
- worker-03: Plenty of capacity
- Issue: Node affinity might be forcing pods onto congested node

### 3. CPU throttling rate

During test, collect this metric (from Prometheus if available):
```
container_cpu_cfs_throttled_periods_total
container_cpu_cfs_periods_total

Throttle ratio = throttled / total

Example:
- Pod-1 throttled periods: 1,000
- Pod-1 total periods: 5,000
- Throttle percentage: 20%

High throttle % = Pod spending time waiting for CPU available
```

**During test analysis:**
```
If throttle % increases from 5% to 25% during test:
- Early test: Normal, some throttling expected
- Late test: Heavy throttling → CPU limit is the bottleneck
Conclusion: Application isn't slow, CPU limit is too low
```

### 4. Memory pressure

Watch for these events:
```
Pod events to look for:
- "Memory limit exceeded" → Pod getting killed
- "Eviction manager" → Node running out of memory, evicting pods

Check node memory:
Node memory allocatable: 30Gi
Pods requesting: 25Gi
Pods actual usage: 28Gi (oversubscribed!)
Result: Any pod exceeding its request can be evicted
```

### 5. Pod restart history

After test, count:
```bash
oc describe pods -n b2bi-prod | grep -E "Restart Count"
  b2bi-processor-1: Restart Count: 0
  b2bi-processor-2: Restart Count: 2  ← Restarted during test!
  b2bi-processor-3: Restart Count: 0
```

**Impact on test:**
```
Pod-2 restarted 2 times:
- First restart: minute 45 (visible as latency spike)
- Second restart: minute 89 (visible as error spike, throughput drop)

If these align with test result anomalies → Infrastructure issue
If test results smooth except for these moments → Restart caused issue
```

### 6. HPA scaling events

Watch:
```bash
oc describe hpa b2bi-autoscaler -w
```

Expected during ramp-up:
```
Time    Event                              Replicas  Reason
t=0     Initial state                      3         -
t=10min Metrics collected (CPU 65%)        3         No action
t=15min Metrics collected (CPU 72%)        4         Scaling up (CPU > 70%)
t=20min New pod ready                      4         -
t=25min Metrics collected (CPU 68%)        4         Stable
```

**If HPA acts unexpectedly:**
```
t=30min Metrics collected (CPU 75%)        4         Should scale to 5
        But: No action                     4         Why not scaling?

Possible reasons:
1. Max replicas reached (check hpa spec)
2. Scale-up cooldown (OCP waits 3 min between scale events)
3. Metrics not updating (check metrics server)

During test: If HPA doesn't scale when it should, throughput plateaus
```

### 7. Cross-node network latency

If pods scatter across nodes:
```
Pod-1 on worker-01
Pod-2 on worker-02
Pod-3 on worker-01

Pod-1 calling Pod-2:
- Same node latency: 1ms
- Cross-node latency: 15ms
- Difference: 14ms added to every inter-pod call

During test:
- Before 10-min mark: All pods on worker-01 (1ms latency)
- After scale-up: New pods on worker-02 (15ms latency)
- Average latency increases by 5-10ms (visible in results)
- Cause: OCP placement, not application
```

## Real example: Analyzing test metrics during performance test

### Scenario
2-hour B2BI load test. Monitoring revealed something strange: throughput drops after 90 minutes even though load is constant.

### Before-test baseline
```
Cluster state (t=-5min):
- Nodes: 3 (worker-01/02/03, all healthy)
- Pods: B2BI x3, DB x1, Monitoring x1
- Node CPU: 25-35% used
- Pod CPU (each): 0.5-0.8 cores
- Memory: No concerns
```

### During test: Raw metrics timeline

```
TIME    APP Latency  APP Throughput  CPU (pods)        Memory (pods)   EVENTS
t=0     0.8s         150 req/sec     0.5c, 0.5c, 0.5c  4.1Gi, 4.0Gi.. -
t=30m   0.9s         150 req/sec     1.8c, 1.8c, 1.8c  4.3Gi, 4.1Gi.. -
t=60m   1.1s         148 req/sec     2.5c, 2.5c, 2.5c  5.2Gi, 5.1Gi.. HPA: 4th pod starting
t=75m   1.5s         140 req/sec     2.8c, 2.9c, 2.8c  5.8Gi, 5.9Gi.. HPA scaling complete (4 pods)
t=90m   2.8s         95 req/sec      3.8c, 3.9c, 3.8c  6.5Gi, 6.4Gi.. 🚨 Pod-2 restarts
t=100m  1.8s         130 req/sec     2.2c, 1.5c, 2.4c  4.2Gi, 3.8Gi.. Pod-2 restarted, cache cold
t=110m  1.2s         145 req/sec     1.9c, 1.8c, 1.9c  4.0Gi, 3.9Gi.. Recovery
t=120m  1.0s         150 req/sec     1.8c, 1.8c, 1.8c  4.1Gi, 4.0Gi.. Normal
```

### Analysis: What happened?

**Timeline analysis:**
```
t=0-60m:  Ramping up to 4 pods, metrics rising steadily → EXPECTED
t=60-90m: Memory grows from 5.2Gi to 6.5Gi (high but not limit at 8Gi)
          CPU approaches limit (2 cores request, growing to 3.9)
          Throughput already declining (slight, not critical yet)
          
t=90m:    SPIKE - Pod-2 restarts unprompted
          At this exact moment:
          - Throughput drops from 140 to 95 req/sec (-32%)
          - Latency spikes from 1.5s to 2.8s (+87%)
          - Pod-2 marked "Restarting", then "Pending", then "Running"
          
t=90-100m: Pod-2 coming back online
           - Requests initially queued (no third processor)
           - Latency stays high (1.5-2.8s)
           - Pod-2 comes back at t=100m, cache is cold (no stored state)
           
t=100-120m: Recovery
            - Pod-2 now handling requests
            - Latency drops back to normal (1.2-1.0s)
            - Throughput back to 145-150 req/sec
```

### Root cause investigation

**Question 1: Why did Pod-2 restart?**

Check pod description:
```
Last State:     Terminated
Reason:        OOMKilled
Exit Code:     137
Message:       The pod was killed by the kernel's out-of-memory killer
```

That's the answer: **Pod killed by OOMKilled** (Out of Memory Killer)

**Question 2: Why OOM if limit is 8Gi?**

Check metrics at time of kill:
```
Memory usage at t=90m
- Pod-1: 6.5Gi
- Pod-2: 6.4Gi  ← This one killed
- Pod-3: 6.2Gi
- Other pods: Total 1.8Gi
Node total: 21.2Gi allocated to pods
Node allocatable: 30Gi (so enough total space)

Wait, Pod-2 at 6.4Gi, limit is 8Gi. Why OOM at 6.4?
```

**Deeper investigation: Node memory pressure**

```
Check node at t=90m:
Node memory allocatable: 30Gi
Current usage of pods: 21.2Gi
OS daemons (kubelet, monitoring, etc): 3Gi
Buffer (reserved): 2Gi
Available: 30 - 21.2 - 3 - 2 = 3.8Gi

Eviction threshold (set by OCP): If available < 5% = 1.5Gi
Available: 3.8Gi > 1.5Gi, so should be OK...

BUT: Memory fragmentation + spike
- At t=89min: Memory 6.2Gi, available 4.0Gi (safe)
- At t=90min: Memory requests spike (sudden query hits)
- Memory growth: 6.2 → 6.4Gi in 30 seconds
- Available shrinks: 4.0 → 3.6Gi (below safety threshold)
- Eviction triggered: Kill pod with highest memory usage = Pod-2
```

### Why Pod-2 specifically?

```
All pods similar size, why Pod-2?
Look at restart count columns:
- Pod-1: Last restart 15 days ago, stable
- Pod-2: Last restart yesterday (latest restart) ← Least stable
- Pod-3: Never restarted (most stable)

OCP Eviction priority:
1. Kill pods exceeding requests first
2. Of those, kill least-stable pods first (recent restarts are weak signal of instability)
3. Pod-2 lost the lottery
```

### What the test report should say

```
FINDINGS:

1. PRIMARY ISSUE: Memory overcommitment
   - Node allocated 21.2Gi out of 30Gi
   - At peak load, pods requested additional memory
   - Eviction triggered on least-stable pod
   
2. ROOT CAUSE OF SPIKE:
   - Pod-2 OOMKilled at t=90min
   - Caused 32% throughput drop and 87% latency spike
   - Recovery took 10 minutes (pod restart latency + cold cache rebuild)
   
3. IS THIS A CODE BUG?
   - No. Memory usage is normal for the workload.
   - Issue: Insufficient headroom in OCP for this workload
   
4. RECOMMENDATION:
   a) Increase memory request per pod from 4Gi to 5Gi
      (Pods actually using 6-6.5Gi, so 5Gi still tight, but safer)
   b) Run test again with revised resource spec
   c) Add memory monitoring alerts at 75% and 90% usage
   d) Consider vertical pod autoscaling (VPA) for automatic sizing
   
5. CONCLUSION:
   - Test did not fail due to application code
   - Test failed due to OCP resource constraint
   - After fix, retest to confirm code meets performance goals
```

## Troubleshooting OCP issues revealed by performance test metrics

### Issue 1: Latency increases mid-test (sudden)

Check:
```
1. Pod restarts?      oc get events | grep -i restart
2. CPU throttling?    Check container_cpu_cfs_throttled_periods_total
3. Memory pressure?   oc describe nodes | grep -i pressure
4. HPA scaling?       oc describe hpa | grep "Last Scale"

Most common: Pod restart or HPA scaling not keeping up
Solution: Increase HPA scale-up rate or pod memory/CPU
```

### Issue 2: Throughput plateau (can't get above X req/sec)

Check:
```
1. Pod CPU at limit?  If all pods 95%+ CPU → CPU is bottleneck
2. Node CPU maxed?    If node level 90%+ CPU → Cluster bottleneck
3. HPA not scaling?   If podA requesting scale → Check max replicas
4. Queue building?    If request queue grows → Pods too slow

If pod CPU maxed:
  - Increase CPU limit by 20%
  - Retest
  - If throughput improves 20% → CPU was bottleneck
  - If same → Something else is bottleneck
```

### Issue 3: Consistent high latency (not spikes)

Check:
```
1. Noisy neighbors?   Other pods on same node?
2. Bad affinity?      Pods spread across nodes (cross-node latency)?
3. Slow database?     DB queries taking 100ms+ instead of 20ms?
4. Network throttle?  Pod-to-DB network saturation?

Debug cross-node latency:
  oc get pods -o wide | grep node
  If all B2BI on different nodes → High inter-pod latency
  Solution: Pod affinity rules to co-locate pods
```

## Metrics interpretation guide

| Metric | Normal | Warning | Critical |
|--------|--------|---------|----------|
| Pod CPU (% of limit) | 25-50% | 50-75% | 75%+ |
| Pod Memory (% of limit) | 40-60% | 60-80% | 80%+ |
| Node CPU (% allocatable) | 40-60% | 60-75% | 75%+ |
| Node Memory (% allocatable) | 50-70% | 70-85% | 85%+ |
| Restart count | 0 restarts | 1-2 restarts | 3+ restarts |
| Eviction rate | 0 | 0 | Any is problematic |

## Quiz

1. Which OCP metrics help you detect memory pressure?
2. How can CPU throttling affect a performance test?
3. Why is it important to correlate cluster events with test spikes?
4. If a pod restarts mid-test, how should this be reported?

## Quiz answers

1. **Pod memory usage % of limit** (approaching 100% = eviction risk), **Node memory pressure** (events showing "memory.available below eviction threshold"), **Restart count increases** (means pod has been killed before), **OOMKilled status** (confirmed memory issue).

2. **CPU throttling causes threads to wait for available CPU.** If pod is throttled, it processes requests slower. Performance test sees higher latency even though code is fine. By monitoring throttle rate, you can identify if infrastructure limiting you.

3. **Cluster events (restarts, scaling, evictions) happen at specific times. Test result anomalies (latency spike, error spike, throughput drop) also happen at specific times.** If they align, the cluster event caused the result anomaly. If they don't align, it's a separate issue. Correlation proves causation.

4. **Pod restart mid-test should be reported as an infrastructure observation.** Note: (a) When it happened (what test minute), (b) Why it happened (OOM, liveness probe failure, etc), (c) Impact (throughput dropped X%, latency spiked to Y). Then: (d) Root cause (e.g., memory limit too low), (e) Fix (increase limit and retest). This proves whether the test failure is due to code or config.

## Checkpoint

You should be able to:
- Connect OCP telemetry to a test result and explain cause-effect
- Distinguish OCP issues from application issues using metrics
- Diagnose pod restarts, scaling delays, and resource exhaustion
- Report findings in a way that drives decisioning (fix code vs fix config)