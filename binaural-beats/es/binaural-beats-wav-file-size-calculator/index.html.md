# Tonos binaurales: tamaño del archivo WAV

> ¿Cuánto pesa la exportación WAV de tonos binaurales? Tamaño en MB para 5, 10 y 30 minutos o la sesión completa, a 44,1 kHz, 16 bits y estéreo.

- Web: https://apps.schimpf.es/binaural-beats/es/binaural-beats-wav-file-size-calculator/
- App: Orb: Tonos Binaurales, https://apps.schimpf.es/binaural-beats/es/index.md
## Cómo se calcula el tamaño

Un archivo WAV guarda cada muestra sin comprimir. La app Binaural Beats genera una sesión del generador de tonos binaurales sin conexión como audio de 44,1 kHz, 16 bits y estéreo. Eso da una tasa de datos fija:

- 44 100 muestras por segundo
- 2 canales (izquierdo y derecho)
- 2 bytes por muestra (16 bits)

Así que un segundo ocupa 44 100 × 2 × 2 = 176 400 bytes. El archivo añade una cabecera de 44 bytes. La calculadora muestra los megabytes como bytes divididos entre 1 000 000.

La app también limita la exportación a la duración de la sesión. Si una sesión dura 20 minutos y pides los primeros 30, obtienes 20.

## Ejemplo resuelto

Toma el ajuste Sueño profundo, una sesión de 45 minutos con ruido rosa:

- 45 minutos = 2700 segundos
- 2700 × 176 400 = 476 280 000 bytes
- más 44 bytes de cabecera = 476,28 MB

Para esa sesión puedes exportar los primeros 5, 10 o 30 minutos, o los 45:

| Exportación | Tamaño |
|---|---|
| Primeros 5 minutos | 52,92 MB |
| Primeros 10 minutos | 105,84 MB |
| Primeros 30 minutos | 317,52 MB |
| 45 minutos completos | 476,28 MB |

Una sesión sin límite de tiempo ofrece solo 5, 10 y 30 minutos, porque no hay una duración completa que generar.

## Por qué el tamaño no depende del pulso

Los tonos binaurales, los pulsos monoaurales y los tonos isocrónicos producen el mismo número de muestras. La frecuencia del pulso, el tono portador y el tipo de ruido cambian el sonido y dejan igual el número de bytes. Un archivo de 90 minutos pesa 952,56 MB tanto con un pulso de 2 Hz como de 40 Hz.

## Qué deja fuera la calculadora

- El fundido de entrada y de salida. La app funde los primeros y los últimos 10 segundos (o la mitad de la duración en una exportación muy corta), y quedan dentro de la duración que eliges.
- El sonido en sí. La app genera el ajuste exacto, incluidos los pasos del recorrido que deslizan el pulso de una frecuencia a otra, con los volúmenes de tono y de ruido que hayas fijado.
- Dónde se guarda. La app te pide elegir la carpeta con el selector de archivos del sistema y muestra el progreso mientras genera el archivo.

Las sesiones largas necesitan espacio en el móvil. Una exportación completa de 90 minutos ocupa casi 1 GB.

An interactive calculator is on the web page: https://apps.schimpf.es/binaural-beats/es/binaural-beats-wav-file-size-calculator/
