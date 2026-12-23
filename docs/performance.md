# PRFS-MTOD: Performance Evaluation Framework

> **Key question: Can this solution scale efficiently?**

Performance is evaluated **after functional correctness**. A fast implementation that produces incorrect business results is not acceptable. Performance means meeting documented latency, throughput, resource, and cost targets as demand grows, rather than merely optimizing code in isolation.
---
![Functionality](./images/Performance-dim.png)

---

## 1. Performance Contract (Before Coding)

| Field | Define |
|---|---|
| Requirement ID | `PERF-001` |
| Workload | API, batch job, streaming pipeline, or user interaction |
| Workload profile | Requests/sec, concurrency, dataset size, read/write ratio, peak pattern |
| Target | p50/p95/p99 latency, throughput, completion time, error rate |
| Resources | CPU, heap/RSS, threads, DB connections, network bandwidth |
| Growth assumption | Expected data and traffic growth |
| Constraints | Budget, hardware, consistency, security, deployment environment |
| Test conditions | Dataset, environment, warm-up, duration, tools |
| Acceptance criteria | Explicit thresholds and acceptable degradation |

**Example (illustrative, not a measured benchmark):** `PERF-001`: For a paginated order-search API with 1 million orders and 100 concurrent clients, p95 latency must remain below 300 ms at 200 requests/second, with no sustained memory growth and no connection-pool exhaustion. Targets must be approved for the actual product.

---

## 2. Evaluation Areas: Definitions, Examples, and Evidence

### 2.1 Algorithmic Complexity (Time and Space Big O)

**Definition:** Time complexity describes how the amount of work grows with input size `n`; space complexity describes how additional memory grows. Big O is an *asymptotic upper bound*, not a measured runtime or memory guarantee. Constant factors, input distribution, and I/O matter.

| Complexity | Typical example | Growth concern |
|---|---|---|
| `O(1)` | Hash-map lookup, average case | Usually stable per operation |
| `O(log n)` | Binary search in sorted data | Slow growth |
| `O(n)` | Single scan | Linear growth |
| `O(n log n)` | Comparison sorting | Often reasonable for sorting |
| `O(n²)` | Comparing every pair | Can become costly |
| `O(2^n)` | Naive exhaustive subset search | Rapid growth |

**Java example: duplicate detection**

Inefficient nested comparison: `O(n²)` time and `O(1)` extra space.

```java
boolean hasDuplicateSlow(List<String> ids) {
    for (int i = 0; i < ids.size(); i++) {
        for (int j = i + 1; j < ids.size(); j++) {
            if (Objects.equals(ids.get(i), ids.get(j))) return true;
        }
    }
    return false;
}
```

Using a set: `O(n)` **expected** time and `O(n)` extra space, assuming well-behaved hashing.

```java
boolean hasDuplicate(List<String> ids) {
    Set<String> seen = new HashSet<>();
    for (String id : ids) {
        if (!seen.add(id)) return true;
    }
    return false;
}
```

**Review:** Identify `n`; estimate worst/average-case work; include allocations, recursion depth, intermediate collections, and any DB/network operations inside loops. Validate with input sizes that grow by 10x; distinguish algorithmic cost from I/O latency.

### 2.2 Database Performance

**Definition:** Efficiency of SQL execution, joins, scans, sorting, locking, and data transfer under realistic volume and concurrency.

**Example:** `SELECT * FROM orders WHERE customer_id = ? ORDER BY created_at DESC LIMIT 20` may benefit from a suitable composite index such as `(customer_id, created_at DESC)`, but only execution-plan and workload evidence can justify the index.

**Review:** Inspect `EXPLAIN` and, safely, `EXPLAIN ANALYZE`; evaluate scanned versus returned rows, index suitability, join plans, sort cost, lock waits, connection-pool usage, and query frequency. Indexes impose write/storage overhead and are not automatically beneficial.

### 2.3 N+1 Query Issues

**Definition:** One query fetches `N` parent records and then an additional query runs for each parent, producing roughly `N + 1` database calls.

**Example:** Loading 100 orders, then separately loading the customer for each order, can cause 101 queries. A suitable join, batch fetch, or projection may reduce round trips. Beware of row multiplication when joining multiple collections.

**Review:** Count actual queries per request at multiple page sizes; examine ORM lazy loading and serialization; compare query count and response time before/after.

### 2.4 Caching Strategy

**Definition:** Reuse previously computed or retrieved data to reduce repeated expensive work while honoring freshness, consistency, access control, and capacity constraints.

**Example:** Cache relatively stable product metadata by ID with a defined TTL and invalidation on updates. Avoid sharing customer-specific prices across users unless cache keys and authorization boundaries are correct.

