# OCP Architecture: Pods, Nodes, Services

## Overview

OpenShift Container Platform (OCP) is a Kubernetes-based platform for running containerized workloads. For B2BI and performance testing, OCP affects how workloads are scheduled, scaled, observed, and connected. Understanding pods, nodes, and services is critical for diagnosing performance issues and understanding test result variations.

## Why it matters for B2BI

- **Resource limits:** If B2BI pod has 1 CPU limit but needs 2 CPUs, it gets throttled → performance test shows high latency
- **Pod restarts:** If OCP kills and restarts a pod during your test, in-memory caches are lost → throughput drops
- **Network routing:** Service discovery can have latency → affects document processing
- **Scaling:** Your load test might trigger horizontal pod autoscaling → results change mid-test
- **Node capacity:** If node runs out of memory, OCP evicts pods → your test fails unexpectedly

## Core OCP objects

### Pod
The smallest unit of deployment in OCP.
- Contains one or more containers (usually one for B2BI)
- Containers share network namespace (same IP address)
- Containers can share storage (volumes)
- Lifecycle: Created, Running, Succeeded/Failed, Deleted

**Pod example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: b2bi-processor-001
  namespace: b2bi-prod
spec:
  containers:
  - name: b2bi
    image: b2bi:11.0.1
    resources:
      requests:
        cpu: 2      # Guaranteed 2 CPU (on scheduling)
        memory: 4Gi # Guaranteed 4GB RAM (on scheduling)
      limits:
        cpu: 4      # Will be throttled if uses more
        memory: 8Gi # Will be evicted if uses more
    env:
    - name: JAVA_OPTS
      value: "-Xmx6000m"  # Heap limit
```

### Node
The worker machine where pods run.
- Can run multiple pods simultaneously
- Has finite resources: CPU, memory, disk, network
- Has taints and tolerations (control which pods can run)
- Failure of node = all pods on it fail

**Node resource allocation:**
```
Node: worker-01
Resources:
- Capacity: 16 CPUs, 64GB RAM (advertised by node)
- Allocatable: 15 CPUs, 60GB RAM (reserved for system daemons)
- Available: Variable (depends on running pods)

Running pods on worker-01:
- b2bi-processor-001: Requests 2 CPUs, 4GB RAM → Allocated
- b2bi-processor-002: Requests 2 CPUs, 4GB RAM → Allocated
- monitoring-agent: Requests 1 CPU, 2GB RAM → Allocated
- ...
Total used: 5 CPUs, 10GB RAM
Available: 10 CPUs, 50GB RAM

New pod arrives requesting 12 CPUs → CANNOT FIT → Scheduled to different node
```

### Service
A stable network endpoint for accessing pods.
- Routes traffic to pods (load balancing)
- Provides DNS name for discovery
- Decouples clients from pod IP addresses (pods are ephemeral)
- Types: ClusterIP (internal), NodePort (external port), LoadBalancer (external IP)

**Service example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: b2bi-service
  namespace: b2bi-prod
spec:
  type: ClusterIP
  selector:
    app: b2bi
    tier: processor
  ports:
  - protocol: TCP
    port: 6080      # Service port
    targetPort: 6080 # Pod port
---
Traffic flow:
1. External client: Connect to b2bi-service:6080
2. DNS resolution: b2bi-service.b2bi-prod.svc.cluster.local → 10.43.0.5
3. Service discovery: 10.43.0.5:6080 → Find pods with label "app: b2bi"
4. Load balancing: Route to pod 10.244.1.10:6080 (round-robin)
5. Container: Port 6080 running B2BI app → Request processed
```

### Deployment
Manages pods automatically (scaling, rolling updates, health checks).

**Deployment example:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: b2bi-processor
spec:
  replicas: 3  # Keep 3 pods running
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1   # Replace one at a time
      maxSurge: 1         # Can exceed target by 1
  selector:
    matchLabels:
      app: b2bi
  template:
    metadata:
      labels:
        app: b2bi
        tier: processor
    spec:
      containers:
      - name: b2bi
        image: b2bi:11.0.1
        resources:
          requests:
            cpu: 2
            memory: 4Gi
          limits:
            cpu: 4
            memory: 8Gi
        livenessProbe:    # Is pod still alive?
          httpGet:
            path: /health
            port: 6080
          initialDelaySeconds: 60
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:   # Ready to accept traffic?
          httpGet:
            path: /ready
            port: 6080
          initialDelaySeconds: 30
          periodSeconds: 5
