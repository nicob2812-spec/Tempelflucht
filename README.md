# Tempelflucht (Android)

Endlos-Runner als Android-App. Die App ist eine WebView um `app/src/main/assets/index.html`, Schriften liegen offline unter `assets/fonts/`.

Jeder Push auf `main` baut per GitHub Actions eine signierte APK und veröffentlicht sie als Release.
Signiert wird immer mit `app/tempelflucht.keystore`, damit Updates den Spielstand behalten.
