# 네트워크 및 DI 템플릿

## core 네트워크 의존성
- Retrofit2
- OkHttp
- OkHttp Logging Interceptor

## Hilt 모듈 예시
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides
    @Singleton
    fun provideOkHttpClient(): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor(HttpLoggingInterceptor().apply {
                level = HttpLoggingInterceptor.Level.BASIC
            })
            .build()
    }

    @Provides
    @Singleton
    fun provideRetrofit(client: OkHttpClient): Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://example.com/")
            .client(client)
            .addConverterFactory(MoshiConverterFactory.create())
            .build()
    }

    @Provides
    @Singleton
    fun provideApi(retrofit: Retrofit): SampleApi {
        return retrofit.create(SampleApi::class.java)
    }
}
```

## data 모듈 Repository 구현 예시
```kotlin
class UserRepositoryImpl(
    private val api: SampleApi
) : UserRepository {
    override suspend fun getUser(): User {
        val dto = api.getUser()
        return dto.toDomain()
    }
}
```
