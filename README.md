# Schetchik

Android-приложение счётчик. Написано на нативном Android (Java/Kotlin), собирается через Gradle.

## Сборка подписанного APK

Ключ `release.keystore` хранится в приватном репозитории `CRISPTIMO/env`. Перед сборкой положите именно этот файл в `android/release.keystore`.

Для сборки под Windows используйте JDK 21 и положите архивы `platform-37.0_r02.zip` и `build-tools_r37_windows.zip` в `sdk-download/`. Запустите из корня проекта в Git Bash:

```bash
bash android/build-apk.sh
```

Готовый `Schetchik.apk` появится в корне проекта. Если инструменты SDK уже распакованы в `sdk-download/tools/`, можно запустить `android/build-apk.ps1` из PowerShell.
