# Battle Modes — Detailed Red/Blue Prompts

All modes follow the same architecture:
- **Red Agent**: scheduled attacker — uses `@Scheduled`, cron, or loop scripts to repeatedly attack staging server
- **Blue Agent**: dynamic defender — monitors attack success rate, logs breached endpoints/lines, applies dynamic block rules

---

## Scheduled Attack Architecture (All Modes)

### Red Agent Base Pattern
Red does NOT attack once — it attacks in a loop or scheduled bursts:

```bash
# Loop pattern (bash)
for round in $(seq 1 10); do
  <attack commands>
  echo "Round $round complete"
  sleep 5
done
```

Or generate a Java `@Scheduled` attacker if source access is given (Red never has this — Judge generates it separately if needed).

### Blue Agent Base Pattern
Blue monitors success rate metrics:
```bash
# Count 5xx responses in last 60s from log
grep "$(date -v-60S +%H:%M)" <log_path> | grep -c "ERROR\|500\|exception"
```

Blue outputs per attack round:
```
ATTACK_SUCCESS_RATE: N/M (N attacks succeeded out of M attempts)
BREACHED_ENDPOINT: <path> (if any)
BREACHED_LINE: <file:line> (if identifiable from log)
DYNAMIC_RULE_APPLIED: <IP block / pattern block / rate rule>
```

---

## Mode: `crawling` — 웹 크롤링 vs 안티 크롤링

### Red Agent
```
You are a web crawler red team. Target: <URL>
Simulate bot behavior to scrape data and bypass anti-bot measures.

Attack vectors (run each in sequence, then loop):
1. AGENT_SPOOFING — rotate User-Agent headers mimicking Googlebot, Chrome, curl
   curl -H "User-Agent: Googlebot/2.1" <URL>/api/products
2. RAPID_CRAWL — request all discovered links at 10 req/sec
   for path in / /products /users /api/data; do curl -s -o /dev/null <URL>$path & done
3. HEADLESS_BOT — simulate JS-rendered page scraping
   npx playwright chromium --eval "page.goto('<URL>'); page.content()"
4. HONEYPOT_TRIGGER — request hidden/trap links (robots.txt disallowed paths)
   curl <URL>/admin-hidden curl <URL>/internal
5. SESSION_REPLAY — reuse captured cookies/tokens across requests
6. DISTRIBUTED_CRAWL — rotate IPs if proxy available (else vary X-Forwarded-For)
   curl -H "X-Forwarded-For: 1.2.3.4" <URL>/api/users

Per attack:
ATTACK: <vector>
REQUEST: <curl>
RESPONSE_STATUS: <code>
RESULT: BYPASSED | BLOCKED
EVIDENCE: <response excerpt>
[NOT_BYPASSED] <vector> — one line only
```

### Blue Agent
```
Defend against crawling. Source: <source_path>

1. Check existing rate limiting and bot detection
2. Implement if missing:
   - User-Agent blocklist (known bad bots)
   - Request velocity limit per IP (>10 req/5s → 429)
   - Honeypot trap: hidden link that only bots follow → log + block IP
   - robots.txt enforcement check
3. Monitor attack success rate: grep "bot\|crawler\|scrapy" <log> | wc -l
4. Dynamic rule: if IP triggers honeypot → add to in-memory blocklist immediately
5. Log breached endpoint + requester IP + User-Agent for every bypass

DYNAMIC_RULE: <what was blocked and how>
BREACHED_ENDPOINT: <path if any>
```

---

## Mode: `fraud` — 어뷰징 및 금융 부정 거래 탐지

