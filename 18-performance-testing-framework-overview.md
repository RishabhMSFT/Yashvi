# Performance Testing Framework Overview

## Overview

A performance testing framework is the structure that makes tests repeatable, maintainable, and trustworthy. It includes scripts, test data, execution strategy, monitoring hooks, and reporting.

## Diagram

```mermaid
flowchart TB
	A[Test Scenarios] --> B[Scripts]
	B --> C[Test Data]
	B --> D[Execution Engine]
	D --> E[Metrics / Logs]
	E --> F[Reports]
	F --> G[Trend Analysis]
```

## Core framework parts

- Test scenarios and workload models.
- Parameterized scripts.
- Test data management.
- Environment setup and teardown.
- Result collection and log correlation.
- Reporting and defect tracking.

## Why a framework matters

- It reduces manual effort.
- It makes repeated runs comparable.
- It supports baseline and regression analysis.

## What beginners should focus on

- Reusability of scripts and data.
- Clear separation between test logic and environment details.
- Consistent measurement methods.

## Why a framework matters: The journey from script to framework

**Without a framework (bad way):**
- Developer writes a one-off JMeter script
- Script has hardcoded endpoints, credentials, file paths
- Script works only in that one environment
- Next person does not know how to run it
- Cannot compare results between runs
- Must rewrite for the next test

**With a framework (good way):**
- Framework defines test scenarios
- Scripts are parameterized (read from config files)
- Tests can run in dev, test, or production by changing config
- Tests store results in a structured format
- Can compare results from Jan, Feb, March
- Can see if performance is getting better or worse
- Next person can run the same test without rewriting

## End-to-end framework example

**Directory structure:**
```
b2bi-perf-framework/
├── scenarios/
│   ├── baseline.yaml
│   ├── peak_load.yaml
│   └── stress.yaml
├── scripts/
│   ├── jmeter_sftp_test.jmx
│   ├── setup.sh
│   └── cleanup.sh
├── data/
│   ├── orders_100.csv
│   ├── orders_500.csv
│   └── orders_1000.csv
├── config/
│   ├── dev.properties
│   ├── test.properties
│   └── prod.properties
├── results/
│   └── 2024-05-18_baseline.jtl
└── reports/
    └── 2024-05-18_baseline_report.html
```

**File contents:**

`config/test.properties`
```
SFTP_HOST=sftp.test.company.com
SFTP_PORT=2222
SFTP_USER=testuser
SFTP_PASSWORD=testpass
SFTP_PATH=/incoming/b2bi/orders
DATABASE_HOST=test-db.local
DATABASE_NAME=b2bidb_test
BASELINE_LATENCY=5000  # milliseconds
BASELINE_THROUGHPUT=100  # docs per hour
```

`scenarios/baseline.yaml`
```
name: Baseline Test
description: Test normal daily load
workload:
  documents_per_hour: 100
  test_duration_minutes: 60
  document_size: medium
success_criteria:
  max_average_latency_ms: 5000
  max_p95_latency_ms: 8000
  min_throughput_docs_per_min: 1.5
  max_error_rate_percent: 1
```

**Running a test:**
```
# Source the config for test environment
source config/test.properties

# Run setup
./scripts/setup.sh

# Run the JMeter test
jmeter -n -t scripts/jmeter_sftp_test.jmx \
  -Jhost=$SFTP_HOST \
  -Jport=$SFTP_PORT \
  -Juser=$SFTP_USER \
  -Jpass=$SFTP_PASSWORD \
  -Jduration=60 \
  -l results/2024-05-18_baseline.jtl

# Generate report
python generate_report.py results/2024-05-18_baseline.jtl \
  -c scenarios/baseline.yaml \
  -o reports/2024-05-18_baseline_report.html

# Cleanup
./scripts/cleanup.sh
```

**Result:** Same framework, different config values, repeatable tests that you can compare over weeks and months.

## Framework design principles

**Principle 1: Parameterize everything that changes**

DON'T do this:
```
sftp_host = "sftp.company.com"  # HARDCODED - changes every test!
```

DO this:
```
sftp_host = config["SFTP_HOST"]  # Reads from config file
```

**Principle 2: Separate data from logic**

DON'T do this:
```
documents = [100 purchase orders embedded in the script]
```

DO this:
```
documents = read_csv_file("data/orders_100.csv")  # Reads from file
```

This lets you change volume (100, 500, 1000 docs) without touching the script.

**Principle 3: Reuse common setup**

Create shared functions:
```
def setup_environment():
  - Start B2BI service
  - Clear input folder
  - Reset database test data
  - Load test certificates
  - Verify SFTP adapter is listening
  
def cleanup_environment():
  - Collect logs and metrics
  - Archive results
  - Reset database
```

**Principle 4: Correlate with unique IDs**

Each document needs a unique ID so you can trace it:
```
Document: 2024-05-18-001
- Sent: 10:00:01.234
- Received: 10:00:01.567
- Started processing: 10:00:01.890
- Completed: 10:00:07.100
- Latency: 6.0 seconds
- Status: SUCCESS
```

**Principle 5: Store results for trend comparison**

Save results in a database or CSV:
```
Date, Scenario, Throughput, AvgLatency, P95Latency, ErrorRate
2024-05-16, baseline, 100.2, 5.1, 8.3, 0.3%
2024-05-17, baseline, 101.1, 5.0, 8.1, 0.2%
2024-05-18, baseline, 102.0, 4.9, 7.9, 0.1%
```

Now you can plot a graph and see if performance is improving.

## Real B2BI framework example

**Test goal:** Ensure SFTP inbound can handle 500 docs/hour.

**Framework parts:**

1. **Test data** (`data/orders_500.csv`)
   - 500 sample X12 purchase orders
   - Realistic values, different vendors, amounts

2. **JMeter script** (`scripts/jmeter_sftp_test.jmx`)
   ```
   - Read config from properties file
   - Loop through orders_500.csv
   - Send each file via SFTP
   - Measure response time
   - Record success/failure
   ```

3. **Setup script** (`scripts/setup.sh`)
   ```
   - Start B2BI
   - Create test SFTP folder
   - Clear any previous data
   - Enable SFTP adapter
   ```

4. **Config file** (`config/test.properties`)
   ```
   SFTP_HOST=localhost
   SFTP_PORT=2222
   SFTP_USER=testuser
   DOCS_PER_MINUTE=8.333  # 500 per hour
   TEST_DURATION=60
   ```

5. **Run command**
   ```
   ./setup.sh
   jmeter -n ... 
   python analyze.py results/sftp_500_20240518.jtl
   ./cleanup.sh
   ```

**Next time you want to run the same test:** Just run the same command. Everything is reusable.

## Hands-on goals

- Sketch a framework for B2BI document submission.
- Identify where input data, credentials, and endpoints should live.
- Explain how results should be stored and compared over time.

## Quiz

1. Why is a framework better than a one-off script?
2. What parts of a framework should be parameterized?
3. Why is trend analysis important for performance testing?

## Quiz answers

1. A framework makes tests REUSABLE (run them again without rewriting), REPEATABLE (run the same test with the same results), and COMPARABLE (see if a change improved performance).
2. Endpoints, credentials, file paths, data values, user counts, load levels, test duration, latency thresholds, and anything that changes between runs.
3. One run shows only a snapshot. Trends show whether performance is improving or worsening over weeks, helping you prove whether a fix actually works.

## Common mistakes

- Hardcoding environment values into scripts.
- Using one-off tests instead of reusable scenarios.
- Failing to capture logs, response data, and correlation IDs.

## Checkpoint

You should be able to explain why a framework is more valuable than a single test script.