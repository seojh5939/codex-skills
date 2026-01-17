# feature-sample 템플릿

## 기능 시나리오
- 사용자 정보를 조회하고 화면에 표시하기

## domain
```kotlin
data class User(
    val id: String,
    val name: String
)

interface UserRepository {
    suspend fun getUser(): User
}

class GetUserUseCase(
    private val repository: UserRepository
) {
    suspend operator fun invoke(): User = repository.getUser()
}
```

## data
```kotlin
interface SampleApi {
    @GET("/user")
    suspend fun getUser(): UserDto
}

data class UserDto(
    val id: String,
    val name: String
)

fun UserDto.toDomain(): User = User(id, name)
```

## feature-sample UI (MVVM 기준)
```kotlin
data class SampleUiState(
    val userName: String = "",
    val isLoading: Boolean = false
)

@HiltViewModel
class SampleViewModel @Inject constructor(
    private val getUserUseCase: GetUserUseCase
) : ViewModel() {
    private val _uiState = MutableStateFlow(SampleUiState())
    val uiState: StateFlow<SampleUiState> = _uiState

    fun load() = viewModelScope.launch {
        _uiState.update { it.copy(isLoading = true) }
        val user = getUserUseCase()
        _uiState.update { it.copy(userName = user.name, isLoading = false) }
    }
}

@Composable
fun SampleScreen(
    state: SampleUiState,
    onLoad: () -> Unit
) {
    LaunchedEffect(Unit) { onLoad() }
    Text(text = state.userName)
}
```

## MVI 적용 시
- `references/mvvm-mvi.md`의 Intent/State/Reducer 구조로 변경하기
