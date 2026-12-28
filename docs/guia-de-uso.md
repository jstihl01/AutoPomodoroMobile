# Guía de Uso

Un Pomodoro sincronizado con la hora real y un reloj digital. En los tres modos mantiene la pantalla encendida mientras la aplicación está visible. Sin iniciar, pausar ni reajustar temporizadores. Funciona sin conexión, cuentas, publicidad ni telemetría.

## Tres modos

| Modo | Comportamiento | Aspecto |
|---|---|---|
| **25/5** | Trabajo de `:00` a `:25` y de `:30` a `:55`; descanso los cinco minutos restantes de cada media hora. | Verde durante el trabajo; azul en descanso. |
| **50/10** | Trabajo de `:00` a `:50`; descanso los últimos diez minutos de cada hora. | Rojo durante el trabajo; azul en descanso. |
| **Reloj** | Hora local `HH:mm:ss`, en formato de 24 horas. Sin fases ni sonidos. | Cifras blancas grandes monoespaciadas sobre negro plano. |

Los ciclos se calculan a partir de la hora del teléfono: abrir a las 14:17 en 25/5 muestra ocho minutos de trabajo restantes. Al volver de otra aplicación, cambiar de zona horaria o ajustar el reloj del sistema, se sincroniza automáticamente.

La vista principal ocupa la pantalla y se adapta a vertical y horizontal. El menú de la esquina superior derecha permite cambiar de modo, ajustar el volumen entre 0 y 100 %, usar «Probar volumen» y restablecer los ajustes. El volumen inicial y el valor al restablecer son 100 %. Se respetan los niveles que el usuario ya haya guardado. Se recuerdan modo y volumen.

La interfaz sigue el diseño de Windows 2.0: colores planos, botones redondeados, selectores con borde blanco y cifras monoespaciadas de ancho estable. Sólo el icono de marca conserva el degradado; su fondo cubre toda la superficie del launcher.

Previsualizaciones locales de Android Studio:

<p>
  <img src="screenshots/redesign/25-5.png" width="220" alt="Modo 25/5, trabajo sobre verde plano">
  <img src="screenshots/redesign/50-10.png" width="220" alt="Modo 50/10, trabajo sobre rojo plano">
  <img src="screenshots/redesign/clock-portrait.png" width="220" alt="Modo Reloj, hora con segundos sobre negro plano">
  <img src="screenshots/redesign/settings.png" width="220" alt="Ajustes con volumen al 100 %, selector de modo y botones redondeados">
</p>

![Reloj en horizontal](screenshots/redesign/clock.png)

![Icono con distintos recortes de launcher](screenshots/redesign/icon-masks.png)

La señal de los pitidos tiene una amplitud 2,57 veces mayor (+8,2 dB) que en 1.0.0, con margen para evitar recorte. Se reproduce por el canal multimedia, que puedes ajustar con los botones del teléfono. La amplitud no equivale a una medida exacta del volumen percibido en cada altavoz. Consulta el [informe de validación de 1.1.0](VALIDATION-2026-11-05.md).

Al comenzar el descanso suena un tono; al volver al trabajo suenan tres tonos. El nivel depende también del volumen y de la configuración de sonido del dispositivo. No se modifica el volumen general del móvil.

## Pantalla encendida

Mientras AutoPomodoro está visible, evita el apagado por inactividad en cualquiera de sus modos. Respeta el brillo del sistema. Para usarlo como reloj, selecciona **Reloj** y coloca el móvil en la orientación que prefieras.

Al pulsar Inicio, cambiar de aplicación o bloquear el móvil, deja de actualizarse y de emitir sonidos. Al regresar recupera la hora y fase actuales, sin reproducir avisos atrasados. No utiliza servicios, alarmas ni notificaciones en segundo plano y respeta el bloqueo manual.
