# Calculadora de energía de la base para Subnautica

> Calcula la energía de tu base en Subnautica y Below Zero con paneles solares, central térmica, biorreactor y reactor nuclear frente al consumo.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-base-power-calculator/
- App: Deep Dive Calc: Energía base, https://werkalio.com/deep-sea-survival-calc-subnautica/es/index.md
Una base tiene energía suficiente cuando sus fuentes producen por segundo al menos la misma energía que gastan sus aparatos. Introduce lo que has construido y la calculadora muestra el excedente o el déficit con todos los aparatos de la lista funcionando a la vez.

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-base-power-calculator/

Las cifras de esta página son las tablas incluidas en Deep Dive Calc (versión de datos 1). Salen de pruebas de la comunidad y pueden cambiar con las actualizaciones del juego. Esta es una herramienta no oficial hecha para aficionados. No está afiliada a Unknown Worlds Entertainment ni a KRAFTON, ni cuenta con su respaldo.

## Energía que produce cada fuente

| Fuente | Producción por unidad, energía por segundo | Depende de |
|---|---|---|
| Panel solar | hasta 0,25 | profundidad y luz del día |
| Central térmica | hasta 1,65 | temperatura del agua |
| Biorreactor | 0,84 | fija |
| Reactor nuclear | 4,16 | fija |

Las cifras del biorreactor y del reactor nuclear son la producción mientras el reactor está en marcha. La calculadora no calcula cuánto dura su combustible o una barra del reactor.

### Paneles solares según la profundidad

La producción solar baja en línea recta desde 0,25 en la superficie hasta cero en una profundidad máxima. Esa profundidad es de 250 m en el juego original y de 200 m en Below Zero.

`producción = 0,25 × (profundidad máxima − profundidad) ÷ profundidad máxima × parte de luz del día`

| Profundidad | Juego original | Below Zero |
|---|---|---|
| 0 m | 0,25 | 0,25 |
| 50 m | 0,20 | 0,19 |
| 100 m | 0,15 | 0,13 |
| 150 m | 0,10 | 0,06 |
| 200 m | 0,05 | 0,00 |
| 250 m | 0,00 | 0,00 |

La tabla es para plena luz del día. Con un 50 % de luz, divide la cifra entre dos.

### Centrales térmicas según la temperatura

Una central térmica no produce nada a 25 °C o menos y llega a su máximo de 1,65 a 100 °C. Entre las dos temperaturas, la producción sube en línea recta.

`producción = 1,65 × (temperatura − 25) ÷ 75`

| Temperatura del agua | Producción |
|---|---|
| 30 °C | 0,11 |
| 40 °C | 0,33 |
| 50 °C | 0,55 |
| 70 °C | 0,99 |
| 100 °C | 1,65 |

## Energía que gastan los aparatos de la base

| Aparato | Consumo, energía por segundo |
|---|---|
| Cargador de células de energía | 1,25 |
| Filtro de agua | 0,85 |
| Cargador de baterías | 0,75 |
| Sala de escáner (escaneando) | 0,50 |
| Piscina lunar (cargando un vehículo) | 0,25 |
| Foco | 0,05 |
| Reflector | 0,05 |

Uno de cada suma 3,70 por segundo. Un solo reactor nuclear (4,16) lo cubre y sobran 0,46.

## Ejemplo resuelto

Tienes una base a 100 m en el juego original con un filtro de agua, una sala de escáner escaneando y un cargador de células de energía. Gastan 0,85 + 0,50 + 1,25 = 2,60 por segundo.

1. Cuatro paneles solares a 100 m con plena luz producen 4 × 0,15 = 0,60.
2. Dos biorreactores producen 2 × 0,84 = 1,68.
3. Juntos suman 2,28, un déficit de 0,32 por segundo.
4. Una central térmica en agua a 50 °C añade 0,55. La base produce ahora 2,83, un excedente de 0,23.

La misma base en Below Zero produce menos con sus paneles (0,50 en total). Le faltan 0,42 sin la central térmica y le sobran 0,13 con ella.

## Cuántos paneles solares para un filtro de agua

El filtro gasta 0,85 por segundo. Con plena luz necesitas 4 paneles en la superficie en cualquiera de los dos juegos. A 100 m necesitas 6 en el juego original y 7 en Below Zero. De noche los paneles solares no aportan nada, así que ten en cuenta la parte de luz del día o añade una fuente que no dependa del sol.

## Tus bases en el móvil

Deep Dive Calc es una aplicación para Android con el mismo cálculo. Puedes guardar varias bases con nombre en cada juego, añadir fuentes y aparatos propios con tus cifras y poner el excedente o el déficit de una base en la pantalla de inicio como widget. Las calculadoras funcionan sin conexión, y la aplicación está en inglés.

Antes de un viaje largo lejos de la base, también puedes [revisar tu aire con la calculadora de oxígeno](../subnautica-oxygen-calculator/).
