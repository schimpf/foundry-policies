# Cartas invertidas del tarot: probabilidad en tu tirada

> Calcula la probabilidad de sacar cierto número de cartas invertidas en una tirada, de tres cartas a cruz celta, y anótalas en tu diario de tarot.

- Web: https://apps.schimpf.es/tarot-spread-journal/es/reversed-tarot-card-chance-calculator/
- App: Diario de Tarot: Tiradas, https://apps.schimpf.es/tarot-spread-journal/es/index.md
Si lees las cartas invertidas, cada carta de una tirada sale al derecho o al revés. Con una mezcla justa es un cara o cruz para cada carta, y los lanzamientos no dependen unos de otros. La calculadora muestra cuántas cartas invertidas suele tener una tirada de un tamaño dado.

## Cómo se calcula

El número de cartas invertidas sigue una distribución binomial con probabilidad 0,5 por carta.

- N es el número de cartas de la tirada.
- La probabilidad de exactamente r cartas invertidas = C(N, r) / 2^N.
- La probabilidad de al menos k cartas invertidas es la suma de esos valores para r = k hasta N.
- El número esperado de cartas invertidas es N / 2.

C(N, r) es el número de formas de elegir cuáles r de las N posiciones salen invertidas.

## Ejemplo

Haces una cruz celta de 10 cartas y quieres saber cuál es la probabilidad de que 5 o más salgan invertidas.

| Cartas invertidas | Formas | Probabilidad |
|-------------------|--------|--------------|
| 5 | 252 | 24,6 % |
| 6 | 210 | 20,5 % |
| 7 | 120 | 11,7 % |
| 8 | 45 | 4,4 % |
| 9 | 10 | 1,0 % |
| 10 | 1 | 0,1 % |

La suma es 638 de 1024 combinaciones, así que 5 o más cartas invertidas aparecen en el 62,3 % de las cruces celtas. La media es de 5 cartas invertidas. Las 10 al derecho ocurre en 1 tirada de cada 1024.

En una tirada de tres cartas, la probabilidad de ninguna invertida es del 12,5 %, y la de dos o más invertidas es del 50 %.

## Lo que la calculadora deja fuera

La calculadora supone que cada carta tiene la misma probabilidad de salir invertida. Cuando barajas una baraja física, la forma de cortar y girar las cartas cambia esa probabilidad. Si dejas todas las cartas al derecho a propósito, obtienes 0 cartas invertidas cada vez.

La calculadora no te dice qué significa una carta invertida. La app Tarot Spread Journal tiene un significado al derecho y otro al revés para las 78 cartas Rider-Waite-Smith, resumidos de A. E. Waite, The Pictorial Key to the Tarot (1911). Cuando sacas cartas en la app, una casilla activa o desactiva las cartas invertidas, y cada carta se gira con un 50 % de probabilidad si está activada. También puedes tocar una carta para girarla. Cada lectura guardada conserva las cartas, su dirección, tu pregunta y tus notas.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/es/reversed-tarot-card-chance-calculator/
