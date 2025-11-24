# 7. Testing

## 7.1 Unit Testing (JUnit, Mockito)

- Test business logic without Android dependencies.
- Use JUnit for assertions and Mockito/MockK for mocking.

```kotlin
class GetUserUseCaseTest {

    private val repository = mock<UserRepository>()
    private val useCase = GetUserUseCase(repository)

    @Test
    fun `returns user from repository`() = runTest {
        val user = User("1", "John")
        whenever(repository.getUser("1")).thenReturn(user)

        val result = useCase("1")

        assertEquals(user, result)
    }
}
```

---

## 7.2 Instrumentation Testing (Espresso)

- Runs on device/emulator.
- Tests UI interactions and integration.

```kotlin
@Test
fun login_showsErrorOnInvalidCredentials() {
    onView(withId(R.id.username)).perform(typeText("wrong"))
    onView(withId(R.id.password)).perform(typeText("1234"), closeSoftKeyboard())
    onView(withId(R.id.loginButton)).perform(click())
    onView(withText("Login failed")).check(matches(isDisplayed()))
}
```

---

## 7.3 UI Testing (Incl. Compose)

Compose UI test example:

```kotlin
@get:Rule
val composeTestRule = createComposeRule()

@Test
fun greeting_showsName() {
    composeTestRule.setContent {
        Greeting(name = "Android")
    }

    composeTestRule
        .onNodeWithText("Hello Android!")
        .assertIsDisplayed()
}
```

---

## 7.4 Test Coverage

- Use JaCoCo / Gradle plugins to measure.
- Focus on covering critical business logic and edge cases, not just hitting a %.

---

## 7.5 CI/CD Pipeline

Typical CI Steps (e.g. GitHub Actions):

1. Checkout repository.
2. Install JDK and Android SDK.
3. Run:
   - `./gradlew lint`
   - `./gradlew test`
   - `./gradlew assembleDebug`
4. Optionally run instrumentation tests on emulator.
5. Archive build artifacts (APK/AAB).

**Interview Angles**
- Why automated tests matter for large teams.
- What to run on each PR vs nightly builds.