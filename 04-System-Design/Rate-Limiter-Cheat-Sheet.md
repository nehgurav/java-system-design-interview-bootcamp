# Rate Limiter — Interview Cheat Sheet

A concise revision guide for implementing and discussing rate limiters in Java, Spring Boot, and distributed systems.

> **Core requirement:** Allow at most **N requests per client in a defined time interval**, while handling concurrent requests correctly and enforcing the intended scope (per process, per pod, or globally).

---

## 1. Start with the requirements

Before choosing an algorithm, clarify:

- **Identity:** user ID, API key, tenant, IP address, or a combination?
- **Scope:** per endpoint, per client, per service, or global?
- **Limit:** e.g. 100 requests per 60 seconds.
- **Window semantics:** fixed interval or rolling interval?
- **Burst policy:** are short bursts acceptable?
- **Deployment:** one JVM or multiple application instances/pods?
- **Failure policy:** fail open or fail closed if the shared store is unavailable?
- **Response:** normally HTTP **429 Too Many Requests**, optionally with `Retry-After`.

Also distinguish an application rate limiter from a concurrency limiter: rate limiting controls requests over time; concurrency limiting controls simultaneous in-flight work.

---

## 2. Algorithms at a glance

| Algorithm | State per client | Behaviour | Advantages | Limitations / typical use |
|---|---|---|---|---|
| **Token Bucket** | Token balance + last-refill time | Tokens replenish over time; each accepted request consumes tokens | Allows controlled bursts; smooth refill; low state | Requires careful time and atomic state updates. Good general-purpose API throttling |
| **Fixed Window Counter** | Window ID/start + count | Count requests in a fixed interval; reset in next interval | Very simple; low memory and CPU | Boundary burst: nearly 2N requests can pass close together across adjacent windows |
| **Sliding Window Log** | Ordered request timestamps | Remove expired timestamps; count remaining requests | Exact rolling-window count | Memory-heavy: stores one timestamp per accepted request |
| **Sliding Window Counter** | Previous-window count + current-window count | Weighted approximation of rolling count | Lower memory than log; smoother than fixed window | Approximate; can under/over-estimate distribution inside previous window |
| **Leaky Bucket** | Queue length (and usually drain state/rate) | Requests enter a queue; work drains at a steady rate | Smooths outgoing traffic | Queue adds latency; full queue rejects/drops. Useful for shaping downstream traffic |

### Choosing quickly

- Need to **allow bursts but cap average rate** → Token Bucket.
- Need **simple, low-cost approximate throttling** → Fixed Window.
- Need **exact rolling-window enforcement**, and traffic volume is manageable → Sliding Window Log.
- Need **rolling-window approximation with lower memory** → Sliding Window Counter.
- Need **steady processing/output rate** → Leaky Bucket.

---

## 3. Algorithm mechanics and formulas

### A. Token Bucket

State:
- `capacity`: maximum tokens.
- `availableTokens`: current token balance.
- `refillRate`: tokens per second.
- `lastRefillTime`: last time refill was calculated.

On each request:
1. Calculate elapsed time.
2. Refill tokens, capped at capacity.
3. If at least one token exists, consume one and allow.
4. Otherwise reject.

```text
elapsedSeconds = (now - lastRefillTime) / 1_000_000_000.0
tokensToAdd = elapsedSeconds * refillRate
availableTokens = min(capacity, availableTokens + tokensToAdd)
lastRefillTime = now

if availableTokens >= 1:
    availableTokens -= 1
    ALLOW
else:
    REJECT
```

**Java time:** Prefer `System.nanoTime()` for elapsed-duration measurement. It is monotonic (not wall-clock time). Convert nanoseconds to seconds using `1_000_000_000.0`. `double` preserves fractional refill, such as 0.5 token.

**Interview point:** Refill and consume must be one atomic operation for a given bucket. A synchronized method is a simple single-JVM solution; a distributed implementation needs an atomic shared-state operation.

### B. Fixed Window Counter

State per client:
- `windowStart` or `windowId`.
- `requestCount`.
- `maxRequests`.
- `windowSize`.

On each request:
1. Determine the current fixed window.
2. If it differs from the stored window, reset count.
3. If count is below limit, increment and allow; otherwise reject.

A clock-aligned window start can be calculated using epoch milliseconds:

```java
long windowStart = (timestamp / windowMillis) * windowMillis;
```

**Boundary burst:** With a limit of 5 per minute, five requests at 10:00:59 and five at 10:01:01 can all pass. The algorithm enforces 5 per fixed window, not 5 in every rolling 60-second interval.

### C. Sliding Window Log

State per client: a FIFO queue/deque of accepted request timestamps.

On each request at time `now`:
1. Calculate `cutoff = now - windowMillis`.
2. Remove timestamps at or before the cutoff (for the half-open interval `(cutoff, now]`).
3. If remaining count is below the limit, append `now` and allow.
4. Otherwise reject without appending.

```java
while (!timestamps.isEmpty() && timestamps.peek() <= cutoff) {
    timestamps.poll();
}

if (timestamps.size() < maxRequests) {
    timestamps.offer(now);
    return true;
}
return false;
```