**Review:** Identify cacheable operations; define keys, TTL, invalidation, eviction, memory limits, stampede protection, hit ratio, stale-data tolerance, and behavior on cache failure. Caching is not always appropriate for volatile data.

### 2.5 Memory Utilization

**Definition:** Heap, native memory, allocations, retained objects, and garbage-collection pressure per request and under sustained load.

**Example:** `findAll()` materializing millions of rows may exhaust memory; streaming, bounded batching, or pagination may lower peak allocation.

**Review:** Inspect heap/RSS, allocation rate, GC pause distribution, retained-object growth, queue size, and out-of-memory risk. Verify streams/resources are closed and buffers are bounded.

### 2.6 Thread Usage

**Definition:** How work uses threads, executors, concurrency limits, synchronization, and blocking operations.

**Example:** Creating one new thread per incoming request can overwhelm the runtime. A bounded executor or suitable asynchronous I/O design can control concurrency. Virtual threads do not eliminate downstream connection limits.

**Review:** Look for thread-per-task explosions, blocking inside event loops, contention, deadlocks, executor queue growth, connection-pool mismatch, and unbounded parallelism. Measure throughput and tail latency under concurrency.

### 2.7 Network Calls

**Definition:** Number, size, sequencing, and latency of remote calls across services, databases, and external APIs.

**Example:** Fetching 50 items through 50 sequential HTTP calls adds network latency; a batch endpoint may reduce round trips if supported. Parallel calls may reduce latency but can overload downstream services.

**Review:** Count calls per transaction, identify repeated requests, examine payload sizes, batching, compression, connection reuse, timeouts, and rate limits. Coordinate with Reliability for retry and failure policies.

### 2.8 Latency

**Definition:** Elapsed time experienced by a request or operation. Percentiles reveal tail behavior hidden by averages.

**Example:** A service with a 50 ms average but a 2-second p99 can still provide a poor experience to some users.

**Review:** Measure p50/p95/p99 end-to-end and by dependency; distinguish queue time, CPU, DB, network, and serialization. Track throughput, error rate, and saturation together. A lower average alone does not prove scalability.

---

## 3. Core Review Checklist

- [ ] **Are expensive operations minimized?** Check nested loops, repeated parsing, unnecessary serialization, repeated queries, and excessive allocations.
- [ ] **Is filtering performed close to the data source?** Push selective filters and projections to the DB or service when appropriate, without compromising correctness.
- [ ] **Are repeated calls cached appropriately?** Only when freshness, consistency, and authorization rules allow it.
- [ ] **Are queries indexed?** Verify suitable indexes and actual plans, rather than assuming every query needs an index.
- [ ] **Is pagination used?** Bound list endpoints and batch processing; consider keyset pagination for deep traversal with stable ordering.

### Additional Checks

- [ ] Complexity is estimated for time **and** space.
- [ ] DB query count is measured; N+1 patterns are absent or justified.
- [ ] Memory, thread pools, and queues remain bounded under load.
- [ ] Remote-call counts and payload sizes are reasonable.
- [ ] p95/p99 latency and throughput meet the approved contract.
- [ ] Load tests cover normal, peak, burst, and sustained traffic.
- [ ] Changes preserve functionality, security, and reliability.
- [ ] Performance claims include reproducible evidence.

## 4. Default Performance Test Scenarios

| Scenario | What to observe | Expected outcome |
|---|---|---|
| Small/typical input | Baseline latency and resource use | Meets approved baseline |
| 10x dataset | Complexity, query plans, memory | Meets documented growth target |
| Peak concurrency | p95/p99, pools, queues | Meets service-level objectives |
| Burst traffic | Queue growth and recovery | Bounded behavior, no uncontrolled resource growth |
| Sustained load | Memory/GC/thread trends | No unexplained sustained degradation |
| Cold versus warm cache | Hit ratio, latency | Both modes behave within defined expectations |
| Cache miss/invalidation | Freshness and DB pressure | Correct output, acceptable fallback performance |
| Large result set | Pagination and memory | Bounded page/batch size |
| Slow dependency | End-to-end latency | Within defined timeout and degradation policy |
| High write rate | Lock contention, index overhead | Meets throughput and consistency requirements |

These are **candidate** cases, not universal pass thresholds. Set expected numeric outcomes in the Performance Contract.

## 5. Measurement and Evidence

Record the environment, software version, dataset size, test duration, concurrency, arrival rate, warm-up, request mix, and hardware allocation. Capture latency percentiles, throughput, errors, CPU, heap/RSS, GC, threads, DB query counts, and network calls. Compare before and after under equivalent conditions. Profile the bottleneck before optimizing; rerun functionality and regression tests afterward.

**Example evidence record:**

