# Desarrollo y Compilación

## Abrir y probar en Android Studio

Abre la carpeta raíz del proyecto, sincroniza Gradle, selecciona la variante **debug** y ejecuta **Run** en tu teléfono o emulador. La instalación de desarrollo tiene sufijo `.debug` y puede coexistir con el APK descargado.

El proyecto conserva la base Kotlin y Jetpack Compose de Android Studio: SDK de compilación y destino 37, mínimo 24, Gradle 9.5 y JDK 25. Configura **Gradle JDK** con el JDK de Android Studio. `local.properties` contiene la ubicación local del SDK y no se publica.

```powershell
./gradlew.bat testDebugUnitTest lintDebug assembleDebug
./gradlew.bat connectedDebugAndroidTest
```

La primera orden ejecuta pruebas unitarias, análisis y compilación. La segunda necesita un dispositivo conectado. Consulta [las pruebas y su validación](TESTING.md).

## Generar una versión de producción

```powershell
./scripts/build-release.ps1
```

Genera `releases/AutoPomodoro.apk` firmado y su checksum. Necesita la clave permanente privada: consulta [firma y copias de seguridad](SIGNING.md). Nunca publiques los archivos de `.private/`.

La integración continua comprueba cada push. Las capturas y los informes de las pruebas en emulador se conservan como artefactos de GitHub Actions.

La aplicación de Windows se utilizó únicamente como referencia para el comportamiento, los colores, los tonos y el icono.
