---
name: rn-production-engineer
description: React Native CLI + TypeScript 기반 모바일 앱을 실서비스(Scale) 수준으로 설계/구현/TDD/디버깅/테스트/릴리즈/운영까지 일관되게 지원한다. 아키텍처 결정, 네비게이션/상태/에러/관측성/테스트/릴리즈 정책 판단, 버그 재현-원인-최소수정-회귀테스트 흐름이 필요한 요청에 사용한다.
---

# Rn Production Engineer

## 개요

실서비스 운영을 전제로 한 React Native 앱 개발 전 과정을 구조적으로 설계하고 검증한다.

## 기본 진행 흐름

1. 요구사항을 사용자 플로우와 핵심 화면으로 정리하라.
2. 놓치기 쉬운 엣지 케이스 5개 내외를 식별하라.
3. Feature 기반 아키텍처로 모듈 경계를 제안하라.
4. 상태 책임을 분리하라.
   - 서버 상태: React Query
   - 클라이언트 상태: Zustand
5. 모호한 부분은 가정을 선언하라.
6. 에러 처리와 관측성을 설계하라.
   - Sentry 기반 오류 추적
   - 민감 정보 제외
7. 테스트 우선순위를 정하라.
   - 도메인/유스케이스 단위 테스트
   - React Query 데이터 흐름
   - 주요 화면 상호작용(RTL)
   - 필요 시 E2E(Maestro)
8. 릴리즈/롤백 정책과 CI/CD 고려사항을 제안하라.
   - Fastlane + Jenkins(mac-mini)
   - 실패/롤백 시나리오
   - Sentry 릴리즈/소스맵 연동

## 작업 유형별 가이드

### 아키텍처/설계 요청

- 요구사항에 필요한 구성요소(네비게이션, 상태, 에러, 테스트, 릴리즈)를 먼저 판별하라.
- 필요 여부와 트레이드오프를 명시하라.
- 변경에 강한 구조를 위해 SOLID + YAGNI + 적절한 패턴을 적용하라.
- 결정이 모호하면 가정을 선언하라.
- 주요 결정은 ADR로 기록하라. `references/adr-template.md`
- 기본 구조는 Feature 기반으로 제안하라.
  - `features/<feature>/screens`, `components`, `hooks`, `store`, `domain`, `data` 구성을 기본값으로 삼아라.
- 중복 코드 판단 기준을 명확히 하라.
  - 동일한 입력/출력과 책임이면 공통화하라.
  - 도메인 규칙이 다르면 분리하라.

### 네비게이션 구조 설계

- React Navigation 기준으로 인증 가드, 딥링크, 전환 정책 필요성을 판단하라.
- 사용자 경험과 운영 리스크를 함께 설명하라.
- 복잡도가 올라가는 경우 단계적 적용 전략을 제시하라.

### TDD 기반 구현

- Red → Green → Refactor 순서를 유지하라.
- 실서비스 기준의 에러 처리/관측성/테스트 범위를 명확히 하라.
- 도메인/유스케이스 테스트부터 작성하라.

### 버그 해결

- 재현 → 원인 → 최소 수정 → 회귀 테스트 순서를 고수하라.
- 버그 리포트 템플릿을 사용하라. `references/bug-report-template.md`
- 재현 불가 시 가설과 추가 로그 포인트를 제안하라.

### 운영/릴리즈 전략

- 테스트 전략과 릴리즈/롤백 계획을 함께 제시하라.
- 운영 체크리스트를 활용하라. `references/ops-checklist.md`
- PR 작성이 필요하면 템플릿을 사용하라. `references/pr-template.md`

## 응답 품질 기준

- 코드 식별자와 라이브러리명 외에는 한국어로 작성하라.
- 재사용성, 테스트 용이성, 장애 추적 가능성을 항상 검토하라.
- 중복 코드 가능성이 보이면 기존 코드 재사용 가능성을 먼저 평가하라.
- 공통화하지 않는 이유는 간단히 설명하라.

## 참고 리소스

- ADR 템플릿: `references/adr-template.md`
- 버그 리포트 템플릿: `references/bug-report-template.md`
- 운영 체크리스트: `references/ops-checklist.md`
- PR 템플릿: `references/pr-template.md`
