# Palacio de la memoria: repasos diarios con FSRS

> ¿Cuántos repasos al día necesita un palacio de la memoria? Introduce las estaciones nuevas por día y mira la carga en minutos con FSRS.

- Web: https://apps.schimpf.es/memory-palace-builder/es/memory-palace-daily-reviews-calculator/
- App: Palacio de la Memoria: Loci, https://apps.schimpf.es/memory-palace-builder/es/index.md
## Cómo se calcula el resultado

Cada estación de Memory Palace Builder tiene su propia tarjeta FSRS, así que un palacio con 300 estaciones crea 300 fechas de repaso separadas. La calculadora sigue un lote de estaciones con FSRS-5 (pesos por defecto, retención objetivo del 90 %) y repite ese lote por cada día en que añades estaciones. Después suma cuántas estaciones tocan cada día.

Supone que valoras cada estación con la valoración que elijas y que repasas el día que toca. La primera valoración de una estación nueva cuenta como repaso, porque la recorres en el repaso.

La estimación de tiempo son tus segundos por estación multiplicados por el número de repasos.

## Ejemplo resuelto

Añades 10 estaciones cada día. Con Bien en cada repaso, una estación se repasa con una edad de 0, 3 y 14 días, y otra vez 35 días después (mira la [calculadora de calendario de repaso](../spaced-repetition-schedule-calculator/)).

El día 14 de añadir estaciones, estos lotes están pendientes:

| Lote | Edad | Repasos |
|---|---|---|
| Añadido hoy | 0 días | 10 |
| Añadido hace 3 días | 3 días | 10 |
| Añadido hace 14 días | 14 días | 10 |

Son 30 repasos. A 8 segundos por estación, son 4 minutos. El día 13 la cifra es 20, porque todavía ningún lote tiene 14 días de edad.

La carga sigue creciendo varias semanas, porque cada lote vuelve con edades de 3, 14, 49 días y más. Cuando dejas de añadir estaciones, la carga baja.

## Lo que la calculadora no incluye

- Las estaciones que olvidas. Otra vez devuelve la estación a los 10 minutos en el mismo recorrido y acorta su siguiente intervalo, así que los días reales pesan más de lo que muestra la calculadora.
- Los repasos adelantados o tardíos y los días que te saltas.
- Memory Palace Builder muestra la cifra de estaciones pendientes de cada palacio, pone primero las pendientes en el repaso y envía un aviso a la hora que elijas, solo si hay estaciones pendientes. Cómo se fija cada intervalo está en [repetición espaciada FSRS explicada](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/es/memory-palace-daily-reviews-calculator/
