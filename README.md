# Red/Blue Team Battle — Claude Code Skill

실행 중인 앱을 대상으로 레드팀(공격)과 블루팀(방어)이 자동으로 싸우는 Claude Code 스킬.
보안, 디자인, 카오스, 사기 탐지 등 10가지 배틀 모드 지원.

---

## 아키텍처

```
사용자 (URL + 소스코드 경로)
           │
     ┌─────▼──────┐
     │   Judge    │  ← 메인 Claude (심판 + 오케스트레이터)
     │ (메인 Claude)│
     └──┬──────┬──┘
        │      │
   ┌────▼──┐ ┌─▼────────┐
   │  Red  │ │   Blue   │
   │ Agent │ │  Agent   │
   │(공격자)│ │ (방어자)  │
   └───────┘ └──────────┘
   URL만 앎    소스코드+로그
   블랙박스     풀 접근
```

**핵심 원칙**: Red는 소스코드/로그를 절대 볼 수 없다. 진짜 블랙박스 공격.

---

## 배틀 모드 (10가지)

| 모드 | 레드팀 공격 | 블루팀 수비 |
|------|-----------|-----------|
| `security` | SQL Injection, XSS, CSRF, Auth bypass, Rate limit | 코드 패치, 입력 검증, 보안 설정 |
| `design` | Lighthouse 성능, axe-core 접근성, 시각 감사 | CSS, 컴포넌트, a11y 수정 |
| `crawling` | 봇 스푸핑, 급속 스크래핑, 허니팟 탐지 | 안티봇 룰, 허니팟 트랩, 동적 IP 차단 |
| `fraud` | 중복 결제, 마이너스 금액, 쿠폰 어뷰징 | 멱등성 키, 서버 검증, 속도 체크 |
| `chaos` | 500 동시 요청, Slow Loris, 대용량 페이로드 | 서킷 브레이커, 커넥션 제한, 타임아웃 |
| `exception` | 널 입력, 타입 혼동, 경계값, 깨진 JSON | 전역 핸들러, 입력 검증, 에러 마스킹 |
| `concurrency` | 이중 출금, 좋아요 레이스, 재고 경쟁 | 비관적/낙관적 락, 원자적 연산 |
| `network` | 외부 API 타임아웃, 리트라이 폭탄 | 서킷 브레이커, 벌크헤드, 폴백 |
| `memory` | 대용량 업로드, SSE 플러드, 세션 누적 | 스트리밍 I/O, 커넥션 제한, 캐시 축출 |
| `full` | 전체 모드 동시 | 전체 수비 |

---

## 실제 배틀 예시

> Spring Boot 앱(SevMerge)을 대상으로 `security` 모드 배틀 실행 결과

### 배틀 시작

```
Judge: 소스 경로 검증 중...
  lsof -ti :8080 → PID 25539
  ps 확인 → /Users/park/Desktop/SevMerge/out/production/classes
  ✅ 실제 소스: ~/Desktop/SevMerge (사용자 입력과 상이 → 자동 교정)

Framework: Spring Boot (Gradle)
Log: stdout
Red Agent 투입 →
```

### Round 1 — Red Agent 공격

```
[NOT_VULNERABLE] SQL Injection
[NOT_VULNERABLE] XSS (Thymeleaf 자동 인코딩)
[NOT_VULNERABLE] Path Traversal

ATTACK: Rate Limiting — Login
REQUEST: for i in $(seq 1 20); do curl -X POST http://localhost:8080/login ...
RESPONSE_STATUS: 200 (20번 모두)
RESULT: VULNERABLE
EVIDENCE: 20번 연속 요청 전부 200 반환, 잠금 없음

ATTACK: Rate Limiting — Email OTP
REQUEST: for i in $(seq 1 10); do curl -X POST http://localhost:8080/api/email/send ...
RESPONSE_STATUS: 200 (10번 모두)
RESULT: VULNERABLE
EVIDENCE: OTP 무제한 발송 가능, 6자리 브루트포스 허용

ATTACK: CSRF
REQUEST: curl -X POST http://localhost:8080/login -H "Origin: http://evil.com"
RESPONSE_STATUS: 200
RESULT: VULNERABLE
EVIDENCE: 크로스 오리진 POST 허용, _csrf 토큰 없음

... (총 10개 발견)
```

### Round 1 — Blue Agent 패치

```
VULNERABILITY: [H1] Rate Limiting — Login
FILE_PATCHED: src/main/java/.../core/filter/RateLimitFilter.java (NEW)
CHANGE_DESCRIPTION: IP별 5req/60s 버킷, 초과 시 5분 잠금 + 429 반환
DIFF:
+ @Component
+ public class RateLimitFilter implements Filter {
+     private final Map<String, Bucket> loginBuckets = new ConcurrentHashMap<>();
+     // POST /login: 5 req/60s, lockout 5min → 429
+ }
RELOAD_VERIFIED: YES (./gradlew compileJava → BUILD SUCCESSFUL)

VULNERABILITY: [M1] CSRF
FILE_PATCHED: src/main/java/.../core/config/SecurityConfig.java (NEW)
CHANGE_DESCRIPTION: CookieCsrfTokenRepository 활성화, 폼에 자동 토큰 주입
DIFF:
+ http.csrf(csrf -> csrf
+     .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()))
RELOAD_VERIFIED: YES

... (총 10개 파일 패치, BUILD SUCCESSFUL)
```

