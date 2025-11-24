# 4. Persistence & Databases

## 4.1 SQLite

- Built-in relational database.
- Direct usage via `SQLiteOpenHelper` or `SupportSQLiteOpenHelper`.

Drawbacks:
- Manual SQL queries & cursor handling.
- Error-prone, more boilerplate than Room.

---

## 4.2 Room

- ORM over SQLite from Jetpack.
- Compile-time SQL verification.

```kotlin
@Entity
data class UserEntity(
    @PrimaryKey val id: String,
    val name: String
)

@Dao
interface UserDao {

    @Query("SELECT * FROM UserEntity WHERE id = :id")
    fun getUser(id: String): Flow<UserEntity>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(user: UserEntity)
}
```

Database:

```kotlin
@Database(entities = [UserEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```

---

## 4.3 SharedPreferences / DataStore

### SharedPreferences

- Key-value storage.
- Synchronous API → can cause ANR if used on main thread for heavy writes.

### DataStore

- Replacement for SharedPreferences.
- Asynchronous, uses coroutines and Flow.

Preferences DataStore example:

```kotlin
val Context.settingsDataStore by preferencesDataStore("settings")

object SettingsKeys {
    val DARK_MODE = booleanPreferencesKey("dark_mode")
}

val darkModeFlow: Flow<Boolean> = context.settingsDataStore.data
    .map { prefs -> prefs[SettingsKeys.DARK_MODE] ?: false }
```

---

## 4.4 Offline-First Architecture

- Design app to be fully usable offline.
- Use local DB (Room) as single source of truth.
- Queue changes locally and sync when online.

Steps:
1. Read from DB for immediate display.
2. Start background sync from network → update DB.
3. Handle conflict resolution.

**Interview Angles**
- How to handle offline changes that conflict with new server state.
- How to show sync status and resolve merge conflicts in UI.

---

## 4.5 Migration Strategies

Room migration:

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL(
            "ALTER TABLE UserEntity ADD COLUMN age INTEGER NOT NULL DEFAULT 0"
        )
    }
}

val db = Room.databaseBuilder(context, AppDatabase::class.java, "app-db")
    .addMigrations(MIGRATION_1_2)
    .build()
```

Strategies:
- Explicit migrations vs `fallbackToDestructiveMigration`.
- Handling schema changes in production apps with millions of users.

**Interview Angles**
- What happens if you change entity fields but don’t provide migration?
- Pros/cons of destructive migration.