| Field | Example |
|---|---|
| Requirement | `PERF-001` |
| Build / commit | Git SHA |
| Workload | Order search, 200 requests/sec |
| Dataset | 1 million orders |
| Concurrent clients | 100 |
| Target | p95 < 300 ms |
| Actual | Record measured p95; do not infer |
| DB calls/request | Record observed count |
| Peak memory | Record measured RSS/heap |
| Result | PASS / FAIL / INCOMPLETE / BLOCKED |

## 6. Severity Guidance

- **Critical:** Severe performance defect likely to cause outage, resource exhaustion, or breach of essential capacity targets.
- **Major:** Significant latency, throughput, or scaling failure affecting important workloads.
- **Minor:** Measurable but low-impact inefficiency with a reasonable improvement opportunity.

Severity depends on business impact and evidence, not solely on Big O notation.

## 7. Performance Scoring Rubric (1–5)

| Score | Assessment | Evidence interpretation |
|---|---|---|
| **1** | **Severe performance issues** | Critical bottlenecks, resource exhaustion, or failure under required load. |
| **2** | **Significant scalability concerns** | Important latency/throughput targets missed or growth behavior unacceptable. |
| **3** | **Acceptable** | Current approved workload targets met; scalability evidence limited or improvement opportunities remain. |
| **4** | **Efficient** | Targets met with measured efficient resource use and tested peak behavior. |
| **5** | **Optimized and scalable** | Reproducible evidence across growth, peak, burst, and sustained scenarios; headroom and cost trade-offs documented. |

Score only when adequate evidence exists; otherwise use **Not assessed**. Report separately **PASS / FAIL / INCOMPLETE / BLOCKED** against the performance contract. A passing benchmark does not establish that every workload is covered.

## 8. Instructions for Human Developers and AI Coding Agents

### Before Implementation

1. Read the functional and performance contracts.
2. Identify input size, traffic, growth assumptions, and resource budgets.
3. Estimate time and space complexity of candidate algorithms.
4. Plan DB access, caching, concurrency, and remote-call patterns.
5. Flag ambiguous or unrealistic performance targets for clarification.

### During Implementation

1. Avoid unnecessary repeated computation and I/O.
2. Bound collections, concurrency, and remote operations.
3. Choose appropriate queries, projections, and pagination.
4. Preserve correctness and consistency while optimizing.
5. Record performance-sensitive design decisions.

### During Review

1. Identify likely bottlenecks from code and architecture.
2. Inspect actual query plans and traces.
3. Benchmark representative workloads.
4. Compare measured outcomes with the contract.
5. Assign evidence-backed findings, severity, and rubric score.
6. Re-run tests after optimizations.

**Agent guardrail:** Do not declare a solution scalable merely because it uses caching, asynchronous programming, indexes, or an `O(n)` algorithm. Demonstrate that it meets workload targets.

## 9. Standard Review Report

- **Finding:** Specific bottleneck or risk.
- **Evidence:** Code location, trace, query plan, or benchmark.
- **Impact:** Latency, throughput, resource, or cost effect.
- **Recommendation:** Concrete change and trade-offs.
- **Severity:** Critical / Major / Minor.
- **Score:** 1–5 or Not assessed.
- **Status:** PASS / FAIL / INCOMPLETE / BLOCKED.
- **Retest:** Same workload and environment after the change.

## 10. Performance Exit Criteria

- [ ] Performance requirements and workload assumptions are documented.
- [ ] Time and space complexity reviewed for critical paths.
- [ ] Database access, N+1 patterns, and indexing evaluated.
- [ ] Cache correctness and efficiency evaluated where relevant.
- [ ] Memory, thread, and network resource use measured.
- [ ] Latency percentiles and throughput meet agreed targets.
- [ ] Peak, growth, and sustained-load tests completed as applicable.
- [ ] No unresolved critical performance defects.
- [ ] Evidence, trade-offs, and remaining risks documented.

## 11. Governing Factors

**Quality Economics:** Compare infrastructure spend, performance-engineering effort, incident costs, and cost per transaction against improvements. Avoid optimizing for speed at disproportionate cost.

**Continuous Quality Learning:** Link production performance incidents to versioned requirements, architectural decisions, prompts, benchmark scenarios, and regression checks. Use the evidence to improve future implementations.

## References

- [PRFS-MTOD repository: Performance](https://github.com/rajsandilya/PRFS-MTOD#performance-p)
- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/17/using-explain.html)
- [AWS Well-Architected: Performance Efficiency](https://docs.aws.amazon.com/wellarchitected/latest/framework/performance-efficiency.html)
- [AWS: Caching Data Access Patterns](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/perf_data_access_patterns_caching.html)
- [AWS: Load Testing Workloads](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/perf_process_culture_load_test.html)

---

> **PRFS-MTOD Principle:** Performance is not simply fast code. It is demonstrated efficiency and scalability under the workload the business actually needs.
