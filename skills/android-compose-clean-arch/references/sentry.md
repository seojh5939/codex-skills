# Sentry 연동 가이드

## Gradle 의존성
```kotlin
// app/build.gradle.kts
plugins {
    id("io.sentry.android.gradle") version "4.8.0"
}

dependencies {
    implementation("io.sentry:sentry-android:7.8.0")
}
```

## Application 초기화 예시
```kotlin
@HiltAndroidApp
class SampleApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        SentryAndroid.init(this) { options ->
            options.dsn = BuildConfig.SENTRY_DSN
            options.isDebug = BuildConfig.DEBUG
            options.tracesSampleRate = 0.1
        }
    }
}
```

## 보안 및 개인정보
- 민감 정보는 로그/태그/브레드크럼에 포함하지 않기
- DSN은 BuildConfig 또는 local.properties 기반으로 분리하기
