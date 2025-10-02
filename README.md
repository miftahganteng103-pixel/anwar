# Gemini Android Bot (Kotlin + Compose)

Aplikasi Android sederhana untuk chat dengan Google *Gemini* menggunakan REST API (Retrofit + OkHttp).

## Cara cepat menjalankan
1. Buka project ini di **Android Studio (Giraffe+ / Jellyfish+)**.
2. Buka file `local.properties` (atau buat jika belum ada), tambahkan:
   ```properties
   GEMINI_API_KEY=PASTE_API_KEY_DARI_GOOGLE_AI_STUDIO
   ```
   > Dev only. Untuk produksi, **jangan** hardcode API Key di aplikasi; gunakan backend proxy.
3. Tekan **Run ▶** di Android Studio (device/emulator).

## Ubah Model
- Default pakai `gemini-1.5-flash`. Ganti lewat `app/build.gradle.kts` (BuildConfig `GEMINI_MODEL`).

## Catatan Keamanan
- Menyimpan API key di `local.properties` hanya untuk pengembangan lokal. Untuk rilis publik, **wajib** panggil Gemini melalui server Anda.

## Struktur
- `MainActivity.kt` — UI (Compose) dan form input.
- `ChatViewModel.kt` — state dan pemanggilan API.
- `GeminiApi.kt` — Retrofit interface dan model request/response.

---

## Build APK Cepat (tanpa Android Studio)
Pastikan sudah install **Java 17**.
```bash
./gradlew assembleDebug
# Hasil APK:
ls app/build/outputs/apk/debug/
```

## Build Release APK (signed)
Buat keystore (sekali saja):
```bash
keytool -genkeypair -v -keystore my-release-key.keystore -alias gemini-android-bot       -keyalg RSA -keysize 2048 -validity 10000
```
Export variabel environment saat build:
```bash
export SIGNING_STORE_FILE=$PWD/my-release-key.keystore
export SIGNING_STORE_PASSWORD=YOUR_STORE_PASSWORD
export SIGNING_KEY_ALIAS=gemini-android-bot
export SIGNING_KEY_PASSWORD=YOUR_KEY_PASSWORD

./gradlew assembleRelease
# Hasil: app/build/outputs/apk/release/app-release.apk
```

## GitHub Actions (otomatis build APK)
- Commit & push ke GitHub.
- Workflow `.github/workflows/android-ci.yml` akan build *Debug APK* dan menguploadnya sebagai artifact.
