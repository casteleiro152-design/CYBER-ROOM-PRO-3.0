# CYBER ROOM PRO v3.0 (Windows x64)

## Qué incluye esta versión v3.0
- **Cyber Room Pro Measure.exe (v3.0):**
  - Nueva interfaz **Cyber** (fondo obsidiana oscuro, azul primario y morado neón, botones tipo cápsula).
  - **Mapa cuadrado 1:1 protagonista** con referencia visual de triángulo equilátero de **1.10 m** (solo guía visual, no altera las mediciones ni el archivo `.cybercal`).
  - **Micrófono tipo lápiz** delgado que señala el punto sin tapar los números.
  - **Rastreador estabilizado** (filtro de mediana de 3 muestras + rechazo de rebotes + suavizado firme + coordenadas redondeadas sin decimales largos).
  - **`AUTO-MEDIR` reparado** (1.2 segundos reales con anillo de progreso visual alrededor del punto).
  - **Control `VOLUMEN CLIC`** ajustable en tiempo real.
  - Panel izquierdo compacto con selector de audio con scroll, controles de medición, medidor LED y vista previa L/R.
- **Cyber Room Pro.vst3:** Misma base estable y probada en REAPER x64 sin cambios en el DSP.

## Cómo compilar en GitHub Actions (repositorio nuevo v3.0)
1. Extrae **`CYBER_ROOM_PRO_v3.0.zip`**.
2. Crea un repositorio nuevo en GitHub (por ejemplo: `cyber-room-pro-v3.0`).
3. Sube todo el contenido que está dentro de la carpeta `CYBER_ROOM_PRO_v3.0/` (activa **Elementos ocultos** en Windows para que suba también `.github`).
4. Si GitHub te pide crear el workflow a mano, avísame y te paso solo el nombre del `.yml` y el código para pegar.
5. En la pestaña **Actions**, espera el check verde y descarga el artifact **`CyberRoomPro-v3.0-Windows-x64`**.

## Instalación en Windows / REAPER
- Copia `Cyber Room Pro.vst3` a `C:\Program Files\Common Files\VST3\` y re-escanea en REAPER (o sigue usando tu VST3 original, son 100% compatibles con `.cybercal`).
- Abre `Cyber Room Pro Measure.exe` con REAPER cerrado.
