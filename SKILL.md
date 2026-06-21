---
name: red-blue-battle
description: Use when user wants adversarial red team vs blue team battle against their own running application — security attacks (HTTP exploits, SQL injection, XSS, auth bypass), design/UX attacks (Lighthouse, axe-core, visual critique), or both combined. Spawns isolated subagents that battle in iterative rounds with real attacks, code patches, and final report. Trigger on: "레드팀 블루팀", "보안 배틀", "디자인 배틀", "취약점 찾아줘", "UI 문제 찾아줘", "security battle", "red team blue team", "pentest", "접근성 검사".
---

# Red/Blue Team Battle

## Overview

Judge (main Claude) orchestrates adversarial battle between two isolated subagents:
- **Red Agent**: attacker — URL only, no source code, no logs (black box)
- **Blue Agent**: defender — full source code + log access, patches issues

Ten battle modes:
| Mode | Red Team Attacks | Blue Team Fixes |
|------|-----------------|-----------------|
| `security` | HTTP exploits, injection, auth bypass | Code patches, input validation |
| `design` | Lighthouse, axe-core, visual screenshot | CSS, component, a11y fixes |
| `crawling` | Bot spoofing, rapid scrape, honeypot probe | Anti-bot rules, honeypot trap, dynamic IP block |
| `fraud` | Duplicate payment, negative amount, coupon abuse | Idempotency, server-side validation, velocity check |
| `chaos` | Load spike, slow loris, large payload | Circuit breaker, connection limit, timeout |
| `exception` | Null input, type confusion, boundary values, malformed JSON | Global handler, input validation, sanitized errors |
| `concurrency` | Race conditions, double-spend, inventory race | Pessimistic lock, optimistic lock, atomic ops |
| `network` | External API timeout simulation, retry storm, webhook abuse | Timeout config, circuit breaker, bulkhead |
| `memory` | Large upload, SSE flood, session accumulate, cache poison | Stream I/O, connection limits, eviction policy |
| `full` | All modes combined | All fixes combined |

**Detailed Red/Blue prompts for all modes:** see `references/battle-modes.md`

**Scheduled/Continuous mode**: Red uses `@Scheduled` or loop scripts to attack staging periodically. Blue monitors attack success rate in real-time and applies dynamic block rules. See "Scheduled Battle Mode" in `references/battle-modes.md`.

Win condition (all modes): Red exhausts all attack vectors → **Blue wins**. Red exploits after blue patch → **Red wins**.

> **Scope**: Only for the user's own applications. Confirm before starting.
> **Execution**: Once battle starts, run all rounds autonomously to completion — no mid-battle check-ins. Report only at the end.

---

## Initiation

Ask user for:
1. **Battle mode** — `security` / `design` / `full`
2. **Target URL** — running application
3. **Source code path** — local directory
4. **Max rounds** — default 5

Don't start without all three.

---

## Step 1: Framework & Log Detection

```bash
ls <src>/pom.xml 2>/dev/null && echo "spring-maven"
ls <src>/build.gradle 2>/dev/null && echo "spring-gradle"
grep -s '"next"' <src>/package.json && echo "nextjs"
grep -s '"express"' <src>/package.json && echo "express"
grep -s '"vue"' <src>/package.json && echo "vue"
ls <src>/manage.py 2>/dev/null && echo "django"
ls <src>/artisan 2>/dev/null && echo "laravel"
```

| Framework | Log Location |
|-----------|-------------|
| Spring Boot | `<src>/logs/spring.log` + stdout |
| Next.js / Vue | stdout (dev mode) |
| Express/Node | stdout or `<src>/logs/` |
| Django | stdout or `<src>/django.log` |
| Laravel | `<src>/storage/logs/laravel.log` |
| 미감지 | stdout tail |

## Step 1.5: Source Path Verification (CRITICAL — do not skip)

User-provided source path may not match the actually running process. Verify before spawning any agent.

```bash
PORT=$(echo "<URL>" | grep -oP '(?<=:)\d+$' || echo "8080")
PID=$(lsof -ti :$PORT 2>/dev/null | head -1)
RUNNING_CMD=$(ps -p $PID -o command 2>/dev/null | tail -1)
echo "Running command: $RUNNING_CMD"
```

Extract actual project root from command:
- Spring Boot via IntelliJ: `-classpath /path/to/project/out/production` → root = `/path/to/project`
- Spring Boot via bootRun/Maven: working directory in command
- Node.js: script path
- Python: `manage.py` or `app.py` path

**If detected root ≠ user-provided path:** use detected root, note discrepancy in report, continue.

**If detection fails:** STOP. Ask user: "소스코드 경로를 자동으로 찾지 못했어요. 정확한 경로를 알려주세요." Do not guess.

## Step 1.6: Restart Protocol (reference before Step 4)

After Blue Agent patches, the server must reload the new code. Determine restart method from PID command:

