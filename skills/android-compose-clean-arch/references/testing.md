# 테스트 예시

## Unit Test (domain)
```kotlin
class GetUserUseCaseTest {
    private val repository = FakeUserRepository()
    private val useCase = GetUserUseCase(repository)

    @Test
    fun `사용자 이름을 반환한다`() = runTest {
        val user = useCase()
        assertEquals("David", user.name)
    }
}
```

## Compose UI Test
```kotlin
@get:Rule
val composeTestRule = createComposeRule()

@Test
fun user_name_is_displayed() {
    composeTestRule.setContent {
        SampleScreen(state = SampleUiState(userName = "David"))
    }

    composeTestRule.onNodeWithText("David").assertIsDisplayed()
}
```

## 기본 원칙
- domain 유스케이스 우선 테스트하기
- UI 테스트는 화면 핵심 상호작용만 검증하기
