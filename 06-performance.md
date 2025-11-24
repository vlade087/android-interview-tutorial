# 6. Performance & Optimization

## 6.1 Memory Leaks (Profiler, LeakCanary)

Common causes:
- Long-lived references to Activity/Fragment in singletons.
- Anonymous inner classes / callbacks holding context.
- Not clearing listeners (e.g. View binding, observers).

Tools:
- Android Studio Memory Profiler → see allocations.
- LeakCanary → detect leaks at runtime.

**Mitigations**
- Use `applicationContext` when UI context not needed.
- Clear references in `onDestroyView` (for Fragments).
- Use lifecycle-aware components.

---

## 6.2 Profiling CPU, Memory, Battery

- **CPU Profiler**: find heavy methods, slow frames.
- **Memory Profiler**: track allocations, GC events, leaks.
- **Energy Profiler**: measure impact on battery.

Best practices:
- Avoid unnecessary wake locks.
- Batch background work; prefer WorkManager.
- Use efficient data structures and algorithms.

---

## 6.3 Lazy Loading / Pagination

- Load only what’s visible or required.
- Use Paging 3 for large lists.

With Paging 3:
- Define `PagingSource` for network/db.
- Expose `Pager` as Flow to UI.
- Handle `LoadState` for loading/error/empty.

Benefits:
- Reduced memory usage.
- Better perceived performance.

---

## 6.4 Bitmap Optimization (Glide, Coil)

Issues:
- Large bitmaps cause OOM.
- Slow scrolling due to heavy decoding.

Use image libraries:
- **Glide**, **Coil**, **Picasso**.

Example with Coil:

```kotlin
imageView.load(url) {
    crossfade(true)
    placeholder(R.drawable.placeholder)
    error(R.drawable.error_placeholder)
}
```

Tips:
- Resize images to the view size.
- Use caching (memory + disk).
- Prefer vector drawables where possible.

**Interview Angles**
- How to avoid OOM when showing many images.
- Difference between memory cache vs disk cache.