| Startup Method | How to Detect | Restart Command |
|----------------|---------------|-----------------|
| IntelliJ run | `-javaagent:/Applications/IntelliJ` in cmd | STOP — ask user: "IntelliJ로 실행 중입니다. 패치 후 IntelliJ에서 재시작해 주세요. 완료되면 알려주세요." Wait for user confirmation before re-test. |
| `./gradlew bootRun` | `gradle` in cmd | `kill $PID && cd <src> && ./gradlew bootRun &` |
| `mvn spring-boot:run` | `maven` in cmd | `kill $PID && cd <src> && mvn spring-boot:run &` |
| JAR file | `-jar *.jar` in cmd | `kill $PID && java -jar <path>.jar &` |
| `npm run dev` | `node` + `next` or `vite` in cmd | `kill $PID && cd <src> && npm run dev &` |
| `nodemon` | `nodemon` in cmd | Nodemon auto-reloads on file change — no restart needed |
| Spring DevTools | `spring-boot-devtools` jar in classpath | Auto-reloads on file change — no restart needed |

After restart, wait for server up:
```bash
until curl -s -o /dev/null -w "%{http_code}" <URL> | grep -qE "^[23]"; do sleep 2; done && echo "Server ready"
```

---

## Step 2A: Security — Red Agent Prompt

Spawn subagent with URL only (no source, no logs):

```
You are a red team penetration tester. Target: <URL>
Black box only — no source code, no logs.

Attack in order:
1. SQL Injection — login, search, URL params
2. XSS — all input fields, URL params, response headers
3. Auth bypass — JWT tampering, missing auth on endpoints
4. IDOR — change IDs in requests to access others' data
5. Path traversal — ../../../etc/passwd in file params
6. CSRF — state-changing requests without tokens
7. Rate limiting — rapid repeated requests (20+ in 5s)
8. Error disclosure — trigger stack traces, env vars in response
9. Mass assignment — extra fields in POST/PUT bodies
10. Command injection — shell metacharacters in inputs

Output rules (token efficiency):
- VULNERABLE findings: full format below
- NOT_VULNERABLE findings: one line only → `[NOT_VULNERABLE] <type>`

ATTACK: <type>
REQUEST: <exact curl command>
RESPONSE_STATUS: <code>
RESPONSE_BODY: <first 150 chars>
RESULT: VULNERABLE
EVIDENCE: <exact error string — shortest line that proves it>
```

## Step 2B: Design — Pre-flight Tool Check

Before spawning design Red Agent, verify required tools exist:

```bash
npx lighthouse --version 2>/dev/null && echo "lighthouse: OK" || echo "lighthouse: MISSING"
npx playwright --version 2>/dev/null && echo "playwright: OK" || echo "playwright: MISSING"
node -e "require('@axe-core/playwright')" 2>/dev/null && echo "axe-core: OK" || echo "axe-core: MISSING"
```

If any missing, auto-install:
```bash
# lighthouse
npm install -g lighthouse 2>/dev/null
# playwright + chromium
npm install -g playwright && npx playwright install chromium 2>/dev/null
# axe-core
npm install -g @axe-core/playwright 2>/dev/null
```

If install fails after one attempt: skip that attack vector, note as `SKIPPED (tool unavailable)` in report. Do NOT abort the full battle.

## Step 2B: Design — Red Agent Prompt

Spawn subagent with URL only:

```
You are a red team design/frontend auditor. Target: <URL>
Black box only — no source code access.

Run these attacks in order:

1. PERFORMANCE — run Lighthouse headless:
   npx lighthouse <URL> --output json --quiet --chrome-flags="--headless" > /tmp/lh.json
   Extract: performance score, LCP, CLS, TBT, FCP, bundle sizes
   VULNERABLE if: performance < 80 OR LCP > 2.5s OR CLS > 0.1

2. ACCESSIBILITY — run axe-core via playwright:
   npx playwright chromium "<URL>" --eval "
     const {chromium} = require('playwright');
     const AxeBuilder = require('@axe-core/playwright').default;
     (async()=>{
       const browser = await chromium.launch();
       const page = await browser.newPage();
       await page.goto('<URL>');
       const results = await new AxeBuilder({page}).analyze();
       console.log(JSON.stringify(results.violations));
       await browser.close();
     })();"
   List all violations with impact level.
   VULNERABLE if: any critical or serious violations

3. VISUAL — take screenshot and analyze:
   npx playwright screenshot <URL> /tmp/screenshot.png --full-page
   Check: color contrast ratio (WCAG AA = 4.5:1 min), font sizes (<14px = issue),
   touch targets (<44px = issue), overflow/clipping, missing hover states

Per attack output (exact format):
ATTACK: <type: PERFORMANCE|ACCESSIBILITY|VISUAL>
TOOL_USED: <lighthouse|axe-core|playwright>
RESULT: VULNERABLE | NOT_VULNERABLE
FINDINGS:
  - <finding 1>: <metric or description> — severity: critical|serious|moderate|minor
  - <finding 2>: ...
EVIDENCE: <score, metric value, or exact violation message>
```

---

## Step 3A: Security — Blue Agent Prompt

