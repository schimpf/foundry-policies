# Cuántas tiradas de tarot hay: calculadora

> Calcula cuántas tiradas de tarot distintas permite una baraja de 78 cartas para 1 carta, tres cartas o cruz celta, con y sin cartas invertidas.

- Web: https://apps.schimpf.es/tarot-spread-journal/es/possible-tarot-spreads-calculator/
- App: Diario de Tarot: Tiradas, https://apps.schimpf.es/tarot-spread-journal/es/index.md
Cada posición de una tirada de tarot recibe una carta, y ninguna carta aparece dos veces. La calculadora cuenta cuántas tiradas distintas permite eso según el número de cartas que saques.

## Cómo se calcula

El orden importa, porque las mismas cartas en otras posiciones cuentan otra historia.

- La primera posición puede llevar cualquiera de las 78 cartas, la segunda cualquiera de las 77 restantes, y así sucesivamente.
- Para N cartas, el número de órdenes de cartas es 78 × 77 × ... × (78 - N + 1).
- Con las cartas invertidas activadas, cada carta tiene además dos direcciones, así que se multiplica por 2^N.
- La probabilidad de que una tirada nueva repita una que ya tienes es de 1 entre el total.

Los números usan aritmética exacta con enteros, así que incluso la tirada de 12 cartas de El año que viene da un resultado preciso.

## Ejemplo

Una tirada de tres cartas con cartas invertidas.

- Órdenes de cartas = 78 × 77 × 76 = 456.456.
- Direcciones = 2 × 2 × 2 = 8.
- Total = 456.456 × 8 = 3.651.648 tiradas distintas.

Sin cartas invertidas el total baja a 456.456.

Una cruz celta tiene 10 posiciones. Sin cartas invertidas permite 78 × 77 × ... × 69 = unas 4,57 × 10^18 tiradas. Con cartas invertidas, el total es de unas 4,68 × 10^21. Si sacaras una cruz celta al día durante un siglo (36.500 lecturas), la probabilidad de que dos de ellas coincidan es demasiado pequeña para importar.

## Tamaño de las tiradas en la app

| Tirada | Cartas |
|--------|--------|
| Una carta, Sí o no | 1 |
| Tres cartas, Pasado-Presente-Futuro | 3 |
| Relación, Herradura | 7 |
| Cruz Celta | 10 |
| El año que viene | 12 |

## Lo que la calculadora deja fuera

El recuento trata todas las tiradas como igual de probables e ignora el significado. Dos tiradas que se diferencian en una sola carta cuentan como distintas, aunque en ambas puedas leer el mismo mensaje.

La app Tarot Spread Journal incluye las 78 cartas Rider-Waite-Smith, saca las cartas sin repetir y guarda cada lectura con la fecha, la tirada, tu pregunta y tus notas. Con Pro, el creador de tiradas propias te deja colocar hasta 12 posiciones en la mesa. En el diario puedes ver qué cartas se repiten en tus lecturas.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/es/possible-tarot-spreads-calculator/
