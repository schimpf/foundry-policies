# Agitar el móvil o caminar: calculadora de misión

> Compara cuánto tardan la misión de agitar el móvil y la de pasos en apagar una alarma para dormilones. Introduce tu cantidad y tu ritmo.

- Web: https://apps.schimpf.es/alarm-clock/es/shake-or-steps-wake-up-mission-calculator/
- App: Alarma para dormilones, https://apps.schimpf.es/alarm-clock/es/index.md
Una misión para despertar mantiene la alarma sonando hasta que te has movido. Agitar el móvil y caminar te despiertan los dos, pero tardan distinto. La calculadora los compara con tus cantidades y tu ritmo.

## Cómo se calcula el resultado

- Tiempo de agitar = sacudidas ÷ sacudidas por segundo.
- Tiempo de pasos = pasos ÷ pasos por segundo.

Alarm Clock acepta de 10 a 200 sacudidas (por defecto 30) y de 10 a 500 pasos (por defecto 40). El conteo tiene límites que frenan tu velocidad:

- Una sacudida cuenta cuando el móvil llega a 2 g (el doble de la gravedad) y han pasado al menos 250 ms desde la anterior. El máximo es de 4 sacudidas por segundo, y los movimientos suaves no cuentan.
- Los pasos vienen del sensor de pasos. Si el móvil no tiene uno, la app detecta los pasos con el acelerómetro, también como máximo uno cada 250 ms. En Android 10 y posterior, el sensor de pasos necesita el permiso de reconocimiento de actividad.

## Ejemplo resuelto

30 sacudidas a 2 por segundo y 40 pasos a 1,8 por segundo:

1. Tiempo de agitar = 30 ÷ 2 = 15 s.
2. Tiempo de pasos = 40 ÷ 1,8 = 22 s.

Agitar dura 7 segundos menos. Con 100 pasos al mismo ritmo caminas 56 segundos, lo que te lleva al otro lado de la habitación.

## Lo que la calculadora no incluye

- Tu ritmo real por la mañana. Mide tu tiempo cuando aún estés aturdido e introduce ese valor.
- Los pasos del sensor se cuentan desde tu primera lectura, así que los pasos dados antes de la misión no cuentan.
- La misión no se puede saltar. Si sales de la app o se apaga la pantalla, la alarma vuelve a sonar al cabo de 1 minuto.
- Alarm Clock también ofrece problemas de matemáticas y escanear un código QR o de barras. Un código QR en el espejo del baño te obliga a salir del dormitorio, algo que ninguna cantidad de sacudidas consigue.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/es/shake-or-steps-wake-up-mission-calculator/