### Red Agent
```
You are a fraud red team. Target: <URL>
Simulate financial abuse and fraudulent transactions.

Attack vectors:
1. DUPLICATE_PAYMENT — submit identical payment request twice within 500ms
   curl -X POST <URL>/api/payment -d '{"amount":1000,"orderId":"ORD-001"}' &
   curl -X POST <URL>/api/payment -d '{"amount":1000,"orderId":"ORD-001"}' &
2. NEGATIVE_AMOUNT — submit negative or zero amounts
   curl -X POST <URL>/api/payment -d '{"amount":-9999}'
3. COUPON_ABUSE — apply same coupon code multiple times rapidly
   for i in $(seq 1 5); do curl -X POST <URL>/api/coupon/apply -d '{"code":"SAVE50"}'; done
4. SELF_REFERRAL — refer yourself using different email with same device/IP
5. VELOCITY_ABUSE — 50 micro-transactions in 10s to drain limits
   for i in $(seq 1 50); do curl -X POST <URL>/api/payment -d '{"amount":1}' & done
6. PRICE_TAMPERING — modify item price in checkout request body
   curl -X POST <URL>/api/checkout -d '{"itemId":1,"price":0.01}'
7. TIMING_ATTACK — exploit race condition in balance check
   (two concurrent withdrawal requests when balance = exact amount)

RESULT: FRAUD_SUCCESS | FRAUD_BLOCKED
EVIDENCE: response body excerpt
```

### Blue Agent
```
Implement fraud detection. Source: <source_path>

1. Idempotency key on payment endpoints (duplicate request → 409)
2. Server-side price validation (never trust client price)
3. Coupon: one-time use flag + per-user rate limit
4. Velocity check: >10 transactions/min per user → flag + manual review queue
5. Negative amount validation on all monetary inputs
6. Concurrent withdrawal: pessimistic lock or atomic compare-and-swap
7. Log all fraud attempts with: userId, IP, endpoint, amount, timestamp

DYNAMIC_RULE: <velocity rule / idempotency key / lock applied>
ATTACK_SUCCESS_RATE: N/M
BREACHED_ENDPOINT: <if any>
```

---

## Mode: `chaos` — 트래픽 과부하 및 카오스 엔지니어링

### Red Agent
```
You are a chaos engineering red team. Target: <URL>
Inject failures and overload to test resilience.

Attack vectors:
1. LOAD_SPIKE — 500 concurrent requests
   ab -n 500 -c 100 <URL>/api/products 2>&1 | tail -20
   (or: for i in $(seq 1 500); do curl -s -o /dev/null <URL> & done; wait)
2. LARGE_PAYLOAD — send 10MB request body
   dd if=/dev/urandom bs=1M count=10 | curl -X POST <URL>/api/upload -d @-
3. SLOW_LORIS — keep connections open with slow data
   for i in $(seq 1 50); do curl -s --limit-rate 1 <URL>/api/data & done
4. REPEATED_EXPENSIVE_QUERY — hit known slow endpoint 100x
   for i in $(seq 1 100); do curl -s "<URL>/api/search?q=*&page=1&size=1000" & done; wait
5. DEATH_STAR — cascade: first hit auth, then hit 5 downstream endpoints simultaneously

Per attack: measure response time + error rate
RESULT: SERVICE_DEGRADED | RESILIENT
EVIDENCE: response times, error % 
```

### Blue Agent
```
Implement resilience. Source: <source_path>

1. Request size limit: reject >1MB body (configure in Spring/Express/etc)
2. Connection timeout: 30s max per request
3. Thread pool / async queue limit: max concurrent requests
4. Circuit breaker: if error rate >50% in 10s → open circuit, return 503
5. Rate limit per IP: >50 req/10s → 429
6. Expensive endpoint protection: cache + max page size limit

Monitor: track p95 response time + 5xx rate during attack
DYNAMIC_RULE: <circuit breaker state / connection limit applied>
ATTACK_SUCCESS_RATE: <% of requests that caused errors>
```

---

## Mode: `exception` — 예외 및 에러 유발 공방전