**Complexity:** Each timestamp is inserted once and removed once, so queue operations are amortized O(1) per request; checking `size()` is O(1) for Java `Queue` implementations such as `LinkedList`.

**Trade-off:** Exact rolling-window count, but potentially high memory. If there are U active clients with R accepted requests per window, state is O(U × R) timestamps.

### D. Sliding Window Counter

Maintain:
- `previousWindowCount`
- `currentWindowCount`
- `windowStartTime`
- `windowSizeMillis`
- `maxRequests`

Calculate the remaining time in the current window:

```text
elapsedTime = now - windowStartTime
remainingTime = windowSizeMillis - elapsedTime
previousContribution =
    previousWindowCount * (remainingTime / windowSizeMillis)
estimatedCount = previousContribution + currentWindowCount
```

Allow if `estimatedCount < maxRequests`, then increment `currentWindowCount`. Do not increment the counter for a rejected request.

Example: window size = 60 seconds, elapsed time = 15 seconds, previous count = 80, and current count = 20:

```text
remainingTime = 60 - 15 = 45 seconds
previousContribution = 80 * (45 / 60) = 60
estimatedCount = 60 + 20 = 80
```

In Java, use floating-point division so the weighting is not truncated:

```java
double previousContribution =
    previousWindowCount * ((double) remainingTime / windowSizeMillis);
double estimatedCount = previousContribution + currentWindowCount;
```

When a window expires, shift the current count into the previous count and reset the current count. If two or more complete windows have elapsed, both counts should be reset to zero. Advance `windowStartTime` by the number of complete windows passed so the window boundaries remain aligned.

This is an estimate: it assumes previous-window traffic was distributed uniformly. It does not know the exact timestamp of each previous request.

### E. Leaky Bucket

Concept:
- Requests enter a finite queue.
- A worker or scheduler drains the queue at a configured, steady rate.
- If the queue is full, reject or drop new work.
- Queue capacity controls burst absorption; drain rate controls output rate.

**Important distinction:** Token Bucket permits bursts up to available capacity. Leaky Bucket smooths the output rate. A queue-based leaky bucket can add waiting time.

**Two implementation styles to recognise:**

1. **Queue-based traffic shaper:** Store actual tasks in a bounded FIFO queue (for example, `ArrayBlockingQueue<Runnable>`). A scheduled worker polls and executes one task at a fixed interval. Queue capacity controls how many tasks can wait; `leakRate` determines the interval (`intervalMillis = 1000 / leakRate`). `offer()` returns false when the queue is full. An accepted task is queued, not necessarily already executed.
2. **Counter-based admission limiter:** Store an estimated numeric queue occupancy per client. On each incoming request, calculate elapsed time with `System.nanoTime()`, subtract the leaked amount (`elapsedSeconds * leakRatePerSecond`), clamp occupancy at zero, reject if occupancy is at capacity, otherwise increment occupancy. This needs no background worker and does not store or execute the actual request.

The first implementation smooths and executes work asynchronously. The second decides whether a request may enter the system. They use the same leaky-bucket idea but solve different operational problems. In a per-client implementation, a `ConcurrentHashMap<String, LeakyBucket>` can locate each bucket, while synchronizing the bucket's complete leak → capacity check → increment operation protects its mutable state within one JVM.

---

## 4. Java concurrency: what each mechanism protects

| Mechanism | Protects | Does not do |
|---|---|---|
| `HashMap` | Nothing under concurrent mutation | Not thread-safe |
| `ConcurrentHashMap` | Concurrent map operations / mappings | Does not make mutable values thread-safe |
| `computeIfAbsent()` | Atomic creation/establishment of a mapping for a key | Does not make later updates to the value atomic |
| `synchronized` instance method | Critical section guarded by that object's monitor | Does not coordinate different objects or JVMs |
| `synchronized (perClientState)` | That client's critical section | Does not serialize other clients using different state objects |
| `AtomicInteger` | Individual atomic integer operations | Does not make a multi-step check-then-increment sequence atomic by itself |

### Per-client single-JVM design

A common structure is:

```java
Map<String, ClientState> states = new ConcurrentHashMap<>();

ClientState state = states.computeIfAbsent(
    clientId, id -> new ClientState()
);

synchronized (state) {
    // expire old state
    // check the limit
    // update state
}
```

For the queue-based Sliding Window Log, synchronize the complete sequence (cleanup → count check → append) on the same per-client queue/state object.

**Do not synchronize the whole limiter unnecessarily:** that serializes unrelated clients. Different client-state objects have different monitors, so their critical sections can execute concurrently.

**AtomicInteger caution:** If the check and increment must act as one decision, use a lock or a suitable atomic compare-and-set loop. Separate `get()` and `incrementAndGet()` calls do not make the pair atomic.

---

## 5. Single JVM vs distributed rate limiting

### Single JVM

An in-memory map stores client state. It is local to that process.

### Multiple pods / instances

Each pod has its own heap and its own in-memory map. A request routed to Pod 1 does not automatically see the counter on Pod 2.

