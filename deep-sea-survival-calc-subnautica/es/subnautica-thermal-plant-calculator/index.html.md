# Calculadora de central térmica y biorreactor Subnautica

> Calcula cuántas centrales térmicas, biorreactores o reactores nucleares necesita tu base de Subnautica según la temperatura del agua.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-thermal-plant-calculator/
- App: Deep Dive Calc: Energía base, https://werkalio.com/deep-sea-survival-calc-subnautica/es/index.md
## Cómo se calcula la respuesta

Una central térmica no produce nada a 25 °C o menos, y a 100 °C da su máximo de 1,65 de energía por segundo. Entre las dos temperaturas, la producción sube en línea recta.

`una central térmica = 1,65 × (temperatura − 25) ÷ 75`

Un biorreactor en marcha produce 0,84 y un reactor nuclear en marcha 4,16, a cualquier temperatura. La calculadora suma tus aparatos, divide entre la producción de una unidad y redondea hacia arriba. Las cifras son las mismas para el juego original y para Below Zero.

## Ejemplo resuelto

Tu base tiene un filtro de agua, una sala de escáner escaneando y un cargador de células de energía en agua a 50 °C.

1. Los aparatos gastan 0,85 + 0,50 + 1,25 = 2,60 por segundo.
2. Una central térmica produce 1,65 × (50 − 25) ÷ 75 = 0,55.
3. 2,60 ÷ 0,55 = 4,73, así que necesitas 5 centrales térmicas. Producen 2,75.
4. 2,60 ÷ 0,84 = 3,10, así que en su lugar necesitarías 4 biorreactores. Producen 3,36.
5. Un reactor nuclear produce 4,16 y basta él solo.

## ¿Central térmica o biorreactor?

Por unidad, una central térmica produce más que un biorreactor a partir de unos 64 °C. Por debajo produce más el biorreactor, pero necesita combustible.

| Temperatura del agua | Una central térmica | Centrales para 2,60 por segundo |
|---|---|---|
| 30 °C | 0,11 | 24 |
| 40 °C | 0,33 | 8 |
| 50 °C | 0,55 | 5 |
| 70 °C | 0,99 | 3 |
| 100 °C | 1,65 | 2 |

## Lo que no se tiene en cuenta

Cada respuesta usa un solo tipo de fuente. La calculadora no calcula cuánto dura el combustible del biorreactor o una barra del reactor.

Las cifras son las tablas incluidas en Deep Dive Calc (versión de datos 1). Salen de pruebas de la comunidad y pueden cambiar con las actualizaciones del juego. Esta es una herramienta no oficial hecha para aficionados. No está afiliada a Unknown Worlds Entertainment ni a KRAFTON, ni cuenta con su respaldo.

La aplicación para Android (en inglés) permite combinar fuentes, añadir tus propias cifras y guardar varias bases con nombre. Para combinar fuentes aquí, usa la [calculadora de energía de la base](../subnautica-base-power-calculator/).

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-thermal-plant-calculator/
