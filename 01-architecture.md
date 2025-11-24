# 1. Architecture & Design

## 1.1 MVVM / MVI / MVP

### MVVM (Model–View–ViewModel)

- **Model** – data layer: repositories, data sources, DTOs, entities.
- **View** – UI layer: Activities, Fragments, Composables.
- **ViewModel** – holds UI state & business logic, survives configuration changes, exposes state via `LiveData` / `StateFlow`.

```kotlin
data class LoginUiState(
    val isLoading: Boolean = false,
    val isSuccess: Boolean = false,
    val errorMessage: String? = null
)

class LoginViewModel(
    private val loginRepository: LoginRepository
) : ViewModel() {

    private val _state = MutableStateFlow(LoginUiState())
    val state: StateFlow<LoginUiState> = _state

    fun login(username: String, password: String) {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            val result = loginRepository.login(username, password)
            _state.update {
                it.copy(
                    isLoading = false,
                    isSuccess = result.isSuccess,
                    errorMessage = result.exceptionOrNull()?.message
                )
            }
        }
    }
}
```

**Key ideas:**
- View observes `state` and reacts; it does not hold business logic.
- One-way data flow from ViewModel → View.
- Use immutable state models.

### MVI (Model–View–Intent)

- **Intent** – user actions / UI events (button clicks, text changes).
- **Model (State)** – immutable UI state.
- **Reducer** – pure function `(state, event) -> newState`.

Benefits:
- Full state is explicit and traceable.
- Works very well with Kotlin `Flow` and Jetpack Compose.

### MVP (Model–View–Presenter)

- **View** – UI + interface exposed to Presenter.
- **Presenter** – handles logic, calls `view.showData(...)`.
- **Model** – data layer.

Now considered legacy in Android; MVVM/MVI works better with lifecycle components & ViewModel.

### Interview Angles

- Compare MVVM vs MVP vs MVI.
- Benefits of immutable UI state.
- How to handle one-off events (navigation, toast) vs persistent state.

---

## 1.2 Clean Architecture

Layers:

1. **Domain layer**
   - Pure Kotlin, no Android imports.
   - Contains entities & use cases.
2. **Data layer**
   - Repositories, data sources (network, db), DTOs, mappers.
3. **Presentation layer**
   - ViewModels, UI models, Fragments, Activities, Compose.

```kotlin
// Domain
data class User(val id: String, val name: String)

interface UserRepository {
    suspend fun getUser(id: String): User
}

class GetUserUseCase(private val repository: UserRepository) {
    suspend operator fun invoke(id: String) = repository.getUser(id)
}
```

**Why Clean Architecture?**
- Separation of concerns.
- Testability (domain layer is framework-agnostic).
- Flexibility to swap data sources or UI without touching core business rules.

**Interview Angles**
- Which layer should know about Retrofit? Room? ViewModel?
- Why should the Domain layer not depend on Android framework classes?
- How to structure a medium/large app using Clean Architecture.

---

## 1.3 Jetpack Components

### ViewModel

- Holds UI state & logic.
- Survives configuration changes (`rotation`, `multi-window`).
- Avoid leaking Activity/Fragment references.

```kotlin
class MainViewModel(
    private val getUserUseCase: GetUserUseCase
) : ViewModel() {

    private val _user = MutableStateFlow<User?>(null)
    val user: StateFlow<User?> = _user

    fun loadUser(id: String) {
        viewModelScope.launch {
            _user.value = getUserUseCase(id)
        }
    }
}
```

### LiveData

- Lifecycle-aware observable data holder.
- View subscribes within lifecycle owner (Activity/Fragment).
- Often replaced by `Flow`/`StateFlow` but still widely used.

### Navigation Component

- Handles navigation between destinations (Fragments, Activities).
- Provides type-safe arguments using Safe Args.
- Manages back stack / deep links.

### DataStore

- Replacement for `SharedPreferences`.
- Async, built with coroutines and Flow.
- Two flavors:
  - Preferences DataStore (key-value)
  - Proto DataStore (typed schema)

```kotlin
val Context.dataStore by preferencesDataStore("settings")

object SettingsKeys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
}

suspend fun enableDarkMode(context: Context) {
    context.dataStore.edit { prefs ->
        prefs[SettingsKeys.DARK_MODE] = true
    }
}
```

---

## 1.4 Dependency Injection (Hilt / Dagger)

### Why DI?

- Decouple object creation from usage.
- Swap implementations (e.g., fake vs real repository).
- Improve testability.

### Hilt Basics

```kotlin
@HiltAndroidApp
class MyApp : Application()

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit =
        Retrofit.Builder()
            .baseUrl("https://api.example.com")
            .build()
}

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {

    @Inject lateinit var retrofit: Retrofit
}
```

Concepts:
- **Components** – define scope (Singleton, ActivityRetained, ViewModel, etc.).
- **Modules** – tell Hilt how to build dependencies.
- **Entry points** – classes where you can `@Inject` dependencies.

### Interview Angles

- Pros/cons of DI frameworks vs manual DI.
- `@Singleton` scope vs `@ActivityScoped` vs `@ViewModelScoped`.
- Hilt vs Dagger vs Koin.

---

## 1.5 Repository Pattern & Single Source of Truth

### Repository Pattern

- Abstract data operations behind an interface.
- Hide whether data comes from network, DB, cache, etc.

```kotlin
interface UserRepository {
    fun getUser(id: String): Flow<User>
    suspend fun refreshUser(id: String)
}

class UserRepositoryImpl(
    private val api: UserApi,
    private val dao: UserDao
) : UserRepository {

    override fun getUser(id: String): Flow<User> =
        dao.getUser(id).map { it.toDomain() }

    override suspend fun refreshUser(id: String) {
        val response = api.getUser(id)
        dao.insert(response.toEntity())
    }
}
```

### Single Source of Truth (SSOT)

- App chooses *one* canonical source for data for a given entity.
- Typically, local database is SSOT; network updates DB, UI observes DB.
- Benefits:
  - Consistent data model.
  - Offline support.
  - Easier caching/invalidation.

### Interview Angles

- Explain a typical data flow: API → Repository → DB → ViewModel → UI.
- How SSOT helps avoid race conditions and inconsistent state.
- How to implement SSOT with Room + Retrofit + Flow.