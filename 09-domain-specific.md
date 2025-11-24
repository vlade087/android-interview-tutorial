# 9. Domain-Specific Topics

## 9.1 FinTech – Payment SDKs & Secure Transactions

Key points:
- Use official, PCI-compliant payment SDKs (Stripe, PayPal, Adyen, local gateways).
- Never handle raw card data directly if you can avoid it; use tokenization.
- Always use HTTPS/TLS; consider SSL pinning for high-security apps.

Flows:
- Collect card details via SDK UI or tokenization API.
- Send token to your backend, never raw card number.
- Handle 3D Secure / Strong Customer Authentication.

Security:
- Store minimal data.
- Use secure storage for tokens.
- Log carefully; never log sensitive data.

---

## 9.2 Social – Real-Time Chat & Media Upload Optimization

Real-time chat:
- Use WebSockets, Firebase Realtime Database, or Firestore.
- Features: typing indicator, read receipts, presence.

Media uploads:
- Compress images/videos before upload.
- Use background uploading with WorkManager + Foreground Service for large files.
- Implement retry & resumable uploads when possible.

Optimization:
- Upload thumbnails first for quick display.
- Limit resolution/bitrate for mobile networks.

---

## 9.3 Media – ExoPlayer Streaming & DRM

ExoPlayer:
- Recommended for audio/video playback.
- Supports:
  - DASH, HLS, SmoothStreaming.
  - Adaptive bitrate streaming.
  - Caching & offline playback.

DRM:
- Widevine for content protection.
- Requires license server integration.

High-level flow:
1. Initialize ExoPlayer.
2. Prepare media source (with DRM configuration if needed).
3. Attach player to UI (PlayerView / Compose).
4. Handle lifecycle (pause/resume, release).

**Interview Angles**
- Handling buffering and network changes in streaming.
- Allowing offline playback with DRM-protected content.