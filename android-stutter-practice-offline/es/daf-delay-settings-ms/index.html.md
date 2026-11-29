# Retardo DAF en ms para ejercicios de tartamudez

> Feedback auditivo retardado (DAF) en tartamudez: valores típicos en ms, latencia del móvil, fórmula y ejemplo resuelto con calculadora.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/es/daf-delay-settings-ms/
- App: Ejercicios tartamudez: DAF, https://apps.schimpf.es/android-stutter-practice-offline/es/index.md
El feedback auditivo retardado (DAF) te devuelve tu propia voz una fracción de segundo más tarde. En los ejercicios de tartamudez con DAF, el ajuste que eliges es un retardo en milisegundos (ms). En el móvil, la cadena de audio añade un retardo propio, así que el número que ajustas no siempre es el retardo que oyes. Esta página muestra la fórmula y dos ejemplos resueltos. Para el ritmo al hablar, mira la [tabla de sílabas por minuto](../syllables-per-minute-chart/).

## Qué es el DAF en la tartamudez

Hablas al micrófono y la app reproduce tu voz en los auriculares tras un breve retardo. El DAF (feedback auditivo retardado, en inglés delayed auditory feedback) es una técnica de la terapia del habla para la tartamudez. Cuánto ayuda depende de cada persona, y lo mejor es encontrar el ajuste adecuado con un logopeda. Esta página es información general y no es consejo médico.

## Valores típicos de retardo DAF en ms

Stutter Practice permite ajustar el retardo de 25 a 250 ms. Empieza en 75 ms y ofrece cuatro valores rápidos:

| Valor rápido | Retardo |
|---|---|
| 1 | 50 ms |
| 2 | 75 ms (también el valor inicial) |
| 3 | 100 ms |
| 4 | 150 ms |

Cambia el valor en pasos pequeños y quédate con el que te resulte cómodo.

## Por qué el móvil añade retardo

Todo móvil Android tiene un retardo entre el micrófono y los auriculares. Viene del búfer de entrada, del procesamiento y del búfer de salida, y se llama latencia del dispositivo. Si ajustas 100 ms en una app que no la tiene en cuenta, puedes oír 100 ms más la latencia del dispositivo.

Stutter Practice lee la latencia del dispositivo en una breve calibración. Después la afinas de oído, tocando la pantalla al ritmo de unos clics. El valor guardado es:

- Latencia del dispositivo = latencia base medida + ajuste fino
- El ajuste fino es la mediana del retraso de tus últimos toques, entre 0 y 60 ms.

## La fórmula

- Retardo que añade la app = retardo objetivo − latencia del dispositivo
- Nunca baja de cero.
- Si el objetivo es menor que la latencia del dispositivo, oyes solo la latencia del dispositivo y la app muestra un aviso.

## Ejemplos resueltos

Supón que la calibración ha dado una latencia del dispositivo de 40 ms.

1. Quieres 100 ms. La app añade 100 − 40 = 60 ms. Oyes unos 100 ms en total.
2. Quieres 75 ms. La app añade 75 − 40 = 35 ms.
3. Quieres 25 ms. 25 − 40 es negativo, así que la app añade 0 ms. Oyes unos 40 ms, más de lo que pediste. La app te avisa de que tu ajuste está por debajo del retardo del dispositivo.

Ahora una latencia del dispositivo de 70 ms:

| Objetivo | Añadido por la app | Lo que oyes (aprox.) |
|---|---|---|
| 50 ms | 0 ms | 70 ms |
| 75 ms | 5 ms | 75 ms |
| 100 ms | 30 ms | 100 ms |
| 150 ms | 80 ms | 150 ms |

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/es/daf-delay-settings-ms/

## Los auriculares importan

- Usa auriculares con cable o USB. Añaden el menor retardo y lo mantienen estable.
- El Bluetooth añade un retardo extra que cambia de un dispositivo a otro, por eso la app muestra un aviso cuando hay una salida Bluetooth activa.
- El altavoz del móvil también recibe un aviso, porque añade retardo extra.
- La calibración se guarda para la salida que usaste. Si cambias de auriculares, vuelve a calibrar.

## DAF para la tartamudez en la app

Stutter Practice es una app Android para DAF, habla pausada y [ejercicios de inicio suave](../easy-onset-exercises-stuttering/). Funciona sin conexión a internet, no tiene permiso de red y procesa tu voz en directo sin grabarla. Cambias el retardo con un control deslizante, botones de más y menos o valores rápidos, incluso con el DAF en marcha. También puedes combinar el DAF con los textos de lectura en voz alta.