```

When you deploy this:
- OCP starts 3 pods with B2BI:11.0.1
- If a pod becomes unhealthy, OCP kills it and starts a new one
- If you push a new version 11.0.2, OCP gradually replaces pods (one at a time)

### Route
Exposes services outside the cluster (external access).

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: b2bi-external
spec:
  host: b2bi.mycompany.com
  to:
    kind: Service
    name: b2bi-service
  tls:
    termination: edge    # SSL at ingress
```

Traffic flow:
```
Internet Client
    ↓ HTTPS to b2bi.mycompany.com (port 443)
OCP Ingress Controller (reverse proxy)
    ↓ HTTP to b2bi-service:6080 (internal)
Service (load balancer)
    ↓ Route to one of 3 pods
Pod (B2BI app on port 6080)
    ↓ Response
Back to client
```

## Request path through OCP: End-to-end walkthrough

### Scenario
B2BI is deployed with 3 pods on 2 nodes. A partner sends an SFTP document that triggers a web API call to B2BI.

```
Step 1: Partner calls API
URL: https://b2bi.mycompany.com/api/documents/process
Target: Production B2BI system

Step 2: Ingress controller intercepts
OCP router resolves DNS: b2bi.mycompany.com → OCP ingress IP
Inspects Route rule: Route "b2bi-external" routes to Service "b2bi-service"
Decrypts TLS (terminates HTTPS)

Step 3: Service load balances
Service checks: Which pods have label "app: b2bi" and are "Ready"?
Pods available:
  - 10.244.1.10:6080 (pod-1, worker-01) ✓ Ready
  - 10.244.1.11:6080 (pod-2, worker-01) ✓ Ready
  - 10.244.2.5:6080 (pod-3, worker-02) ✓ Ready
Service chooses: Round-robin → Next is pod-1
Routes HTTP request to 10.244.1.10:6080

Step 4: Request arrives at pod
Pod is on worker-01
Container inside pod: B2BI app listening on port 6080
B2BI receives: POST /api/documents/process

Step 5: B2BI processes
Reads from local disk cache (if exists)
Queries database (separate service): b2bi-db.b2bi-prod.svc.cluster.local
Writes log to stdout (collected by OCP logging)

Step 6: Response sent back
B2BI sends HTTP 200 OK
Response travels: Pod → Service → Ingress → Client
Client receives: Success, document uploaded ID = 12345

Timing from start to end: ~200ms
50ms: Network + routing
50ms: B2BI API handling
100ms: Database query
```

## Resource limits and performance

### How resource requests work

When you specify:
```yaml
resources:
  requests:
    cpu: 2
    memory: 4Gi
  limits:
    cpu: 4
    memory: 8Gi
```

OCP scheduler says:
- "This pod needs AT LEAST 2 CPUs and 4GB RAM guaranteed"
- "This pod can use UP TO 4 CPUs and 8GB RAM"

**Scheduling example:**
```
Cluster nodes:
- worker-01: Free 3 CPUs, 8GB RAM
- worker-02: Free 5 CPUs, 16GB RAM

New pod requests: 2 CPU, 4GB
OCP chooses: worker-01 (still has 3 CPUs, 8GB RAM available)
After scheduling: worker-01 has 1 CPU, 4GB RAM free

Another pod requests: 2 CPU, 4GB
OCP schedules: worker-02 (worker-01 doesn't have 2 CPUs guaranteed)

Third pod requests: 2 CPU, 4GB
OCP tries to schedule → Neither node has space → Pod PENDING (waits)
```

### How limits affect performance

```
Pod request: 2 CPU limit
Application code tries to use 3 CPUs (spawn 3 threads)

Result:
- Threads 1-2: Execute normally
- Thread 3: Gets throttled (queued, waits for CPU)
- Application sees: 3 threads, but only 2x speed (not 3x)
- Perceived issue: "Performance is slow" or "throughput is low"

During performance test:
- Test sends 150 requests/sec
- Each request spawns threads
- If CPU limit too low, requests queue → latency increases → test fails
```

### Solution strategy

**Before performance testing:**

1. Baseline application: How many CPUs used at normal load?
2. Set resource request to that number
3. Set limit 20% higher (headroom)
4. Run test → Measure if hitting limits
5. If CPU usage at 95% of limit → Increase limit and retest