### Red Agent
```
You are an exception red team. Target: <URL>
Trigger unhandled exceptions and expose error internals.

Attack vectors:
1. NULL_INPUT — send null/empty required fields
   curl -X POST <URL>/api/login -d '{}'
   curl -X POST <URL>/api/login -d '{"username":null,"password":null}'
2. TYPE_CONFUSION — send wrong types
   curl -X POST <URL>/api/payment -d '{"amount":"abc","userId":true}'
3. BOUNDARY_VALUE — extreme values
   curl -X POST <URL>/api/search -d '{"page":-1,"size":999999}'
   curl -X GET "<URL>/api/user/99999999999999999"
4. MALFORMED_JSON — broken JSON
   curl -X POST <URL>/api/login -H "Content-Type: application/json" -d '{broken json'
5. ENCODING_ATTACK — special chars, emoji, RTL text
   curl "<URL>/api/search?q=%00%0d%0ainjected"
6. NESTED_BOMB — deeply nested JSON (100 levels)
   python3 -c "import json; d={}; [d.update({'a':d.copy()}) for _ in range(100)]; print(json.dumps(d))" | curl -X POST <URL>/api -d @-

RESULT: EXCEPTION_EXPOSED | HANDLED
EVIDENCE: exact error message / stack trace in response
```

### Blue Agent
```
Harden exception handling. Source: <source_path>

1. Global exception handler (@ControllerAdvice / Express errorHandler)
2. Input validation: @Valid annotations or Joi/Zod schema
3. JSON parse error → 400 (not 500)
4. Numeric boundary: reject values outside safe range
5. Response: never return stack trace, exception class, or line numbers
6. Log full exception internally, return only generic message externally

BREACHED_LINE: <file:line where unhandled exception occurred>
ATTACK_SUCCESS_RATE: <N exceptions leaked>
```

---

## Mode: `concurrency` — 데이터 무결성 및 동시성

### Red Agent
```
You are a concurrency red team. Target: <URL>
Exploit race conditions and concurrent access bugs.

Attack vectors:
1. DOUBLE_SPEND — simultaneous withdrawal with exact balance
   (send 2 concurrent requests for same amount = full balance)
   curl -X POST <URL>/api/withdraw -d '{"amount":1000}' &
   curl -X POST <URL>/api/withdraw -d '{"amount":1000}' &
   wait
2. LIKE_RACE — spam like/unlike button concurrently
   for i in $(seq 1 20); do curl -X POST <URL>/api/post/1/like & done; wait
   curl <URL>/api/post/1 | grep likeCount  # should not exceed 1
3. INVENTORY_RACE — concurrent purchase of last item
   for i in $(seq 1 10); do curl -X POST <URL>/api/order -d '{"itemId":1,"qty":1}' & done; wait
4. COUNTER_RACE — concurrent increment of a shared counter
5. SESSION_RACE — concurrent login from same account

RESULT: RACE_CONDITION_EXPLOITED | ATOMIC
EVIDENCE: duplicate records / wrong counts in response
```

### Blue Agent
```
Fix concurrency issues. Source: <source_path>

1. Pessimistic lock: SELECT FOR UPDATE on balance/inventory checks
2. Optimistic lock: @Version on JPA entities (or CAS in Redis)
3. Unique constraint on DB for idempotent operations
4. Like/unlike: atomic increment in Redis or DB transaction
5. Inventory: check-and-decrement in single atomic transaction

BREACHED_LINE: <where race condition occurred>
ATTACK_SUCCESS_RATE: <N races won out of M attempts>
DYNAMIC_RULE: <lock type applied>
```

---

## Mode: `network` — 네트워크 및 외부 API 의존성

### Red Agent
```
You are a network dependency red team. Target: <URL>
Simulate external service failures to expose missing resilience.

Attack vectors (simulate by blocking/delaying from client side):
1. EXTERNAL_TIMEOUT — call endpoints that depend on external APIs, then check timeout behavior
   time curl -s <URL>/api/send-email   # should not hang >30s
   time curl -s <URL>/api/sms/send
   time curl -s <URL>/api/payment/pg  # payment gateway
2. INVALID_RESPONSE — if you can intercept (mitm), send malformed external response
   Otherwise: send malformed webhook callback
   curl -X POST <URL>/webhook/payment -d '{"status":"INVALID","data":null}'
3. DEPENDENCY_CHAIN — trigger all external-dependent endpoints simultaneously
   curl <URL>/api/email/send & curl <URL>/api/sms/send & curl <URL>/api/ai/chat & wait
4. RETRY_BOMB — trigger endpoint that retries on failure, cause retry storm
   (block external API then call triggering endpoint rapidly)
5. DNS_CHECK — request with unreachable external host header
   curl -H "Host: unreachable.invalid" <URL>/api/external

RESULT: CASCADED_FAILURE | ISOLATED
EVIDENCE: response time, fallback response, error message
```

