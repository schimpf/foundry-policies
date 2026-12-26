# Calculadora de horómetro: ¿cuándo toca mantenimiento?

> Escribe dos lecturas de horas de motor o km y el total en el que toca el mantenimiento. Verás el uso medio diario y la fecha prevista.

- Web: https://werkalio.com/equipment-maintenance-manager/es/service-hours-date-calculator/
- App: Mantenimiento de Maquinaria, https://werkalio.com/equipment-maintenance-manager/es/index.md
## Cómo se estima la fecha

La calculadora toma tu uso medio entre dos lecturas y lo proyecta hacia delante.

- Media diaria = (último total − total anterior) ÷ días entre las lecturas
- Falta en el contador = total en el que toca el mantenimiento − último total
- Días hasta el vencimiento = falta en el contador ÷ media diaria, redondeando hacia arriba
- Fecha prevista = hoy + días hasta el vencimiento

Las dos lecturas deberían ser de los últimos 60 días. Los días son naturales, así que los fines de semana y los días en la nave forman parte de la media.

## Ejemplo resuelto

Una miniexcavadora marcaba 1210 horas el 3 de marzo de 2027 y 1255 horas el 2 de abril de 2027. Hoy es 2 de abril y el próximo mantenimiento toca a las 1300 horas.

| Paso | Cuenta | Resultado |
|---|---|---|
| Horas usadas | 1255 − 1210 | 45 h |
| Días entre lecturas | Del 3 de marzo al 2 de abril | 30 días |
| Media diaria | 45 ÷ 30 | 1,5 h |
| Horas que faltan | 1300 − 1255 | 45 h |
| Días hasta el vencimiento | 45 ÷ 1,5 | 30 días |
| Fecha prevista | 2 de abril + 30 días | 2 de mayo de 2027 |

## Cuándo no hay estimación

Ves las horas que faltan, pero ninguna fecha, si las dos lecturas son del mismo día, si el contador no se ha movido o si la lectura anterior tiene más de 60 días. Que la última cifra sea más baja suele significar que el contador volvió a cero o se cambió. Escribe totales acumulados que sigan contando después del cambio.

La estimación se mueve cuando cambia el trabajo. Un cortacésped que funciona a diario en mayo y está parado en enero necesita lecturas nuevas al empezar la temporada.

## Lo que la calculadora no incluye

Mira un solo límite de contador. Una tarea que además tiene límite de fecha, como un cambio de aceite cada 100 horas o una vez al año, puede vencer antes de la fecha que aparece aquí.

La app Mantenimiento de Maquinaria guarda cada lectura con su fecha, con una foto del contador si quieres. Calcula la media con la primera y la última lectura de los últimos 60 días, comprueba juntos los límites de fecha y de contador y puede avisarte un número fijo de días antes de la fecha prevista.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/es/service-hours-date-calculator/