If the requirement is a **global per-client limit**, state must be shared, commonly in Redis or another shared coordination store.

```text
                 Load Balancer
                 /     |     \
              Pod 1  Pod 2  Pod 3
                 \     |     /
                  Shared Redis
             (per-client limiter state)
```

**Distributed correctness requirement:** The state read/update/check must be atomic across all pods. A simple sequence of Redis GET followed by SET/INCR from application code can race.

Common approaches:
- Redis Lua script: perform refill/check/update as one atomic script.
- Carefully designed atomic Redis commands / transactions where the algorithm permits.
- A dedicated rate-limiting service or gateway.

Also plan for Redis latency/outage, key expiry, memory limits, hot keys, replication/failover semantics, and whether the limit is global or intentionally per pod.

### Redis key design example

```text
rate-limit:{clientId}:{route}:{window}
```

Choose key dimensions to match the agreed policy. Avoid putting untrusted, unbounded values directly into keys without validation/normalization.

---

## 6. API behaviour and operational considerations

- Return **HTTP 429 Too Many Requests** when the limit is exceeded.
- Consider `Retry-After` when the next retry time is known or can be estimated.
- Use authenticated identity (API key, user, tenant) where possible; IP-only limits can affect users behind shared NATs.
- Decide whether limits apply per user, tenant, IP, endpoint, API key, or multiple dimensions.
- Define policy for missing identity, anonymous clients, and privileged clients.
- Protect against key cardinality attacks and clean up expired in-memory state.
- Add metrics: allowed/rejected count, limiter latency, store errors, active keys, and hot clients. Avoid high-cardinality client IDs as metric labels.
- Decide fail-open vs fail-closed deliberately. Fail-open preserves availability but may bypass protection; fail-closed protects dependencies but can reject legitimate traffic during store outages.
- Consider clock source and consistency. Use monotonic time for local elapsed-duration calculations; shared/distributed windows need a consistent time basis.

---

## 7. Common interview traps

1. **“ConcurrentHashMap makes my counter safe.”** No. It protects map operations, not the mutable object stored as the value.
2. **“I used AtomicInteger, so check then increment is safe.”** Not necessarily. The entire decision must be atomic.
3. **“Synchronized makes the limiter distributed.”** No. Java monitors work only inside one JVM.
4. **“Fixed window means at most N requests in any rolling window.”** No. It permits boundary bursts.
5. **“Sliding Window Counter is exact.”** No. It is a weighted estimate.
6. **“Leaky Bucket and Token Bucket are the same.”** No. Token Bucket permits bounded bursts; Leaky Bucket smooths output.
7. **“Rejected requests should be added to the log.”** Usually no. The log tracks accepted requests for the quota. Rejected attempts can be recorded separately for abuse monitoring.
8. **“A Redis GET followed by INCR is safe.”** Not as a combined check-and-update under concurrency; use an atomic operation/script.

---

## 8. How to explain a design in an interview

Use this sequence:

1. **Clarify policy:** identity, limit, interval, scope, burst behaviour.
2. **Choose algorithm:** explain why its accuracy, memory, and burst behaviour fit.
3. **Define state:** what is stored per client and how it expires.
4. **Explain concurrency:** make check-and-update atomic.
5. **Explain deployment scope:** local state for one JVM vs shared state for multiple pods.
6. **Discuss failure modes:** shared-store outage, key expiry, clock behaviour, hot keys.
7. **Cover API and observability:** 429, Retry-After, metrics, cleanup.
8. **State trade-offs:** precision vs memory, throughput vs coordination, availability vs strict enforcement.

### 30-second summary

> “I would first clarify whether the limit is per user, tenant, API key, or endpoint, and whether it must be global across pods. For a general API quota that should allow controlled bursts, I would consider Token Bucket. For a simple approximate quota, Fixed Window is cheap but has boundary bursts. Sliding Window Log gives exact rolling-window enforcement at higher memory cost; Sliding Window Counter reduces memory by estimating the previous-window contribution. In a single JVM I would keep per-client state in a ConcurrentHashMap and synchronize the complete per-client update. Across pods, local maps are insufficient; I would use shared state such as Redis and make the decision/update atomic, for example with a Lua script. I would also define 429/Retry-After behaviour and the failure policy if Redis is unavailable.”

---

## 9. Quick self-test

Before the interview, make sure you can answer these without looking:

- Why is `System.nanoTime()` preferred over `currentTimeMillis()` for local elapsed-time measurement?
- Why does Fixed Window permit a boundary burst?
- Why does Sliding Window Log use a FIFO queue?
- What is the memory complexity of Sliding Window Log?
- Why is Sliding Window Counter an approximation?
- How does Token Bucket differ from Leaky Bucket?
- Why does ConcurrentHashMap not protect a mutable counter?
- Why must cleanup, check, and update be one critical section?
- Why does per-pod in-memory state fail a global limit?
- Why must a distributed check-and-update be atomic?

**Practice recommendation:** Be able to implement Token Bucket, Fixed Window Counter, and Sliding Window Log from memory, then explain the Sliding Window Counter formula and the Redis atomicity requirement.
