# 2. Concurrency & Background Work

## 2.1 Coroutines & Flow

### Coroutines

- Lightweight threads managed by Kotlin runtime.
- Mark suspendable operations with `suspend`.
- Use structured concurrency via scopes (`viewModelScope`, `lifecycleScope`).

```kotlin
fun loadUser(id: String) {
    viewModelScope.launch {
        val user = repository.getUser(id)   // suspend function
        _state.value = state.value.copy(user = user)
    }
}
```

**Dispatchers**
- `Dispatchers.Main` – UI work.
- `Dispatchers.IO` – network, disk I/O.
- `Dispatchers.Default` – CPU-intensive work.

### Flow

- Cold asynchronous stream.
- Supports operators: `map`, `filter`, `debounce`, `flatMapLatest`, etc.
- Integrates well with Room and DataStore.

```kotlin
fun search(query: String): Flow<List<Item>> =
    flow {
        emit(api.search(query)) // network call
    }.flowOn(Dispatchers.IO)
```

**Interview Angles**
- `launch` vs `async`.
- `Flow` vs `LiveData`.
- Handling cancellation & exception propagation.

---

## 2.2 WorkManager, JobScheduler, AlarmManager

### WorkManager

Use when:
- Work must be **guaranteed** to run eventually.
- Work should respect conditions (Wi-Fi, charging).
- Work should persist across app restarts & device reboots.

```kotlin
class SyncWorker(appContext: Context, params: WorkerParameters) :
    CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        // sync data with server
        return Result.success()
    }
}
```

Enqueue:

```kotlin
val workRequest = OneTimeWorkRequestBuilder<SyncWorker>().build()
WorkManager.getInstance(context).enqueue(workRequest)
```

### JobScheduler

- System API for scheduling jobs (API 21+).
- WorkManager uses it internally on newer devices.
- Use WorkManager instead of direct JobScheduler in most app code.

### AlarmManager

- Triggers exact or inexact alarms at specific times.
- Not a guarantee of background execution if OS kills your process.
- Use for alarms/reminders; combine with `PendingIntent`.

**Interview Angles**
- When to use WorkManager vs Foreground Service vs AlarmManager.
- How WorkManager behaves with Doze mode & app force-stop.

---

## 2.3 Threading & Synchronization Issues

### Common Problems

- Updating UI from background thread → must use main thread.
- Race conditions: two coroutines writing to same shared state.
- Deadlocks: blocking the main thread (`Thread.sleep`, `runBlocking` in UI).

### Mitigations

- Prefer immutable data structures.
- Confine mutable state to a single thread or use `Mutex`.
- Avoid `GlobalScope`; always use structured scopes.

```kotlin
private val mutex = Mutex()
private var counter = 0

suspend fun increment() {
    mutex.withLock {
        counter++
    }
}
```

### Interview Angles

- Explain race condition with example.
- How coroutines help avoid callback hell and threading issues.
- Cancellation rules in coroutines (cooperative cancellation).