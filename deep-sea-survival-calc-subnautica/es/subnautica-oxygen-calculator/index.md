# Calculadora de oxígeno e inmersiones para Subnautica

> Calcula cuánto dura tu oxígeno según la botella y la profundidad, y si la inmersión te permite volver. Para Subnautica y Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-oxygen-calculator/
- App: Deep Dive Calc: Energía base, https://werkalio.com/deep-sea-survival-calc-subnautica/es/index.md
Tu aire tiene que alcanzar para bajar, para el tiempo que pasas abajo y para volver. Introduce cada parte de la inmersión como un tramo con profundidad y tiempo, y la calculadora muestra el aire que queda tras cada tramo.

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-oxygen-calculator/

Las cifras de esta página son las tablas incluidas en Deep Dive Calc (versión de datos 1). Salen de pruebas de la comunidad y pueden cambiar con las actualizaciones del juego. Esta es una herramienta no oficial hecha para aficionados. No está afiliada a Unknown Worlds Entertainment ni a KRAFTON, ni cuenta con su respaldo.

## Aire según la botella de O2

Sin botella tienes 45 segundos de aire. La botella suma a esa cifra. La aplicación usa las mismas cifras para el juego original y para Below Zero.

| Botella | Lo que añade la botella | Aire total |
|---|---|---|
| Sin botella | 0 s | 0:45 |
| Botella de O2 estándar | 30 s | 1:15 |
| Botella de O2 de alta capacidad | 90 s | 2:15 |
| Botella ligera de alta capacidad | 90 s | 2:15 |
| Botella de ultra alta capacidad | 180 s | 3:45 |

Estos totales son segundos en aguas poco profundas. Más abajo gastas más de uno por segundo.

## Consumo de aire según la profundidad

| Profundidad | Aire gastado por segundo |
|---|---|
| 0 a 100 m | 1,0 |
| 150 m | 1,25 |
| 200 m | 1,5 |
| 300 m | 1,75 |
| 400 m o más | 2,0 |

Entre 100 y 400 m la calculadora traza una línea recta entre los puntos vecinos. Con el reciclador de aire activado, el consumo se queda en 1,0 a cualquier profundidad.

## Cuánto dura una botella llena

Divide el aire total entre el consumo a tu profundidad. Estos tiempos son sin reciclador de aire y sin reserva, en minutos y segundos.

| Botella | Hasta 100 m | 200 m | 300 m | 400 m |
|---|---|---|---|---|
| Sin botella | 0:45 | 0:30 | 0:26 | 0:23 |
| Estándar | 1:15 | 0:50 | 0:43 | 0:38 |
| Alta capacidad | 2:15 | 1:30 | 1:17 | 1:08 |
| Ultra alta capacidad | 3:45 | 2:30 | 2:09 | 1:53 |

La botella ligera de alta capacidad tiene los mismos tiempos que la de alta capacidad.

## Ejemplo resuelto: una inmersión a 250 m

Llevas la botella de ultra alta capacidad, guardas 10 segundos de reserva y no tienes reciclador de aire. Nadas 30 segundos a 50 m y 40 segundos a 150 m, pasas 40 segundos a 250 m y después vuelves a nadar los dos primeros tramos al subir.

| Tramo | Profundidad | Tiempo | Aire gastado | Aire restante |
|---|---|---|---|---|
| Ida 1 | 50 m | 30 s | 30 | 3:15 |
| Ida 2 | 150 m | 40 s | 50 | 2:25 |
| Ida 3 | 250 m | 40 s | 65 | 1:20 |
| Vuelta 1 | 150 m | 40 s | 50 | 0:30 |
| Vuelta 2 | 50 m | 30 s | 30 | 0:00 |

El resultado es «No es segura: gastas tu reserva». Llegas al final sin nada. Con el reciclador de aire activado, la misma inmersión termina con 0:45 y es segura.

## Cómo introducir la vuelta

Marca un tramo para volver a nadarlo en el regreso, en orden inverso. Deja sin marcar el tramo de tu destino para que su tiempo cuente una sola vez. Si subes por un camino distinto del de bajada, añádelo como tramos sin marcar después del destino, en el orden en que los nadas. La calculadora solo cuenta los tramos que introduces, así que una inmersión sin tramos de vuelta no dice nada sobre el regreso.

El resultado puede ser uno de estos tres:

- Segura: el aire no se acaba y al final queda al menos tu reserva.
- Reserva: el aire no se acaba, pero queda menos que tu reserva.
- Sin aire: al menos un tramo termina por debajo de cero.

La calculadora no cuenta las recargas de aire por el camino, por ejemplo en un vehículo o una base. Planifica las partes entre dos recargas como inmersiones separadas.

## Planifica inmersiones en el móvil

Deep Dive Calc es una aplicación para Android con el mismo cálculo para hasta 20 tramos. Puedes guardar inmersiones, abrirlas más tarde y cambiar entre el juego original y Below Zero. Funciona sin conexión, y la aplicación está en inglés.

Si estás construyendo un sitio para recargar bajo el agua, [revisa su energía con la calculadora de energía de la base](../subnautica-base-power-calculator/).
