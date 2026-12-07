# Calculadora de ping: ¿es bueno mi ping? Resultados en ms

> Pega tus tiempos de ping y obtén el mínimo, la media, el máximo y la pérdida de paquetes. Cada respuesta se valora como buena, regular o mala.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/es/ping-test-results-calculator/
- App: Escáner WiFi y herramientas, https://apps.schimpf.es/wifi-manager-and-test-tool/es/index.md
## Cómo se calcula la respuesta

Pega los tiempos de ida y vuelta de un ping en milisegundos. Escribe una respuesta perdida como x. La calculadora obtiene:

- Respuestas y respuestas perdidas, y la pérdida en porcentaje (perdidas dividido entre enviadas).
- Mínimo, media y máximo de las respuestas que llegaron.
- Una valoración para cada respuesta, con los mismos límites que el gráfico de latencia de la app: menos de 30 ms es bueno, de 30 a menos de 100 ms es regular y desde 100 ms es malo.

La valoración general usa la media. Las respuestas perdidas no cuentan en la media, así que la pérdida importa por separado.

## Ejemplo resuelto

Una tanda de 10 pings: 12, 14, 11, 13, 95, 12, x, 15, 120, 13.

- Enviados 10, respuestas 9, perdidas 1, es decir, una pérdida del 10 %.
- Mínimo 11 ms, máximo 120 ms.
- Media: (12 + 14 + 11 + 13 + 95 + 12 + 15 + 120 + 13) / 9 = 305 / 9 = 33,9 ms.
- Valoraciones: 7 respuestas buenas, 1 regular (95 ms), 1 mala (120 ms).

La media de 33,9 ms es regular, aunque la mayoría de las respuestas fueron rápidas. Dos picos y una pérdida son el resultado que importa, y apuntan a interferencias o a una red saturada.

## Lo que la calculadora no hace

- No envía pings. Lo hace la pantalla Herramientas de la app, que dibuja las respuestas en un gráfico en directo con la línea de la media y una marca roja por cada respuesta perdida.
- No puede decir de dónde viene el retraso. Un ping al router (en muchos routers de operador es 192.168.1.1) muestra el tramo WiFi, un ping a una dirección pública muestra todo el camino, y traceroute muestra cada salto intermedio.
- Los límites de 30 y 100 ms son la guía propia de la app. Una videollamada o un juego en línea pueden necesitar menos, y una página web carga bien con más.
- La intensidad de la señal y los canales saturados suelen explicar los picos. Consulta la tabla de intensidad de señal WiFi y la tabla de canales WiFi.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/es/ping-test-results-calculator/
