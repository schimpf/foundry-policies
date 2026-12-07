# Calculadora de intervalos FSRS: repetición espaciada

> Introduce estabilidad, dificultad y días desde el último repaso. Verás el intervalo de repetición espaciada que da cada botón en FSRS.

- Web: https://apps.schimpf.es/memory-palace-builder/es/fsrs-interval-calculator/
- App: Palacio de la Memoria: Loci, https://apps.schimpf.es/memory-palace-builder/es/index.md
## Cómo se calcula el resultado

La calculadora usa FSRS-5 con los pesos por defecto y una retención objetivo del 90 %. Memory Palace Builder trabaja con los mismos ajustes para cada estación. El proyecto open-spaced-repetition documenta el algoritmo en su página wiki "The Algorithm".

Para una tarjeta que ya has repasado, toma tu estabilidad (S, en días), tu dificultad (D, de 1 a 10) y los días desde el último repaso. Con eso calcula la probabilidad de que recuerdes la tarjeta ahora, R = (1 + 19/81 × t / S) ^ -0,5, y una estabilidad nueva para cada valoración. Con un objetivo del 90 %, el siguiente intervalo es la estabilidad nueva redondeada a días enteros, con un mínimo de 1.

Dos reglas mantienen separados los botones: Difícil nunca da más días que Bien, y Bien da siempre al menos un día más que Difícil. Fácil da al menos un día más que Bien. Otra vez no da ningún número de días y devuelve la tarjeta a los 10 minutos.

## Ejemplo resuelto

Una estación tiene S = 3,173 y D = 5,28. La repasaste por última vez hace 3 días, así que R = 0,905.

| Botón | Próximo repaso |
|---|---|
| Otra vez | 10 minutos |
| Difícil | 5 días |
| Bien | 11 días |
| Fácil | 26 días |

Bien convierte 3 días en 11 porque la fórmula de recuerdo multiplica la estabilidad por alrededor de 3,4 cuando R está cerca del 90 % y D está hacia la mitad de la escala.

Si repasas la misma tarjeta a los 20 días en vez de a los 3, R es más baja y la ganancia de estabilidad es mayor con cada valoración.

## Lo que la calculadora no incluye

- La calculadora no guarda tu estabilidad ni tu dificultad. Memory Palace Builder mantiene una tarjeta FSRS por estación y la actualiza tras cada valoración, así que nunca escribes estos valores.
- La app muestra el intervalo en cada uno de los cuatro botones antes de que toques, con las mismas fórmulas.
- Los olvidos, el registro de repasos, el aviso diario y el orden del repaso los gestiona la app. Las fórmulas paso a paso están en [repetición espaciada FSRS explicada](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/es/fsrs-interval-calculator/
