# Repetición espaciada FSRS explicada con un ejemplo

> Cómo programa FSRS los repasos: la fórmula de recuerdo, los intervalos de Otra vez, Difícil, Bien y Fácil, y un ejemplo resuelto con números.

- Web: https://apps.schimpf.es/memory-palace-builder/es/fsrs-spaced-repetition-explained/
- App: Palacio de la Memoria: Loci, https://apps.schimpf.es/memory-palace-builder/es/index.md
FSRS es un algoritmo de repetición espaciada. Calcula qué probabilidad tienes de recordar una tarjeta y programa el siguiente repaso para cuando esa probabilidad baja hasta un objetivo. Lo desarrolla el proyecto open-spaced-repetition. El modelo lo describen Ye, Su y Cao en "A Stochastic Shortest Path Algorithm for Optimizing Spaced Repetition Scheduling" (KDD 2022), y la versión que se usa aquí, FSRS-5, está documentada en la página wiki "The Algorithm" del proyecto.

Memory Palace Builder usa FSRS-5 con los pesos por defecto, un objetivo del 90 % y una tarjeta por estación. Esta página muestra los números que usa.

## Los tres valores que sigue FSRS

| Valor | Significado | Rango |
|---|---|---|
| Estabilidad (S) | Días hasta que la probabilidad de recuerdo baja al 90 % | al menos 0,01 |
| Dificultad (D) | Lo difícil que es la estación para ti | de 1 a 10 |
| Recuperabilidad (R) | Probabilidad de que la recuerdes ahora mismo | de 0 a 1 |

## La curva del olvido

La recuperabilidad tras t días con estabilidad S es:

R(t, S) = (1 + 19/81 × t / S) ^ -0,5

Cuando t es igual a S, R vale 0,9. Así se define la estabilidad: S es el número de días que tarda R en bajar del 100 % al 90 %.

El siguiente intervalo es el número de días en que R llega a la retención objetivo. Con un objetivo de 0,9, el intervalo es igual a S, redondeado a días enteros, con un mínimo de 1 día y un máximo de 36.500.

## Primer repaso de una estación nueva

Con la primera valoración, la app fija la estabilidad según el botón. Los cuatro primeros pesos dan los valores iniciales.

| Botón | Estabilidad inicial | Próximo repaso |
|---|---|---|
| Otra vez | 0,40 días | 10 minutos, en el mismo recorrido |
| Difícil | 1,18 días | 1 día |
| Bien | 3,17 días | 3 días |
| Fácil | 15,69 días | 16 días |

Otra vez devuelve la estación tras 10 minutos fijos e ignora los 0,40 días como intervalo. Difícil, Bien y Fácil dan siempre tres cifras de días distintas en ese orden, así que cada botón muestra un intervalo propio.

La dificultad inicial es D0 = 7,1949 − e^(0,5345 × (valoración − 1)) + 1, con la valoración de 1 (Otra vez) a 4 (Fácil). Bien da D = 5,28.

## Ejemplo resuelto: una estación valorada dos veces con Bien

Colocas "Nervio craneal III: oculomotor" en el perchero y la valoras con Bien el día 0.

1. **Día 0, Bien.** S = 3,173, D = 5,28. Próximo repaso en 3 días.
2. **Día 3, la recuerdas.** El tiempo transcurrido es de 3 días, así que R = (1 + 19/81 × 3 / 3,173) ^ -0,5 = 0,905.
3. **Vuelves a valorar con Bien.** La fórmula de recuerdo es:

   S' = S × (1 + e^1,54575 × (11 − D) × S^-0,1192 × (e^(1,01925 × (1 − R)) − 1))

   Con S = 3,173, D = 5,28 y R = 0,905, la parte interior da cerca de 2,38, así que S' = 3,173 × 3,38 = 10,7.
4. **Próximo repaso en 11 días.**

El intervalo pasó de 3 a 11 días, un factor de 3,4 aproximadamente. Con Difícil el día 3 serían 5 días, y con Fácil serían 26 días.

Un repaso hecho antes de que acabe el intervalo tiene una R más alta y da una ganancia menor. Un repaso tardío que aún recuerdas tiene una R más baja y da una ganancia mayor.

## Qué pasa después de Otra vez

Cuando olvidas una estación que ya estaba en repaso, la estabilidad baja. El valor nuevo es el menor de dos resultados: una fórmula a largo plazo basada en D, S y R, y S dividido entre e^(0,51655 × 0,6621), que es más o menos S dividido entre 1,41. La estación también cuenta un olvido. Si repasas una estación menos de un día después de su último repaso, la app usa una fórmula de estabilidad a corto plazo en lugar de la de recuerdo.

## Qué hace la app con el resultado

- Cada estación tiene su propia fecha de repaso. El aviso diario llega a la hora que elijas y solo si hay estaciones pendientes.
- Una estación cuenta como dominada cuando su estabilidad llega a 21 días. La tarjeta para compartir puede mostrar cuántas estaciones has dominado.
- En un repaso, las estaciones pendientes van primero, en el orden de la ruta. Si no hay ninguna pendiente, recorres la ruta entera.
- Una racha cuenta días seguidos con al menos un repaso. Sigue viva hasta el final del día siguiente a tu último repaso.

## Por qué una tarjeta por estación

Las estaciones de un palacio de la memoria no son igual de difíciles. La primera parada es fácil porque la ves primero, y una estación con una imagen floja es difícil. Si programaras el palacio entero como una sola tarjeta, tendrías que repasar las estaciones fáciles tan a menudo como las difíciles. Por eso la app guarda una tarjeta FSRS para cada marcador.

Para construir las estaciones, mira [crear un palacio de la memoria con fotos](../memory-palace-from-photos/).
