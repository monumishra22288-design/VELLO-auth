# VELLO AUTH starter project

This is a working, mobile-first authenticator web app intended to be wrapped in an Android WebView.

## Included
- TOTP six-digit codes (RFC 6238, HMAC-SHA1, 30-second period)
- Manual Base32 secret entry and `otpauth://` URI import
- Encrypted local vault (AES-GCM; key derived with PBKDF2)
- Search, copy, delete, encrypted local storage
- JSON backup export (contains secrets; keep it private)
- Red/orange dark visual theme

## Important limitations
- This is the web app source, not a signed APK.
- QR camera scanning, cloud sync, biometric unlock, and backup encryption are not included yet.
- The first vault password is important. If it is forgotten, the locally encrypted vault cannot be opened.
- Do not use this as your only authenticator until you have tested it carefully and retained recovery codes / another secure backup.
- Use HTTPS or an Android WebView with JavaScript and DOM storage enabled. For an Android wrapper, keep the app offline-capable and do not expose secrets to remote scripts.

Open `index.html` in a modern browser to test the app. To make an APK, place it in a native Android WebView wrapper and build/sign with Android Studio or an Android APK builder.
