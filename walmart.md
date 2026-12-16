# SRE Interview Practice – Fraud Detection, SQL & Splunk

## 1. Python / DSA – Fraud Detection Using Two Sum

### Question 1: Find Two Transactions That Match a Suspicious Amount

**Problem Statement:**

Imagine you are building a fraud detection system. The system receives a list of transaction amounts for a given day (weekdays, excluding NYSE holidays).

You need to identify whether any two transactions together match a predefined suspicious amount `X`.

If such a pair exists:
- Set `flag = True`.
- Return the transaction IDs of both transactions.
- Flag the transactions for further fraud investigation.

Otherwise:
- Set `flag = False`.
- Report that no suspicious transaction pair was found.

**Input:**

```python
transactions = {
    "id1": 1000,
    "id2": 2000,
    "id3": 3000,
    "id4": 5000
}

suspicious_amount = 8000
```

**Expected Output:**

```text
Suspicious activity detected!
Please review transaction IDs: id3, id4
```

### Interview Questions

1. How would you solve this problem without using a brute-force approach?
2. What is the time complexity of the brute-force approach?
3. Can you solve this problem using a HashSet or HashMap?
4. How would you retrieve the transaction IDs instead of just the transaction amounts?
5. What is the time and space complexity of your optimized solution?
6. How would you handle duplicate transaction amounts?
7. What happens if the input contains negative transaction amounts?
8. How would you handle an empty transaction dictionary?
9. How would you validate transaction IDs and amounts?
10. How would you handle invalid array elements, such as strings or None values?
11. How would you handle an Out-of-Memory exception when processing millions of transactions?
12. How would you prevent Index Out of Bounds exceptions when accessing transaction elements?
13. Would you use an array, dictionary, or set for this problem? Why?
14. How would you extend this solution to identify multiple suspicious pairs?
15. How would you process transactions arriving continuously in real time?

### Important DSA Concept

**Two Sum – HashMap Approach**

Instead of checking every possible pair, calculate the complement:

```python
complement = suspicious_amount - current_amount
```

Check whether the complement already exists in a HashMap.

Expected complexity:

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(1) |
| HashMap | O(n) average | O(n) |

---

## 2. SQL – Job Failure Monitoring

### Question 2: Find Jobs That Failed in the Last 24 Hours

**Problem Statement:**

You have a database table named `job_runs` containing the following columns:

| Column | Description |
|---|---|
| job_id | Unique job identifier |
| job_name | Name of the job |
| status | Execution status |
| run_time | Job execution timestamp |

Write an SQL query to identify all jobs that failed within the last 24 hours.

**Expected Columns:**

- job_id
- job_name
- status
- run_time

**SQL Query:**

```sql
SELECT
    job_id,
    job_name,
    status,
    run_time
FROM job_runs
WHERE status = 'Failed'
  AND run_time >= CURRENT_TIMESTAMP - INTERVAL '24' HOUR
  AND run_time <= CURRENT_TIMESTAMP;
```

*Note: Date arithmetic syntax varies across databases. Adapt the interval expression for Oracle, SQL Server, MySQL, or PostgreSQL.*

### Interview Questions

1. How do you retrieve failed jobs from the last 24 hours?
2. What is the difference between `SYSDATE` and `CURRENT_TIMESTAMP`?
3. How do you filter records using a date range?
4. How would you retrieve jobs that failed during the previous 7 days?
5. How would you identify jobs that failed more than three times in 24 hours?
6. How would you identify jobs that are currently running for more than 30 minutes?
7. How would you optimize this query when the table contains millions of records?
8. Which index would you create to improve query performance?
9. What is the difference between `WHERE` and `HAVING`?
10. How would you handle NULL values in the `status` column?

---

## 3. SQL – Identify Duplicate Job Names

### Question 3: Find Duplicate Job Names

**Problem Statement:**

Using the `job_runs` table, identify job names that appear more than once.

**Approach 1: GROUP BY and HAVING**