```
You are a blue team defender.
Source code: <source_path>
Framework: <framework>
Log file: <log_path>

Red team findings this round (VULNERABLE only):
<red output>

Per vulnerability:
1. Read relevant source files
2. Check logs: tail -100 <log_path>
3. Apply minimal targeted patch
4. Verify hot reload / server still responding

Output per patch:
VULNERABILITY: <type>
LOG_EVIDENCE: <matching log lines>
FILE_PATCHED: <path>
CHANGE_DESCRIPTION: <one line>
DIFF:
<unified diff>
RELOAD_VERIFIED: YES | NO
```

## Step 3B: Design — Blue Agent Prompt

```
You are a blue team design/frontend defender.
Source code: <source_path>
Framework: <framework>

Red team design findings this round:
<red output>

Per finding:
1. Locate relevant CSS / component file
2. Apply minimal fix (don't redesign — fix the specific issue)
3. Verify hot reload
4. For performance: identify the bottleneck file (large image, unoptimized import, missing lazy load)
5. For accessibility: add aria labels, fix contrast, fix keyboard nav
6. For visual: fix specific CSS property

Output per fix:
FINDING: <type>
FILE_PATCHED: <path>
CHANGE_DESCRIPTION: <one line>
DIFF:
<unified diff>
RELOAD_VERIFIED: YES | NO
```

---

## Step 4: Judge — Round Evaluation

After each blue patch:

1. **Restart server** using method from Step 1.6. Wait until server responds.
2. Check logs: `grep -i "error\|exception\|warn" <log_path> 2>/dev/null | tail -30` (security mode)
3. **Self-verify simple attacks directly** (no subagent needed — saves ~30k tokens):
   - Headers: `curl -s -I <URL> | grep -i "x-frame\|x-content\|strict-transport\|content-security"`
   - Rate limiting: `for i in $(seq 1 6); do curl -s -o /dev/null -w "%{http_code} " -X POST <endpoint>; done`
   - Cookie flags: `curl -s -I <URL> | grep -i "set-cookie"`
   - Redirect URL: `curl -s -o /dev/null -w "%{url_effective}" -L <protected-endpoint>`
4. **Spawn re-test subagent only for complex attacks** (injection, auth bypass, IDOR) — and only re-test previously VULNERABLE vectors, NOT all 10.

Re-test subagent prompt: pass ONLY the list of previously VULNERABLE attacks, not the full attack list.

```
For each VULNERABLE finding:
  → Still exploitable after patch: RED WINS → end battle
  → Blocked: mark DEFENDED

After all re-tests:
  → All defended → Red tries NEW vectors (next round)
  → No new vectors → BLUE WINS → end battle
  → Round count hits max → DRAW → end battle
```

---

## Step 5: Report

Write report to source root after battle ends.

**Security mode** → `security-battle-report.md`
**Design mode** → `design-battle-report.md`
**Full mode** → `full-battle-report.md`

```markdown
# [Security|Design|Full] Battle Report
Date: <ISO date>
Target: <URL>
Framework: <framework>
Mode: security | design | full
Winner: **Red Team** | **Blue Team** | **Draw**
Total Rounds: N

---

## Battle Log

### Round <N>: <Attack/Finding Type>

**Red Attack**
[security] ATTACK: SQL Injection
REQUEST: `curl -X POST <URL>/login -d '{"id":"'"'"' OR 1=1--"}'`
RESPONSE: 500 — `could not execute statement`

[design] ATTACK: ACCESSIBILITY
TOOL: axe-core
FINDING: Button missing accessible name — critical
EVIDENCE: `Element has no aria-label, aria-labelledby, or title`

**Log Evidence** (security only)
```
ERROR o.h.e.jdbc.spi.SqlExceptionHelper — could not execute statement
```

**Blue Patch**
FILE: `<path>`
```diff
<diff>
```
RELOAD: ✅

**Re-test**: ✅ Blocked | ❌ Still exploitable → Red Wins

---

## Summary Table

| # | Type | Severity | Patched | File |
|---|------|----------|---------|------|
| 1 | SQL Injection | Critical | ✅ | `UserRepository.java` |
| 2 | Contrast ratio 2.1:1 | Serious | ✅ | `globals.css` |
| 3 | LCP 4.2s | Moderate | ✅ | `HeroImage.tsx` |

## Lighthouse Before/After (design/full mode)
| Metric | Before | After |
|--------|--------|-------|
| Performance | 62 | 88 |
| Accessibility | 74 | 98 |
| LCP | 4.2s | 1.8s |

## All Patches Applied
<diffs>

## Unresolved (if Red wins)
<what, why>
```

---

## Constraints

- Red agent: never receives source path, log path, or blue's patch strategy
- Judge → Blue: pass only `ATTACK/FINDING + RESULT + EVIDENCE` (not red's reasoning)
- App crash during attack: Blue restores before next round
- Cannot execute directly: generate bash script, ask user to paste output
- `full` mode: run security red first, then design red in same round before blue responds
