# 모듈 구조 및 의존성

## 모듈 목록
- app: 실제 실행 앱, Navigation, Hilt Application, 진입점
- core: 공통 유틸, 공통 설정, 공통 DI 계약
- domain: 유스케이스, 엔티티, 인터페이스 (순수 Kotlin)
- data: Repository 구현, Remote/Local 데이터 소스
- feature-sample: 샘플 기능 모듈 (UI + 상태)

## 의존성 방향
- app -> feature-sample, data, domain, core
- feature-sample -> domain, core
- data -> domain, core
- core -> (독립)
- domain -> (독립)

## 패키지 가이드
- domain
  - model
  - usecase
  - repository (interface)
- data
  - remote (api, dto)
  - local (db, datastore)
  - mapper
  - repository (implementation)
- core
  - di
  - util
  - result (에러 모델)
- feature-sample
  - ui
  - state (ViewModel or MVI store)
  - mapper (UI 모델 변환)

## XML 보조 지원
- 각 모듈에서 viewBinding 활성화 가능
- Compose 화면에 XML을 섞을 때는 ComposeView/AndroidView 활용
