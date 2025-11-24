# 8. Play Store & App Distribution

## 8.1 APK / AAB

### APK

- Android application package installed on device.
- Used for debugging and direct installs.

### AAB (Android App Bundle)

- Recommended format for Play Store.
- Google Play generates optimized APKs per device (split by ABI, language, etc.).

Release flow:
1. Generate signed AAB.
2. Upload to Google Play Console.
3. Choose track: internal, closed, open, production.
4. Rollout release gradually.

---

## 8.2 ProGuard / R8 (Code Shrinking & Obfuscation)

- R8 is default code shrinker (combines ProGuard + D8).
- Shrinks, optimizes, obfuscates code.

Example ProGuard rules:

```pro
# Keep Retrofit annotations and interfaces
-keepclassmembers class * {
    @retrofit2.http.* <methods>;
}

# Keep model classes for JSON parsing if using reflection
-keepclassmembers class com.example.app.model.** {
    *;
}
```

**Interview Angles**
- Why obfuscation is useful (smaller size, mild reverse engineering protection).
- How to debug crashes with obfuscated stack traces (mapping files).