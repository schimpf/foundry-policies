# Calendario de repaso espaciado con FSRS: calculadora

> Mira las fechas de repaso de una tarjeta o estación del palacio de la memoria con FSRS y cuántos repasos hacen falta para dominarla.

- Web: https://apps.schimpf.es/memory-palace-builder/es/spaced-repetition-schedule-calculator/
- App: Palacio de la Memoria: Loci, https://apps.schimpf.es/memory-palace-builder/es/index.md
## Cómo se calcula el resultado

La calculadora sigue una tarjeta nueva con FSRS-5, con los pesos por defecto y una retención objetivo del 90 %. Son los ajustes de Memory Palace Builder. Tú eliges la valoración que das en cada repaso. El día del repaso, la calculadora aplica la valoración, toma la nueva estabilidad y fija el siguiente repaso esos días después, redondeados a días enteros.

Una tarjeta cuenta como dominada cuando su estabilidad llega a 21 días. Es la regla que usa la app para la cifra de estaciones dominadas de su tarjeta para compartir.

"Días de retraso" añade una demora fija a cada repaso. Un repaso tardío encuentra una probabilidad de recuerdo más baja, y el siguiente intervalo crece más. También supone más tiempo con una memoria más débil, así que los repasos tardíos no dan una ventaja real.

## Ejemplo resuelto

Valoras una estación nueva con Bien en cada repaso y nunca repasas tarde.

| Repaso | Día | Estabilidad después | Próximo repaso en |
|---|---|---|---|
| 1 | 0 | 3,17 días | 3 días |
| 2 | 3 | 10,7 días | 11 días |
| 3 | 14 | unos 34,6 días | 35 días |

Tras el repaso 3 la estabilidad supera los 21 días, así que la estación cuenta como dominada el día 14. Tres repasos la llevan de nueva a un intervalo de 35 días.

Si valoras con Difícil en el primer repaso, el primer intervalo es de 1 día. Con Fácil, es de 16 días.

## Lo que la calculadora no incluye

- Supone que recuerdas la tarjeta siempre. En un repaso real, Otra vez devuelve la estación a los 10 minutos y la estabilidad baja.
- Sigue una sola tarjeta. Tu palacio tiene muchas estaciones, cada una con su fecha de repaso. La [calculadora de repasos diarios](../memory-palace-daily-reviews-calculator/) las suma.
- Memory Palace Builder valora cada estación con Otra vez, Difícil, Bien o Fácil, muestra el intervalo antes de que toques y guarda el registro de repasos. Las fórmulas están en [repetición espaciada FSRS explicada](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/es/spaced-repetition-schedule-calculator/
