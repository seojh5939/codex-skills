---
name: android-compose-clean-arch
description: Kotlin + Jetpack Compose 기반 Android 앱을 Clean Architecture 멀티모듈로 설계, 생성, 수정할 때 사용. MVVM 또는 MVI 선택을 명시적으로 확인해야 하며, Hilt DI, Retrofit/OkHttp, Sentry 글로벌 로깅, Unit/UI 테스트 예시, SOLID/YAGNI 원칙을 반영한 구조 템플릿이 필요할 때 트리거.
---

# Android Compose Clean Arch

## 개요
Clean Architecture 기반 멀티모듈 Android 프로젝트 템플릿을 구성하고, MVVM/MVI 선택에 따라 구조와 샘플 코드를 제공하기 위한 스킬이다.

## 작업 흐름 (필수)
1. MVVM/MVI를 반드시 명시적으로 물어보고 선택을 받기
2. 프로젝트 기본값을 확인하고 필요한 값만 추가 질문하기
3. 모듈 구조와 의존성 그래프를 확정하기
4. Gradle 설정, DI, 네트워크, 에러 로깅, 테스트 템플릿을 생성하기
5. Android Studio에서 실행 가능 여부를 검증하기

## 기본 규칙
- 항상 MVVM/MVI 선택을 질문하고, 기본값은 MVVM으로 안내하되 사용자의 선택을 우선하기
- domain 모듈은 순수 Kotlin으로 유지하고 Android 의존성 금지하기
- core 모듈은 공통 유틸, 공통 설정, 공통 DI 계약만 포함하기
- data 모듈은 네트워크/로컬 데이터 소스를 포함하고 domain에만 의존하기
- feature-sample 모듈은 실제 기능 단위 샘플로 구성하고 UI와 상태 로직을 포함하기
- Compose 기본, XML은 viewBinding과 ComposeView/AndroidView로 보조 지원하기
- SOLID와 YAGNI 원칙에 맞게 과도한 추상화와 불필요한 공통화를 피하기
- Jenkins/Fastlane 관련 스크립트는 생성하지 않기

## 참고 자료
- `references/workflow.md`
- `references/module-structure.md`
- `references/mvvm-mvi.md`
- `references/gradle-templates.md`
- `references/network-di.md`
- `references/sentry.md`
- `references/testing.md`
- `references/feature-sample.md`
