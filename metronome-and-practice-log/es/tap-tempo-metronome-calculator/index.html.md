# Metrónomo tap tempo, calcula los BPM tocando

> Marca el pulso de una canción o pega tiempos de toque y obtén los BPM con la misma mediana que el tap tempo de Metrónomo y diario de práctica.

- Web: https://apps.schimpf.es/metronome-and-practice-log/es/tap-tempo-metronome-calculator/
- App: Metrónomo y diario de práctica, https://apps.schimpf.es/metronome-and-practice-log/es/index.md
Un metrónomo con tap tempo convierte tus toques en un tempo. Un solo toque no dice nada, y un toque irregular puede desviar una media simple. Esta calculadora usa el método de la mediana del tap tempo de Metrónomo y diario de práctica.

## Cómo se calcula el resultado

1. Cada toque es un instante en milisegundos.
2. Solo cuentan los últimos 4 toques, así que salen 3 intervalos.
3. Si dos toques están separados por más de 2 segundos, la medición empieza de nuevo.
4. La mediana de los intervalos es la duración típica del pulso. Con un número par de intervalos, es la media de los dos centrales.
5. BPM = 60.000 / mediana del intervalo en ms, redondeado a un número entero.
6. El resultado se mantiene entre 30 y 300 BPM.

La mediana ignora un toque descuidado. Una media simple se movería con él.

## Ejemplo resuelto

Toques en 0, 510, 995, 1500 y 2010 ms.

- Los últimos 4 toques son 510, 995, 1500 y 2010.
- Intervalos: 485, 505 y 510 ms.
- Mediana: 505 ms.
- 60.000 / 505 = 118,8, redondeado a 119 BPM.

El primer toque, en 0 ms, se descarta porque la ventana guarda 4 toques.

## Consejos para marcar el pulso

- Toca en el pulso que cuentas, normalmente la negra.
- Da al menos 4 toques antes de fiarte del número.
- Para durante más de 2 segundos para empezar de cero con otra canción.
- Un toque en el navegador depende de la precisión del dispositivo, así que una lista de tiempos escrita a mano es más exacta.

## Qué deja fuera la calculadora

- La app reproduce el tempo al instante, con sonido de clic, madera o pitido, acentos y compases.
- Cada sesión que tocas se registra por pieza, con el último BPM y el BPM medio ponderado por tiempo.
- La app lleva tu racha de práctica diaria y un gráfico de 7 días del tiempo de práctica.

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/es/tap-tempo-metronome-calculator/
