# OrcaQiDi Q2

Compilación modificada no oficial de **OrcaSlicer 2.6.0-dev** adaptada para la **QIDI Q2**, en español y con el plugin **WarRig** traducido.

## Descarga

El instalador está disponible en la sección **[Releases](../../releases/latest)** de este repositorio:

- `OrcaQiDi_Q2_Setup.exe` (~132 MB) para Windows 10/11 de 64 bits.
- SHA-256: `11210AD82B9D2C7EB6C28A77ED5450D9B8A533FC656B7671FF4F83306CE2DB53`

## Qué incluye

- OrcaSlicer 2.6.0-dev modificado para QIDI Q2:
  - Agente QIDI / Moonraker y conexión con la QIDI Q2.
  - Mejoras del panel Dispositivo: cámara automática, imagen de la QIDI Q2 en reposo, carga/descarga guiada de filamento, sensor de filamento y progreso.
  - Opciones QIDI en el diálogo de impresión (Timelapse, Nivelado automático, Polar Cooler).
  - Luz de cámara y controles de ejes XY/Z/E corregidos; antes de mover sin Home muestra un aviso para hacer Home.
  - Si arranca sin conexión, temperaturas y estado se actualizan en cuanto conecta con la impresora.
  - Ajustes de cámara en una ventana flotante movible (botón Cerrar) desde la vista Cámara: brillo, contraste, saturación, fotogramas (1-15 FPS), rotación, espejo horizontal/vertical y restablecer.
  - Pantalla de inicio con imagen de la QIDI Q2 y el texto "QIDI Q2".
- Lista de impresoras limitada únicamente a **QIDI Q2** (boquillas 0.2 / 0.4 / 0.6 / 0.8 mm).
- Plugin **WarRig v1.8.6** instalado y traducido al español.
- Configuración portable en español (`es_ES`) con la impresora preparada por defecto:
  - IP: `192.168.1.128`
  - Código de acceso: `88888888`
- Instalador en español con accesos directos y desinstalador.

## Instalación

1. Descarga `OrcaQiDi_Q2_Setup.exe` desde Releases.
2. Ejecútalo y sigue el asistente.
3. Se instala por usuario en `%LOCALAPPDATA%\Programs\OrcaQiDi Q2` y crea accesos directos.
4. Si tu QIDI Q2 usa otra IP o código de acceso, cámbialo en OrcaSlicer o en WarRig → Ajustes del plugin.

## Notas

- El paquete no incluye ninguna cuenta ni sesión iniciada de Orca Cloud ni de GitHub. Arranca sin sesión y no lee credenciales guardadas en el equipo.
- El plugin WarRig requiere que la impresora tenga instalado el firmware WarRig; en una impresora sin WarRig el plugin queda bloqueado y OrcaSlicer funciona con normalidad.
- Si se actualiza el plugin WarRig desde GitHub se sustituirá el archivo traducido y se perderá la traducción al español.
- Es una compilación modificada no oficial, sin relación con QIDI o el proyecto OrcaSlicer.

## Licencia

Basado en [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer), distribuido bajo su licencia (incluida en `LICENSE.txt`). El plugin WarRig original pertenece a su autor (RuntimeRangerVS).
