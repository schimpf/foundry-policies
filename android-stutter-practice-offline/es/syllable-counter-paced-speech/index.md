# Contador de sílabas para habla pausada y tartamudez

> Cuenta las sílabas de una frase antes de practicar habla pausada. Sílabas y pulsos por frase, contados como los cuenta la app.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/es/syllable-counter-paced-speech/
- App: Ejercicios tartamudez: DAF, https://apps.schimpf.es/android-stutter-practice-offline/es/index.md
## Cómo se cuentan las sílabas

La práctica de habla pausada necesita un pulso por sílaba, así que necesitas el número de sílabas antes de elegir un ritmo. El contador trabaja con palabras en inglés y un conjunto corto de reglas, el mismo que usa la app para sus textos de lectura:

- Cada grupo de vocales (a, e, i, o, u, y) cuenta como una sílaba.
- Una "e" final muda se elimina cuando la palabra tiene más de una sílaba ("like" tiene 1 pulso).
- Las terminaciones como "-le", "-ed" y "-es" se ajustan ("table" tiene 2, "walked" tiene 1, "wanted" tiene 2).
- Toda palabra tiene al menos una sílaba.

Una frase que termina en punto, signo de interrogación o signo de exclamación recibe un pulso extra de pausa. Un texto que acaba sin ese signo no recibe ninguno.

## Ejemplo resuelto

Frase: "Thank you very much for your help."

| Palabra | Sílabas |
|---|---|
| Thank | 1 |
| you | 1 |
| very | 2 |
| much | 1 |
| for | 1 |
| your | 1 |
| help | 1 |

Total: 8 sílabas, más 1 pulso de pausa en el punto, así que 9 pulsos. A 120 SPM cada pulso dura 500 ms, lo que da 4,5 segundos.

## Qué no incluye la calculadora

- Es una regla práctica sin diccionario. Los nombres, números, abreviaturas y palabras de otros idiomas pueden fallar por una.
- Cuenta palabras escritas, así que no sabe cómo dices "every" (2 o 3 sílabas).
- No mide el tiempo. Para eso usa la [calculadora de tiempo de lectura](../paced-speech-reading-time-calculator/) o la [tabla de sílabas por minuto](../syllables-per-minute-chart/).

El modo de habla pausada de la app trae 8 frases de práctica divididas en sílabas a mano, e ilumina una sílaba por pulso de 40 a 200 SPM. El modo de lectura en voz alta cuenta las sílabas de sus 30 textos con las reglas de arriba.

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/es/syllable-counter-paced-speech/
