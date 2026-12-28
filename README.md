# AutoPomodoroMobile

<p align="center">
  <img src="assets/logo-redondo.png" width="220" alt="Logo de AutoPomodoroMobile">
</p>

<p align="center">
  <a href="https://github.com/jstihl01/AutoPomodoro_Mobile/releases/latest/download/AutoPomodoro.apk">
    <img src="assets/descargar.svg" width="220" alt="Descargar">
  </a>
</p>

Temporizador Pomodoro para Android que sincroniza los periodos de trabajo y descanso con la hora local. Ofrece ciclos de 25/5 y 50/10 minutos y un modo reloj. En los tres modos mantiene la pantalla encendida mientras la aplicación está visible.

## Instalación

1. Descarga el APK desde el botón superior en un dispositivo con Android 7.0 o posterior.
2. Abre el archivo y permite la instalación desde esa fuente si Android lo solicita.
3. Abre la aplicación: empieza en modo 25/5 y puedes cambiarlo desde Ajustes.

El APK es universal para ARM y x86, de 32 y 64 bits. Las actualizaciones conservan los ajustes. Puedes verificar la descarga con el [archivo SHA-256](https://github.com/jstihl01/AutoPomodoro_Mobile/releases/latest/download/AutoPomodoro.apk.sha256) y consultar [todas las versiones y sus notas](https://github.com/jstihl01/AutoPomodoro_Mobile/releases).

## Uso

Elige entre los ciclos **25/5** o **50/10**, o selecciona **Reloj** para mostrar la hora. La aplicación se sincroniza automáticamente con el reloj del teléfono y emite avisos al cambiar de fase mientras está visible.

[Guía de Uso](docs/guia-de-uso.md)

## Desarrollo y Pruebas

AutoPomodoroMobile está desarrollado en **Kotlin con Jetpack Compose**. Incluye pruebas unitarias, de interfaz y del ciclo de vida de la aplicación.

[Guía de Desarrollo y Compilación](docs/desarrollo-y-compilacion.md) · [Pruebas y Validación](docs/TESTING.md)

## Privacidad y Datos

La aplicación funciona sin conexión, cuentas, publicidad ni telemetría. Guarda el modo y el volumen en el dispositivo y no utiliza servicios, alarmas ni notificaciones en segundo plano.
