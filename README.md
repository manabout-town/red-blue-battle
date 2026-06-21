# Red/Blue Team Battle — Claude Code Skill

레드팀(공격자)과 블루팀(방어자)이 실제 실행 중인 앱을 두고 자동으로 배틀을 벌이는 Claude Code 스킬.

## 개요

Judge(메인 Claude)가 두 서브에이전트를 격리해 오케스트레이션:

| 역할 | 정보 접근 | 역할 |
|------|----------|------|
| Red Agent | URL만 (블랙박스) | 실제 HTTP 공격 실행 |
| Blue Agent | 소스코드 + 로그 | 취약점 패치 |
| Judge | 전체 | 판정 + 보고서 |

## 배틀 모드

| 모드 | 레드팀 공격 | 블루팀 수비 |
|------|-----------|-----------|
| `security` | SQL Injection, XSS, Auth bypass, CSRF, Rate limit 등 10가지 | 코드 패치, 입력검증 |
| `design` | Lighthouse 성능, axe-core 접근성, 시각적 감사 | CSS, 컴포넌트, a11y 수정 |
| `full` | 보안 + 디자인 동시 | 모든 패치 |

## 승리 조건

- **Blue 승**: 레드가 모든 공격 벡터 소진 (블루 패치 돌파 못함)
- **Red 승**: 블루 패치 후에도 동일 취약점 재현
- **무승부**: 최대 라운드 도달 (기본 5라운드)

## 설치

```bash
# ~/.claude/skills/ 아래에 복사
cp -r red-blue-battle ~/.claude/skills/
```

## 사용법

Claude Code에서:
```
레드팀 블루팀 배틀 해줘
```
또는
```
내 Spring Boot 앱 보안 배틀 돌려줘. URL: http://localhost:8080, 소스: ~/Desktop/myapp
```

Claude가 배틀 모드, URL, 소스 경로, 최대 라운드를 물어본 후 자동으로 진행.

## 실제 배틀 예시

**발견된 취약점 (SevMerge 앱):**

| # | 유형 | 심각도 | 패치 결과 |
|---|------|--------|---------|
| H1 | Login Rate Limiting 없음 | HIGH | ✅ 429 반환 |
| H2 | Email OTP Rate Limiting 없음 | HIGH | ✅ 429 반환 |
| H3 | SMS OTP Rate Limiting 없음 | HIGH | ✅ 429 반환 |
| M1 | CSRF 토큰 없음 | MEDIUM | ✅ 403 반환 |
| M2 | GET /logout CSRF | MEDIUM | ✅ POST 전환 |
| M3 | Session Cookie Secure/SameSite 없음 | MEDIUM | ✅ 플래그 추가 |
| L1 | 보안 헤더 미설정 | LOW | ✅ 전체 추가 |
| L2 | /error 스택트레이스 노출 | LOW | ✅ 커스텀 핸들러 |
| L3 | 리다이렉트 URL 역할 노출 | LOW | ✅ 파라미터 제거 |
| L4 | 계정 잠금 없음 | LOW | ✅ 5회 실패 → 10분 잠금 |

**결과: Blue Team 승리 (10/10 패치 확인)**

## 주요 기능

- **정보 격리**: Red Agent는 소스코드/로그 절대 불가. 진짜 블랙박스 공격.
- **소스 경로 자동검증**: `lsof + ps`로 실행 중인 프로세스의 실제 소스 경로 탐지
- **재시작 자동화**: IntelliJ / bootRun / JAR / npm dev 케이스별 처리
- **토큰 효율**: NOT_VULNERABLE 응답 압축, 단순 재검증은 Judge 직접 curl
- **design 도구 자동설치**: lighthouse / playwright / axe-core 없으면 자동 설치

## 제한사항

- 본인 소유 앱에만 사용
- IntelliJ 실행 앱은 재시작 시 사용자 개입 필요
- 라운드당 ~60-100k 토큰 소요

## 파일 구조

```
red-blue-battle/
├── SKILL.md          # 스킬 본문 (Claude가 읽는 지시서)
└── evals/
    └── evals.json    # 테스트 케이스 3개
```