Example:
```
Application baseline: 1.5 CPUs at normal load
- request: 1.5 CPU
+ limit: 2.0 CPU (33% headroom)

Test result: CPU usage 1.9 CPU → GOOD (not throttled)
```

vs. Wrong setup:
```
Application baseline: 1.5 CPUs
- request: 0.5 CPU (too low)
- limit: 0.5 CPU (too low)

Test result: CPU usage throttled, latency increases, test fails
Mistake: Didn't reserve enough CPU
```

## Pod lifecycle and rescheduling

### Normal pod lifecycle
```
1. PENDING
   Pod created, waiting for scheduler to find node
   → Scheduled: Node found with resources
   
2. RUNNING
   Container started, health checks passing
   → Ready: Accepting traffic
   
3. TERMINATING (if pod killed)
   Graceful shutdown: App has 30 seconds to cleanup
   → Terminated: Process exits
   
4. DELETED
   Pod removed from cluster
```

### What happens when pod restarts

```
SCENARIO: B2BI pod crashes (OOM, segfault)

Timeline:
- 10:00:00 Pod running, processed 5000 documents
- 10:00:15 Pod memory hits 8GB limit
- 10:00:16 OCP detects pod using too much RAM → Kills pod
- 10:00:17 Pod terminated, logs flushed
- 10:00:18 OCP detects pod dead → Starts new pod
- 10:00:45 New pod started, health check passes → Ready

Impact on performance test:
- Test running with 150 req/min
- At 10:00:16: Pod dies, in-flight requests fail (error spike)
- At 10:00:18-10:00:45: New pod starting (no capacity)
- Request queue builds up → Later requests see higher latency
- Test metrics show: Error rate spike + latency spike at 10:00:16

Root cause visible after analysis:
- Pod restart was EXPECTED because memory limit too low
- Not a code bug, infrastructure configuration issue
```

## Service discovery and network latency

### DNS lookups

When B2BI tries to connect to database:
```java
Connection conn = DriverManager.getConnection("jdbc:postgresql://b2bi-db.b2bi-prod.svc.cluster.local:5432/b2bi");
```

OCP DNS resolution:
```
1. Pod makes DNS query: b2bi-db.b2bi-prod.svc.cluster.local?
2. OCP CoreDNS intercepts → Looks in cluster records
3. Finds: Service "b2bi-db" in namespace "b2bi-prod"
4. Service has 3 endpoint pods (replicas):
   - 10.244.1.50:5432
   - 10.244.1.51:5432
   - 10.244.2.30:5432
5. DNS returns: One of the above (round-robin)
6. Application connects to that IP

Timing:
- Local cache: <1ms
- DNS query + resolution: 5-10ms (first time), <1ms (cached)
- Network latency to endpoint: 1-5ms
```

### Service mesh awareness

If using OCP service mesh (Istio/Red Hat ServiceMesh):
```
Normal path:  App → Service → Pod
Mesh path:    App → Sidecar → Service → Sidecar → Pod

Mesh adds:
- 2-5ms per request (proxy overhead)
- Retry logic (automatic)
- Circuit breaker (fail fast if target down)
- Metrics collection (observability)

During performance test:
- Without mesh: 150 req/sec
- With mesh: 130 req/sec (13% overhead)
- If mesh detecting cascading failures: Error rate increases
```

## Scaling and performance testing implications

### Horizontal Pod Autoscaling (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: b2bi-autoscaler
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: b2bi-processor
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70  # Scale up when avg CPU > 70%
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 75  # Scale up when avg memory > 75%
```

**During performance test:**
```
Load ramp:
- t=0: 1 req/sec, 1 pod, CPU 5% → No action
- t=5min: 50 req/sec, 1 pod, CPU 35% → No action
- t=10min: 100 req/sec, 1 pod, CPU 70% → Threshold hit
- t=10min:30sec: 100 req/sec, now 2 pods, CPU 35% each
- t=11min: 100 req/sec, still 2 pods, steady state

Impact on test:
- Throughput increases at t=10min (more pods = more processing)
- response time DECREASES (less queuing)
- Test metrics show IMPROVEMENT after t=10min
- BUT: This is due to scaling, not code improvement
- Conclusion: If you want to test scale-up behavior, it's expected
             If you want to test fixed capacity, disable HPA during test