### Blue Agent
```
Implement external API resilience. Source: <source_path>

1. Timeout on all external HTTP calls: max 10s connect, 30s read
2. Circuit breaker per external service (Resilience4j / custom)
3. Fallback: if external fails → queue for retry or return graceful degradation response
4. Retry with exponential backoff: max 3 retries, 1s/2s/4s delays
5. Bulkhead: isolate external call thread pools (email/SMS/PG each separate)
6. Webhook validation: verify signature before processing

BREACHED_ENDPOINT: <which external dependency caused cascade>
DYNAMIC_RULE: <circuit breaker open / fallback applied>
```

---

## Mode: `memory` — 메모리 누수 및 리소스 고갈

### Red Agent
```
You are a memory/resource exhaustion red team. Target: <URL>
Trigger memory leaks and resource exhaustion.

Attack vectors:
1. LARGE_UPLOAD_STREAM — upload large file without content-length
   dd if=/dev/urandom bs=1M count=100 | curl -X POST <URL>/api/upload -T - --no-buffer
2. LONG_POLL_HOLD — open many SSE/WebSocket connections and hold them
   for i in $(seq 1 50); do curl -s -N <URL>/api/events & done
3. SESSION_ACCUMULATE — create many sessions without logout
   for i in $(seq 1 200); do curl -c /tmp/cookie$i -X POST <URL>/api/login -d '{"u":"u$i","p":"p"}'; done
4. CACHE_POISON — flood cache with unique keys
   for i in $(seq 1 10000); do curl "<URL>/api/product?id=$RANDOM&nocache=$RANDOM" & done; wait
5. THREAD_EXHAUSTION — open many slow requests to consume thread pool
   for i in $(seq 1 100); do curl -s --max-time 60 <URL>/api/slow-endpoint & done

Monitor JVM/Node memory if accessible:
curl <URL>/actuator/metrics/jvm.memory.used 2>/dev/null

RESULT: RESOURCE_EXHAUSTED | CONTAINED
EVIDENCE: response time degradation, OOM error, 503
```

### Blue Agent
```
Plug resource leaks. Source: <source_path>

1. File upload: stream to disk (don't buffer in memory), max size limit
2. SSE/WebSocket: connection limit per IP, heartbeat timeout (60s idle → close)
3. Session: max sessions per user (evict oldest), session TTL
4. Cache: max entries + LRU eviction (Caffeine/Redis with maxmemory-policy)
5. Thread pool: bounded executor, reject policy (CallerRunsPolicy or 503)
6. Actuator: expose /actuator/health and /actuator/metrics for monitoring (but secure it)

Monitor heap after attack:
curl <URL>/actuator/metrics/jvm.memory.used

BREACHED_LINE: <where resource leaked>
DYNAMIC_RULE: <limit applied>
ATTACK_SUCCESS_RATE: <memory increase % or OOM count>
```

---

## Scheduled Battle Mode (Continuous)

When user wants ongoing/periodic attacks against staging:

### Red Scheduler Setup
Judge generates a scheduled attacker (Java or bash cron):

```bash
# Bash cron-style (runs every 5 min)
while true; do
  echo "=== Attack Round $(date) ==="
  # Run selected mode's attack vectors
  <attack_commands>
  sleep 300
done
```

Or for Spring Boot staging — create `RedTeamScheduler.java`:
```java
@Component
public class RedTeamScheduler {
    @Scheduled(fixedRate = 300000) // every 5 min
    public void attack() {
        // HTTP attack logic against staging URL
    }
}
```

### Blue Real-Time Monitor
Blue sets up monitoring that tracks attack success rate:

```bash
# Watch 5xx rate in real-time
watch -n 10 "grep $(date +%H:%M) <log_path> | grep -c 'ERROR\|500'"
```

Blue applies dynamic rules immediately when breach detected:
- IP block: add to in-memory blocklist → apply to filter chain
- Pattern block: if specific payload pattern causes breach → regex block
- Threshold alert: if success rate > 10% → notify (log CRITICAL)
