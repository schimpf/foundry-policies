# Mover un bloque de tiempo: calculadora del ajuste a 15 min

> Introduce el inicio, la duración y la distancia de arrastre de un bloque y mira dónde queda tras el ajuste a 15 minutos en el planificador.

- Web: https://apps.schimpf.es/time-blocking/es/drag-and-drop-planner-snap-calculator/
- App: Time Blocks: Bloques de tiempo, https://apps.schimpf.es/time-blocking/es/index.md
## Cómo se calcula la respuesta

El planificador ajusta cada arrastre a pasos de 15 minutos. El tiempo se cuenta en minutos desde la medianoche, y un día tiene 1440 minutos.

**Mover un bloque.** El nuevo inicio es el inicio anterior más la distancia de arrastre, redondeado al múltiplo de 15 más cercano. Las mitades se redondean hacia arriba. Después el inicio se limita entre 0 y 1440 menos la duración del bloque, para que el bloque no salga del día. La duración no cambia.

**Arrastrar el borde inferior.** El nuevo fin es el fin anterior más la distancia de arrastre, redondeado al múltiplo de 15 más cercano. El inicio se mantiene. La nueva duración es el fin menos el inicio. Se limita a un mínimo de 15 minutos y a los minutos que quedan hasta la medianoche.

## Ejemplo resuelto

Un bloque va de 13:00 a 14:30 (90 minutos). Lo mantienes pulsado y lo arrastras 37 minutos más tarde.

| Paso | Minutos desde la medianoche | Hora |
|---|---|---|
| Inicio anterior | 780 | 13:00 |
| Inicio más arrastre | 817 | 13:37 |
| 817 / 15 | 54,47 pasos | |
| Redondeado a 54 pasos | 810 | 13:30 |

El bloque queda de 13:30 a 15:00. Un arrastre de 37 minutos lo movió 30 minutos, porque 54,47 se redondea a 54. Un arrastre de 38 minutos da 54,53 pasos, que se redondea a 55 y queda a las 13:45.

Cambia el gesto a "Arrastrar el borde inferior" con los mismos números. El fin anterior es 14:30, más 37 minutos son las 15:07, que se redondea a las 15:00. El bloque ahora dura 2 h y acaba a las 15:00.

## Dónde pone un toque un bloque nuevo

Un toque en un hueco vacío sigue otra regla. El inicio se ajusta a la media hora anterior y el bloque dura 1 hora. Un toque a las 14:40 crea un bloque de 14:30 a 15:30. La calculadora no cubre los toques.

## Lo que la calculadora no hace

- Otros bloques. En la app los bloques que se solapan se dibujan uno al lado del otro, y nada te impide soltar uno sobre otro.
- La vista semanal. En una tablet o un plegable abierto también puedes arrastrar un bloque a otro día.
- La sensación del arrastre. La app redondea mientras mueves el dedo, y ves cómo el bloque salta de paso en paso en la línea de tiempo de 24 horas.
- Los bloques que se repiten. Al mover una repetición, la app pregunta si el cambio afecta a esa repetición o a todas.

An interactive calculator is on the web page: https://apps.schimpf.es/time-blocking/es/drag-and-drop-planner-snap-calculator/
