# Bloques de tiempo repetidos: calcula veces y horas

> Cuenta cuántas veces se repite un bloque de tiempo entre dos fechas y cuántas horas ocupa, cada día, de lunes a viernes o en días elegidos.

- Web: https://apps.schimpf.es/time-blocking/es/repeating-time-block-hours-calculator/
- App: Time Blocks: Bloques de tiempo, https://apps.schimpf.es/time-blocking/es/index.md
## Cómo se calcula la respuesta

Un bloque que se repite en el planificador Time Blocking tiene un conjunto de días de la semana, un primer día y un último día opcional. Una fecha recibe el bloque cuando se cumplen las tres reglas:

- La fecha no es anterior al primer día.
- La fecha no es posterior al último día.
- El día de la semana de la fecha es uno de los elegidos.

La calculadora recorre cada fecha desde el primer hasta el último día y cuenta las que cumplen. El tiempo total es ese número por la duración del bloque. La media semanal es el total dividido entre el número de días, por 7.

La app ofrece Daily (los siete días), Weekdays (de lunes a viernes) y Custom weekdays. Marca aquí las mismas casillas para que coincidan.

## Ejemplo resuelto

Un bloque de correo de 45 minutos se repite de lunes a viernes del 1 de diciembre de 2026 al 31 de diciembre de 2026. Diciembre tiene 31 días y el 1 de diciembre es martes.

| Semana | Días laborables en el rango | Veces |
|---|---|---|
| 1 a 4 dic. | Mar a vie | 4 |
| 7 a 11 dic. | Lun a vie | 5 |
| 14 a 18 dic. | Lun a vie | 5 |
| 21 a 25 dic. | Lun a vie | 5 |
| 28 a 31 dic. | Lun a jue | 4 |

Son 23 veces. 23 x 45 minutos son 1035 minutos, es decir, 17 h 15 min. Repartido en 31 días, la media es de 234 minutos (3 h 54 min) por semana.

El resultado dice: "Este bloque se repite 23 veces y ocupa 17 h 15 min en 31 días."

## Lo que la calculadora no hace

- Festivos y días libres. La calculadora cuenta todas las fechas que coinciden, también el 8 y el 25 de diciembre. En la app saltas un día borrando una sola repetición, y el resto de la serie sigue.
- Repeticiones cambiadas. Cuando editas, mueves o cambias de tamaño una repetición en la app, pasa a ser un bloque único y sale de la serie.
- Series sin final. La app permite una serie sin fecha de fin. Aquí necesitas un último día, como mucho 10 años después del primero.
- El plan en sí. La app muestra cada repetición en la línea de tiempo de 24 horas junto a tus otros bloques, en uno de 12 colores, y suma el total del día en la lista de días.
- Plantillas. Puedes guardar un bloque con nombre, duración y color como plantilla y añadirlo a cualquier día sin escribirlo de nuevo.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/es/repeating-time-block-hours-calculator/
