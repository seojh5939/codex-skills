# MVVM vs MVI 선택 가이드

## 선택 기준
- MVVM: 화면 수가 많고 UI 상태가 복잡하지 않을 때, 팀이 익숙할 때
- MVI: 상태 일관성과 추적 가능성이 중요할 때, 단방향 데이터 흐름이 필요할 때

## 반드시 확인할 질문
- "이번 템플릿은 MVVM과 MVI 중 어떤 패턴으로 구성할까요?"

## MVVM 기본 구조 예시
```kotlin
class SampleViewModel(
    private val getUserUseCase: GetUserUseCase
) : ViewModel() {
    private val _uiState = MutableStateFlow(SampleUiState())
    val uiState: StateFlow<SampleUiState> = _uiState

    fun load() = viewModelScope.launch {
        val user = getUserUseCase()
        _uiState.update { it.copy(userName = user.name) }
    }
}
```

## MVI 기본 구조 예시
```kotlin
sealed interface SampleIntent {
    data object Load : SampleIntent
}

data class SampleState(
    val userName: String = "",
    val isLoading: Boolean = false
)

class SampleStore(
    private val getUserUseCase: GetUserUseCase
) : ViewModel() {
    private val _state = MutableStateFlow(SampleState())
    val state: StateFlow<SampleState> = _state

    fun dispatch(intent: SampleIntent) {
        when (intent) {
            SampleIntent.Load -> load()
        }
    }

    private fun load() = viewModelScope.launch {
        _state.update { it.copy(isLoading = true) }
        val user = getUserUseCase()
        _state.update { it.copy(userName = user.name, isLoading = false) }
    }
}
```
