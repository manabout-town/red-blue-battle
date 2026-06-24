# red-blue-battle

> 자신의 앱을 대상으로 레드팀(공격)과 블루팀(방어)이 자율적으로 배틀하는 Claude Code 스킬

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-5B4FE9)](https://claude.ai/code)

---

## 개요

`red-blue-battle`은 자신이 개발한 애플리케이션에 대해 **레드팀(공격자)과 블루팀(방어자)을 분리된 서브에이전트로 소환**해 자율 배틀을 수행하는 Claude Code 스킬이다.

- **Red Agent** — URL만 전달받는 블랙박스 공격자. 소스 코드·로그 접근 없음
- **Blue Agent** — 소스 코드 + 로그 전체 접근 가능한 방어자. 패치 즉시 적용

Judge(메인 Claude)가 배틀을 오케스트레이션하며, 라운드별 공격/패치 결과를 추적해 최종 보고서를 생성한다.

> **범위**: 자신이 소유한 애플리케이션에 한함. 시작 전 반드시 확인.

---

## 설치

```bash
# Claude Code 플러그인으로 설치
/plugin install /path/to/red-blue-battle

# 또는 개별 스킬로 복사
cp SKILL.md ~/.claude/skills/red-blue-battle.md
```

---

## 트리거 키워드

- `레드팀 블루팀`
- `보안 배틀`, `디자인 배틀`
- `취약점 찾아줘`, `UI 문제 찾아줘`
- `security battle`, `red team blue team`, `pentest`
- `접근성 검사`

---

## 배틀 모드

| 모드 | Red Team 공격 벡터 | Blue Team 대응 |
|------|--------------------|---------------|
| `security` | HTTP 익스플로잇, SQL Injection, XSS, 인증 우회 | 코드 패치, 입력 검증 강화 |
| `design` | Lighthouse 감사, axe-core 접근성, 시각적 스크린샷 비평 | CSS, 컴포넌트, a11y 수정 |
| `crawling` | 봇 스푸핑, 빠른 스크레이핑, 허니팟 탐지 | Anti-bot 규칙, 허니팟, 동적 IP 차단 |
| `fraud` | 중복 결제, 음수 금액, 쿠폰 남용 | 멱등성 키, 서버 검증, 속도 제한 |
| `chaos` | 부하 스파이크, Slow Loris, 대용량 페이로드 | 서킷 브레이커, 커넥션 제한, 타임아웃 |
| `exception` | Null 입력, 타입 혼동, 경계값, 잘못된 JSON | 글로벌 핸들러, 입력 검증, 오류 새니타이징 |
| `concurrency` | 레이스 컨디션, 이중 지출, 재고 경쟁 | 비관적 락, 낙관적 락, 원자적 연산 |
| `network` | 외부 API 타임아웃 시뮬레이션, 재시도 폭풍, 웹훅 남용 | 타임아웃 설정, 서킷 브레이커, 벌크헤드 |
| `memory` | 대용량 업로드, SSE 플러드, 세션 누적, 캐시 포이즈닝 | 스트림 I/O, 커넥션 제한, 퇴거 정책 |
| `full` | 위 모든 모드 조합 | 위 모든 대응 조합 |

---

## 워크플로우

```
1. 배틀 모드 선택 (security / design / full / ...)
2. 타겟 URL 입력 (실행 중인 애플리케이션)
3. 소스 코드 경로 입력 (로컬 디렉터리)
4. 최대 라운드 설정 (기본 5)
      ↓
Judge: 프레임워크·로그 경로 자동 감지
      ↓
[Round 1 ~ N]
  Red Agent:  공격 실행 (블랙박스, URL만 접근)
  Blue Agent: 공격 결과 분석 + 패치 + 서버 재시작
  Judge:      라운드 결과 평가
      ↓
최종 보고서 (공격 성공/실패, 패치 목록, 잔여 위험)
```

**승리 조건**
- Red가 모든 공격 벡터 소진 → **Blue 승**
- Blue 패치 후에도 Red가 익스플로잇 성공 → **Red 승**

---

## 지원 프레임워크

| 프레임워크 | 자동 감지 기준 | 로그 위치 |
|-----------|--------------|----------|
| Spring Boot | `pom.xml` / `build.gradle` | `logs/spring.log` + stdout |
| Next.js | `package.json` → `"next"` | stdout (dev 모드) |
| Express/Node | `package.json` → `"express"` | stdout 또는 `logs/` |
| Django | `manage.py` | stdout 또는 `django.log` |
| Laravel | `artisan` | `storage/logs/laravel.log` |

---

## 파일 구조

```
red-blue-battle/
├── SKILL.md              # 스킬 메인 정의
├── README.md
├── evals/                # 평가 케이스
└── references/
    └── battle-modes.md   # 모드별 상세 Red/Blue 프롬프트
```

---

## 라이선스

MIT