```sql
SELECT
    job_name,
    COUNT(*) AS total_count
FROM job_runs
GROUP BY job_name
HAVING COUNT(*) > 1;
```

### Question 4: Retrieve Complete Records for Duplicate Job Names

```sql
SELECT *
FROM job_runs
WHERE job_name IN (
    SELECT job_name
    FROM job_runs
    GROUP BY job_name
    HAVING COUNT(*) > 1
);
```

### Interview Questions

1. How do you identify duplicate job names?
2. What is the difference between `GROUP BY` and `DISTINCT`?
3. Why do we use `HAVING COUNT(*) > 1`?
4. How would you retrieve all records associated with duplicate job names?
5. How would you identify duplicate job names but exclude records with different job IDs?
6. How would you identify the latest execution for each job?
7. How would you find jobs that failed multiple times?
8. How would you delete duplicate records while retaining the latest record?
9. How would you use `ROW_NUMBER()` to identify duplicates?
10. What is the difference between `IN`, `EXISTS`, and `JOIN`?

---

## 4. Splunk – HTTP 4XX and 5XX Error Monitoring

### Question 5: Write a Splunk Query to Identify HTTP 4XX and 5XX Errors

**Problem Statement:**

You are working as an SRE responsible for monitoring production applications.

You need to identify HTTP client-side and server-side errors using Splunk.

**HTTP Status Codes:**

| Status Code | Meaning | Category |
|---|---|---|
| 400 | Bad Request | Client Error |
| 401 | Unauthorized | Client Error |
| 403 | Forbidden | Client Error |
| 404 | Not Found | Client Error |
| 408 | Request Timeout | Client Error |
| 429 | Too Many Requests | Rate Limiting |
| 500 | Internal Server Error | Server Error |
| 502 | Bad Gateway | Server Error |
| 503 | Service Unavailable | Server Error |
| 504 | Gateway Timeout | Server Error |

### Splunk Query – Identify 4XX and 5XX Errors

```spl
index=9PL env="prod"
| where match(tostring(error_status), "^[45][0-9][0-9]$")
| stats count by error_status
| sort -count
```

### Question 6: Identify HTTP 429 Errors Specifically

**Problem Statement:**

An application is receiving HTTP 429 errors because the API rate limiter is rejecting requests that exceed the configured request threshold.

Write a Splunk query to identify and count HTTP 429 errors.

```spl
index=9PL env="prod" error_status=429
| stats count by host, endpoint
| sort -count
```

### Question 7: Identify HTTP 4XX and 5XX Errors by Endpoint

```spl
index=9PL env="prod"
| where match(tostring(error_status), "^[45][0-9][0-9]$")
| stats count by endpoint, error_status
| sort -count
```

### Interview Questions

1. What is the difference between HTTP 4XX and 5XX errors?
2. Why is HTTP 429 generated?
3. Does HTTP 429 indicate an application failure or rate-limiting behavior?
4. What is the difference between HTTP 500, 502, 503, and 504?
5. How would you identify which API endpoint generates the maximum number of 5XX errors?
6. How would you identify a sudden spike in HTTP 429 errors?
7. How would you correlate HTTP 429 errors with API response times?
8. How would you identify the host or service generating the maximum errors?
9. How would you build a Splunk dashboard for monitoring 4XX and 5XX errors?
10. How would you configure alerts when 5XX errors exceed a predefined threshold?
11. How would you investigate whether 429 errors are caused by legitimate traffic spikes or a misconfigured rate limiter?
12. What is the difference between rate limiting and throttling?

---

## 5. SRE – Real-Time Production Troubleshooting Scenarios

### Question 8: Sudden Spike in HTTP 429 Errors

**Scenario:**

A production application starts generating a large number of HTTP 429 errors.

Customers report that checkout requests are failing intermittently.

As an SRE, how would you investigate and resolve the issue?

**Interview Discussion Points:**

