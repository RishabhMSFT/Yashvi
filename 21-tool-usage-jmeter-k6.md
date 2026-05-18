# Tool Usage: JMeter and K6

## Overview

JMeter and K6 are common tools for generating load and validating performance. They help simulate users, APIs, and service calls to measure system behavior under demand.

## Diagram

```mermaid
flowchart LR
	A[Test Design] --> B[JMeter or K6 Script]
	B --> C[Run Load]
	C --> D[Collect Metrics]
	D --> E[Analyze Results]
```

## JMeter basics

- Strong for protocol and API testing.
- Visual test plan structure.
- Good for distributed load generation and result analysis.

## K6 basics

- Scripted in JavaScript.
- Good developer experience and CI/CD integration.
- Often easier to version-control and automate.

## Detailed tool comparison

| Feature | JMeter | K6 |
|---------|--------|-----|
| How you build tests | Visual GUI, drag and drop | Write JavaScript code |
| Best for | Protocol variety, visual debugging | Code-based, CI/CD pipelines |
| Learning curve | Moderate | Easier if you know JavaScript |
| Distributed load | Built-in, but complex | Cloud-based or Docker |
| Results analysis | Good built-in dashboards | Export to databases |
| Setup | Download and run | npm install or standalone |

## When to use JMeter

**Best choice if:**
- You need to test many different protocols (SFTP, FTPS, JDBC, SOAP)
- Your team likes visual test design
- You want to see results in real-time graphs
- You need minimal coding

**Example workflow:**
1. Open JMeter GUI
2. Add HTTP sampler
3. Configure HTTPS endpoint
4. Add response assertion
5. Run and watch results in real time

## When to use K6

**Best choice if:**
- You want test code in Git alongside application code
- You use CI/CD pipelines (Jenkins, GitHub Actions, etc.)
- You prefer JavaScript/Python coding
- You want simple, repeatable commands

**Example workflow:**
1. Write test in JavaScript (`load_test.js`)
2. Commit to Git
3. Run `k6 run load_test.js` from terminal or pipeline
4. Export results to file or database

## Real example: Testing a B2BI HTTPS endpoint

**Scenario:** Validate that an HTTPS endpoint can handle 100 requests per minute.

### Using JMeter

1. **Create thread group** (simulated users)
   - Number of threads: 10
   - Ramp-up time: 10 seconds
   - Loop count: 600

2. **Add HTTPS sampler**
   - Server: api.b2bi.company.com
   - Port: 443
   - Path: /partner/orders
   - Method: POST

3. **Add request body**
   ```json
   {
     "order_id": "12345",
     "vendor_id": "ABC",
     "total": 1000
   }
   ```

4. **Add assertions**
   ```
   Response code: 200
   Response time < 2000ms
   ```

5. **Run**
   - Click "Start"
   - Watch real-time results
   - View summary after test completes

### Using K6

1. **Write test script** (`https_load_test.js`)
   ```javascript
   import http from 'k6/http';
   import { check, sleep } from 'k6';

   export let options = {
     stages: [
       { duration: '30s', target: 10 },   // Ramp-up
       { duration: '60s', target: 10 },   // Stay at 10
       { duration: '30s', target: 0 },    // Ramp-down
     ],
     thresholds: {
       http_req_duration: ['p(95)<2000'], // 95% under 2 seconds
       http_req_failed: ['<1%'],          // Less than 1% failures
     },
   };

   export default function () {
     let res = http.post('https://api.b2bi.company.com/partner/orders', {
       order_id: '12345',
       vendor_id: 'ABC',
       total: 1000,
     });

     check(res, {
       'status is 200': (r) => r.status === 200,
       'response time < 2000ms': (r) => r.timings.duration < 2000,
     });

     sleep(1);
   }
   ```

2. **Run**
   ```
   k6 run https_load_test.js
   ```

3. **View results**
   ```
   ✓ status is 200
   ✓ response time < 2000ms
   
   ...checks................................ 100% ✓ 6000
   ...iterations............................ 100  6000
   ...http_reqs............................. 100  6000
   ...http_req_duration..................... avg=1850ms
   ...http_req_failed....................... 0%
   ```

## Parameterizing tests

Both tools should read data from external sources, not hardcode it.

**JMeter CSV data set:**
1. Add "CSV Data Set Config"
2. Point to `orders.csv`:
   ```
   order_id,vendor_id,total
   12345,ABC,1000
   12346,DEF,2000
   12347,GHI,1500
   ```
3. Use `${order_id}`, `${vendor_id}`, `${total}` in requests

**K6 JSON data:**
```javascript
import { open } from 'k6/http';

let data = open('./orders.json');
let orders = JSON.parse(data);

export default function () {
  let order = orders[Math.floor(Math.random() * orders.length)];
  http.post(..., order);
}
```

## Troubleshooting guide

- Too many failures early: verify endpoints, credentials, payload format
- Throughput too low: increase threads or virtual users gradually
- Results unstable: verify test data, environment stability, network
- Tool crashes or hangs: reduce load, simplify the script, check machine resource limits

## Hands-on goals

- Create one simple request script in either tool.
- Parameterize data such as file name, endpoint, or credentials.
- Capture response time, throughput, and error rate.

## Quiz

1. When would you choose JMeter over K6?
2. Why should test data be parameterized?
3. What three metrics should you always capture during load tests?

## Quiz answers

1. Choose JMeter when you need protocol variety, visual test design, real-time graphs, or a team that already uses JMeter. Choose K6 if you want code-based tests in Git, CI/CD integration, or JavaScript.
2. To avoid hardcoding, support multiple test cases, keep tests reusable across environments and datasets, and make it easy to change volumes without touching code.
3. Response time, throughput, and error rate are minimum. Also capture resource usage (CPU, memory, DB latency).

## Common mistakes

- Starting with too many virtual users too quickly.
- Not validating the script before load testing.
- Treating client-side errors as if they were always server-side issues.

## Checkpoint

You should be able to choose a tool based on the type of test and operational need.