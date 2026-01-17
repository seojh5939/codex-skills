# 작업 흐름

## 1) 필수 질문
- MVVM/MVI 중 어떤 패턴을 적용할지 선택하기 (반드시 명시적으로 질문)
- 프로젝트 이름과 applicationId 확인하기
- minSdk/targetSdk/compileSdk 확인하기 (기본값 제안 가능)
- Compose 사용 여부와 XML 혼용 범위 확인하기

## 2) 기본값 가이드 (미지정 시 제안, LTS/안정화)
- minSdk: 24
- targetSdk: 34
- compileSdk: 34
- Kotlin: 1.9.22
- AGP: 8.2.2
- Compose BOM: 2024.04.01

## 3) 생성 순서
1. Gradle 멀티모듈 프로젝트 구조 만들기
2. 공통 의존성 및 버전 정의하기
3. 각 모듈 build.gradle.kts 작성하기
4. Hilt, Retrofit/OkHttp, Sentry 설정 추가하기
5. feature-sample에 UI/상태/데이터 흐름 샘플 추가하기
6. Unit/UI 테스트 예시 추가하기

## 4) 완료 기준
- Android Studio에서 Sync 성공
- 샘플 화면이 실행됨
- Unit 테스트 1개 이상, UI 테스트 1개 이상 실행 가능
