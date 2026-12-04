# Calculadora de puntuación diaria de dolor

> Cómo un diario de dolor convierte varias puntuaciones del mapa corporal en una puntuación diaria: 0,6 por la máxima más 0,4 por la media.

- Web: https://apps.schimpf.es/body-pain-map-log/es/daily-pain-score-calculator/
- App: Mapa corporal de dolor, https://apps.schimpf.es/body-pain-map-log/es/index.md
Un registro de dolor crónico suele tener varias puntuaciones al día: el cuello rígido por la mañana, una rodilla dolorida a mediodía, la espalda peor por la noche. Para ver semanas en un gráfico o enseñar al médico qué días fueron malos, necesitas un número por día. Esta página explica la fórmula que usa Body Pain Map Log y te deja probarla.

## La fórmula

La puntuación diaria usa cada puntuación de zona que registraste ese día, en todos los registros:

puntuación diaria = redondeo(0,6 × puntuación máxima + 0,4 × puntuación media)

- Puntuación máxima: la mayor puntuación de una zona en el día.
- Puntuación media: la media de todas las puntuaciones de zona del día. Cada puntuación cuenta, así que una zona puntuada en dos registros cuenta dos veces.
- Se redondea al número entero más cercano, y el ,5 sube.
- El resultado queda entre 0 y 10.

La puntuación máxima pesa más porque tu peor momento marca cómo se sintió el día. La media evita que un pico solo oculte que dolían muchas zonas.

## Ejemplo resuelto

Registras dos veces en un día.

| Registro | Zona | Puntuación |
|---|---|---|
| Mañana | Zona lumbar | 6 |
| Mañana | Rodilla derecha | 4 |
| Noche | Zona lumbar | 7 |
| Noche | Cuello | 3 |

1. Todas las puntuaciones: 6, 4, 7, 3.
2. Máxima: 7.
3. Media: (6 + 4 + 7 + 3) ÷ 4 = 5.
4. 0,6 × 7 = 4,2 y 0,4 × 5 = 2,0.
5. 4,2 + 2,0 = 6,2, que se redondea a 6.

Un segundo ejemplo con redondeo: puntuaciones 8 y 2. Máxima 8, media 5. 0,6 × 8 = 4,8 y 0,4 × 5 = 2,0. La suma es 6,8, que se redondea a 7.

Un día con una sola zona puntuada devuelve esa puntuación. Un 5 solo da 0,6 × 5 + 0,4 × 5 = 5.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/body-pain-map-log/es/daily-pain-score-calculator/

## Qué significa la puntuación

La app etiqueta un día con los mismos rangos que una puntuación suelta: 0 es sin dolor, 1 a 3 leve, 4 a 6 moderado, 7 a 8 intenso y 9 a 10 muy intenso. Son etiquetas de la app y no una graduación clínica. La escala numérica de 0 a 10 se describe en Hawker GA et al., "Measures of adult pain", Arthritis Care & Research, 2011, volumen 63, suplemento 11, páginas S240 a S252.

## Cuando el número no encaja

Una fórmula no puede saber que una hora mala arruinó el día, o que una puntuación alta duró poco. En la app puedes fijar tú la puntuación del día. Un día con puntuación fijada aparece marcado como manual, y el gráfico usa tu número en lugar del calculado.

## Adónde va la puntuación

En la app, la puntuación diaria alimenta el gráfico de los últimos 7, 30 o 90 días, el widget de inicio y el informe PDF o CSV para tu médico. Las zonas detrás de cada puntuación están en el mapa de calor y en los registros del informe. Para ver cómo funcionan las 36 zonas y los cuatro tipos de dolor, lee el [mapa corporal de dolor](../body-pain-map-chart/).

## Úsalo en Body Pain Map Log

La app hace este cálculo por ti cada vez que guardas un registro. Sirve como diario de fibromialgia, diario de lupus o diario de esclerosis múltiple, y los datos se quedan en tu móvil.