```

## Troubleshooting OCP issues during performance tests

### Problem: Random pod restarts during test

Symptoms:
```
Test running: Throughput is steady
At random time: Pod dies and restarts
Error rate spikes: 5-10%
Latency spikes: From 1.2s avg to 3.5s avg
Question: Why?
```

Investigation:
```
1. Check pod logs: oc logs POD_NAME
   - If OOM: "Cannot allocate memory" → Increase memory limit
   - If segfault: "Killed signal 9" → Code bug or limit hit
   - If timeout: "Thread timeout" → Pod too busy

2. Check node capacity: oc describe node NODE_NAME
   - Allocatable: 16 CPUs, 64GB RAM
   - Requested: Sum of all pod requests
   - Actual usage (metrics): 95% CPU, still 20GB RAM free
   → Pod killed because CPU exhausted (even though RAM free)

3. Check HPA: oc describe hpa
   - Current replicas: 3 (but you expected 5)
   - Reason: HPA not scaling up fast enough
   → Scale timeout: 3 minutes between scale events

Solution:
- If OOM: Increase memory limit by 50%
- If CPU throttled: Increase CPU limit
- If HPA not scaling: Lower CPU threshold from 70% to 50%
```

### Problem: High latency during test despite low CPU

Symptoms:
```
CPU: 40% (Plenty of headroom!)
Latency: 2.5s (Should be <1s)
Throughput: 50 req/sec (Should be 150 req/sec)
Question: Why is CPU low but latency high?
```

Investigation:
```
1. Check network: oc get pod -o wide
   - Pods scattered across 5 nodes
   - Average cross-node latency: 10ms (Inter-node)
   vs. same-node latency: 1ms
   
2. Check service endpoints: oc get endpoints b2bi-service
   - 5 endpoints spread across nodes
   - 50% of requests cross-node → avg latency 5ms from network alone
   
3. Check database connection: oc exec POD -- telnet db-service 5432
   - Database in different namespace (different network path)
   - Connection has 15ms latency
   → Each query: 15ms (network to db) + 20ms (query) + 15ms (back) = 50ms per query!

Solution:
- Pod affinity: Schedule B2BI pods on same nodes as database
- Or: Move database to faster network tier
- Or: Accept that cross-node communication adds latency
```

### Problem: Pod not becoming ready during test

Symptoms:
```
Deploy pod, waiting for ready
timeout: Takes >2 minutes to become ready
Question: Why so slow?
```

Investigation:
```
1. Check readiness probe: oc describe pod POD_NAME
   - Readiness check: GET /ready (every 5 seconds)
   - First check PASSED at 60 seconds
   - Why? Application takes 60 seconds to initialize
   
2. During test: New pods keep restarting
   - Each restart: 60 second startup time
   - 3 pods × 60 sec = 3 minutes total downtime during scale event
   → Throughput drops, latency spikes

Solution:
- Increase initialDelaySeconds to 120 (give app more time)
- Run startup in background, let app serve / ready quickly
- Cache initialization data (reduce startup steps)
```

## OCP monitoring during performance tests

Quick checks to run during test:
```bash
# Watch pod CPU and memory
oc top pods -l app=b2bi --containers

# Watch node capacity
oc top nodes

# Check for evicted pods
oc get events -n b2bi-prod | grep Evicted

# Check HPA status
oc get hpa b2bi-autoscaler -w

# Follow pod logs
oc logs -f POD_NAME

# Check service endpoints
oc get endpoints b2bi-service
```

## Quiz

1. What is the difference between a pod and a node?
2. What does a service provide in OCP?
3. Why do resource limits matter for B2BI performance?
4. What happens to a performance test when a pod restarts mid-test?

## Quiz answers

1. **Pod** is a container (application instance); **Node** is the machine running pods. One node can run multiple pods. If node fails, all its pods fail.

2. **Service** provides stable networking for accessing pods. It load-balances traffic to multiple pods and provides DNS discovery so clients don't need to know pod IP addresses.

3. **Resource limits** cap CPU and memory. If B2BI hits its limit, OCP throttles it (CPU) or kills it (memory). A performance test might fail not because of code, but because of incorrect resource limits. Understanding limits helps distinguish between app issues and infrastructure configuration issues.

4. **Pod restart causes** errors from in-flight requests, loss of in-memory caches, queuing of later requests, and temporary throughput drop. If this happens mid-test, you'll see error rate spike and latency spike at that moment—not because of code, but because of failure + recovery.

## Checkpoint

You should be able to:
- Explain how a request reaches a pod through a service
- Identify where resource limits apply and impact performance
- Describe what happens when a pod is rescheduled mid-test
- Diagnose basic OCP-related performance issues