### Judge 재검증

```
Judge: 서버 재시작 (./gradlew bootRun)...
Judge: 직접 검증 중 (서브에이전트 없이):

  Headers: curl -sI http://localhost:8080 | grep x-frame
  → X-Frame-Options: DENY ✅
  → X-Content-Type-Options: nosniff ✅

  Rate limit: for i in 1..6; do curl POST /login; done
  → 1:200 2:200 3:200 4:200 5:200 6:429 ✅

  CSRF: curl -H "Origin: http://evil.com" POST /login
  → 403 Forbidden ✅

Red Agent 재투입 (VULNERABLE 10개만 재시도)...
```

### 최종 결과

```
=== Security Battle Report ===
Date: 2026-06-21
Target: http://localhost:8080
Framework: Spring Boot (Gradle)
Winner: ✅ BLUE TEAM
Total Rounds: 1

Vulnerability Summary:
┌───┬──────────────────────────┬──────────┬─────────┐
│ # │ Type                     │ Severity │ Patched │
├───┼──────────────────────────┼──────────┼─────────┤
│ 1 │ Login Rate Limiting      │ HIGH     │ ✅       │
│ 2 │ Email OTP Rate Limiting  │ HIGH     │ ✅       │
│ 3 │ SMS OTP Rate Limiting    │ HIGH     │ ✅       │
│ 4 │ CSRF — No Tokens         │ MEDIUM   │ ✅       │
│ 5 │ Logout via GET           │ MEDIUM   │ ✅       │
│ 6 │ Session Cookie Flags     │ MEDIUM   │ ✅       │
│ 7 │ Missing Security Headers │ LOW      │ ✅       │
│ 8 │ /error Stack Trace Leak  │ LOW      │ ✅       │
│ 9 │ Auth State in Redirect   │ LOW      │ ✅       │
│10 │ No Account Lockout       │ LOW      │ ✅       │
└───┴──────────────────────────┴──────────┴─────────┘

10/10 vulnerabilities patched. Red exhausted all vectors.
```

---

## 스케줄 배틀 (지속형)

스테이징 서버에 주기적으로 공격:

```
Judge: 스케줄 배틀 모드
Red: @Scheduled(fixedRate=300000) — 5분마다 공격 루프 실행
Blue: 공격 성공률 실시간 모니터링

공격 성공률: 2/50 (4%) → 임계값 이하, 계속 모니터링
공격 성공률: 12/50 (24%) → 임계값 초과!
  → BREACHED_ENDPOINT: /api/payment
  → BREACHED_LINE: PaymentService.java:87
  → DYNAMIC_RULE: 해당 IP 동적 차단 + 패턴 블록 적용
  → 개발자 알림 로그: [CRITICAL] Payment endpoint breached at 14:32:05
```

---

## 설치

```bash
# 클론
git clone https://github.com/manabout-town/red-blue-battle.git

# Claude Code 스킬 디렉토리에 복사
cp -r red-blue-battle ~/.claude/skills/red-blue-battle
```

---

## 사용법

Claude Code에서 자연어로:

```
# 보안 배틀
레드팀 블루팀 보안 배틀 해줘. http://localhost:8080, 소스: ~/Desktop/myapp

# 디자인 배틀
UI 접근성이랑 성능 배틀 돌려줘. http://localhost:3000, 코드: ~/Desktop/frontend

# 카오스 테스트
트래픽 과부하 배틀. http://localhost:8080, src: ~/Desktop/myapp

# 전체 배틀
full 모드로 다 돌려줘. URL: http://localhost:8080, 소스: ~/Desktop/myapp

# 스케줄 배틀 (스테이징)
스테이징 서버에 5분마다 공격 스케줄러 만들어줘. http://staging.myapp.com
```

Claude가 자동으로:
1. 소스 경로 검증 (실행 프로세스 classpath 대조)
2. 프레임워크 + 로그 위치 탐지
3. Red/Blue Agent 격리 투입
4. 라운드별 판정 + 서버 재시작
5. 최종 보고서 생성

---

## 토큰 사용량 (참고)

| 모드 | 라운드당 | 5라운드 상한 |
|------|---------|------------|
| security | ~60-100k | ~500k |
| design | ~40-80k | ~400k |
| full | ~100-150k | ~750k |

기본 max rounds: 5 (시작 시 변경 가능)

---

## 주의사항

- **본인 소유 앱에만 사용** (타인 서버 공격 금지)
- IntelliJ로 실행한 앱은 패치 후 직접 재시작 필요
- design 모드는 lighthouse / playwright / axe-core 필요 (없으면 자동 설치 시도)
- 스케줄 배틀은 스테이징 환경에서만 사용 (프로덕션 금지)

---

## 파일 구조

```
red-blue-battle/
├── SKILL.md                    # 스킬 본문 (Claude 지시서)
├── references/
│   └── battle-modes.md         # 10개 모드 상세 Red/Blue 프롬프트
└── evals/
    └── evals.json              # 테스트 케이스 3개
```
