# Radio Haimana — Ascultători (Android APK)

Aplicație Android pentru ascultarea **Radio Haimana** prin HTTPS (`https://haimanaradio.go.ro`), cu orgă de lumini FFT reală (28 de moduri) și redare în fundal.

## Ce conține arhiva
- `app/src/main/assets/index.html` — playerul actualizat (`v4`): HTTPS fără `:8000`, Chat mutat pe `/chat`, citire completă din `/api/status` (`audioQuality` + `history` / `recentTracks`), cache-busting și orgă de lumini FFT reală.
- `MainActivity.java` & `RadioBackgroundService.java` — serviciu nativ `mediaPlayback` (Android 14 / API 34) cu notificare persistentă, `WakeLock`, `WifiLock` și bridge `AndroidRadioBridge`.
- `.github/workflows/build-android-apk.yml` — compilare automată `.apk` pe GitHub Actions (JDK 17 + Gradle 8.9 + AGP 8.5.2).
- `server-config/Caddyfile` — copia de referință a configurației Caddy cu `header_down` CORS.

## Cum generezi APK-ul pe GitHub
1. Dezarhivează ZIP-ul într-un folder gol.
2. Încarcă toate fișierele și folderele (inclusiv `.github/workflows/build-android-apk.yml`) în repository-ul tău GitHub.
3. Intră în tab-ul **Actions** → **Build Android APK** → așteaptă bifa verde și descarcă artefactul **Radio-Haimana-Ascultatori-APK**.

## Iconița aplicației
Arhiva include logo-ul oficial **Radio Haimana** integrat ca iconiță de instalare, lansare (inclusiv Adaptive Icon pentru Android 8+ pe fundal `#000000`) și în notificarea persistentă de redare în fundal.