1. Check the Splunk dashboard for HTTP 429 spikes.
2. Identify the affected API endpoints.
3. Check the rate limiter configuration.
4. Review request volume and traffic patterns.
5. Correlate the issue with recent deployments.
6. Check whether a particular client or service is generating excessive requests.
7. Review retry mechanisms implemented by upstream services.
8. Check whether retries are causing a retry storm.
9. Introduce exponential backoff and jitter where appropriate.
10. Review rate-limit thresholds and capacity.
11. Coordinate with application and development teams.
12. Monitor recovery and validate customer experience.

### Question 9: Retry Mechanism and HTTP 429

**Scenario:**

An upstream service receives HTTP 429 from a downstream API.

1. Should the upstream service retry immediately?
2. What is the purpose of the `Retry-After` response header?
3. How does exponential backoff work?
4. Why should jitter be introduced?
5. What happens when multiple services retry simultaneously?
6. How can retry storms impact downstream services?
7. When should a circuit breaker be introduced?
8. How do you distinguish between transient and permanent failures?

### Question 10: Production Alerting

**Scenario:**

A monitoring system generates 10 alerts within 2 minutes because of repeated API failures.

1. How would you identify whether these alerts represent one incident or multiple incidents?
2. How would you implement alert deduplication?
3. What is alert correlation?
4. How would you reduce alert noise?
5. What is the difference between alert suppression and alert grouping?
6. How would you define an alert threshold using an error-rate percentage?
7. How would you use MTTD, MTTE, and MTTR to evaluate incident response effectiveness?

---

## 6. Additional SRE Interview Questions

### Observability and Monitoring

1. What are the three pillars of observability?
2. What are the four golden signals?
3. How do metrics, logs, and traces complement each other?
4. What is distributed tracing?
5. How would you correlate logs across multiple microservices?
6. What is a correlation ID?
7. What is the difference between white-box and black-box monitoring?
8. How would you implement synthetic monitoring for an e-commerce checkout flow?

### Reliability and Resilience

1. What is an SLI, SLO, and SLA?
2. What is an error budget?
3. What happens when an application exceeds its error budget?
4. What is idempotency?
5. How do you prevent duplicate payment transactions?
6. What is a circuit breaker?
7. What is the difference between retry and timeout?
8. What is the difference between horizontal and vertical scaling?

### Incident Management

1. A critical production service is down and customers are complaining. How would you respond?
2. How do you identify the root cause of an unknown production issue?
3. How do you handle an incident when CPU and memory utilization are normal?
4. How would you involve QA to reproduce customer-reported issues?
5. How do you communicate during a P1 incident?
6. How do you perform root cause analysis?
7. What is the difference between mitigation and permanent resolution?

---

## 7. Complexity Cheat Sheet

| Algorithm / Concept | Time Complexity | Space Complexity |
|---|---|---|
| Two Sum – Brute Force | O(n²) | O(1) |
| Two Sum – HashMap | O(n) average | O(n) |
| SQL GROUP BY | Depends on execution plan | Depends on execution plan |
| SQL Indexed Lookup | Typically O(log n) | Index storage overhead |
| Splunk Aggregation | Depends on event volume and search execution | Depends on search execution |

---

## 8. Key Topics to Revise Before the SRE Interview

- [ ] Python dictionaries and HashMaps
- [ ] Two Sum problem
- [ ] Time and space complexity
- [ ] Exception handling in Python
- [ ] SQL date filtering
- [ ] SQL GROUP BY and HAVING
- [ ] SQL duplicate detection
- [ ] SQL window functions
- [ ] Splunk search commands
- [ ] HTTP 4XX and 5XX errors
- [ ] HTTP 429 and rate limiting
- [ ] Exponential backoff and jitter
- [ ] Retry storms
- [ ] Circuit breakers
- [ ] Alert deduplication and correlation
- [ ] Incident management
- [ ] Observability and distributed tracing
- [ ] SLA, SLI, SLO, and error budgets

**Interview Objective:** Demonstrate that you can write optimized code, retrieve and analyze operational data using SQL, investigate production failures using Splunk, and apply SRE principles to prevent recurring incidents.