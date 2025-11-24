# 5. Security & Authentication

## 5.1 Biometric Authentication

- Use `BiometricPrompt` for fingerprint/face authentication.
- Good for unlocking app / sensitive screens (not a full replacement of server auth).

Key parts:
- `BiometricPrompt` and `BiometricPrompt.PromptInfo`.
- Handling success, error, and fallback to device PIN/pattern.

---

## 5.2 OAuth2 / JWT

### OAuth2

- Standard for delegated authorization.
- Common flows:
  - Authorization Code with PKCE for mobile apps.
- Used by Google Sign-In, Facebook Login, etc.

### JWT (JSON Web Token)

- Encoded token with header, payload, signature.
- Usually passed in `Authorization: Bearer <token>` header.
- Contains claims like user id, expiration.

Security best practices:
- Store tokens in secure storage (EncryptedSharedPreferences/DataStore).
- Refresh tokens carefully; handle expiry.

---

## 5.3 Encryption & Decryption

- Use Android Keystore to store cryptographic keys.
- Use high-level APIs like `EncryptedSharedPreferences` and `EncryptedFile` when possible.

Example using EncryptedSharedPreferences:

```kotlin
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val encryptedPrefs = EncryptedSharedPreferences.create(
    context,
    "secure_prefs",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)

encryptedPrefs.edit()
    .putString("access_token", token)
    .apply()
```

**Interview Angles**
- Where to store tokens and why.
- Risks of storing sensitive data in plain SharedPreferences or files.