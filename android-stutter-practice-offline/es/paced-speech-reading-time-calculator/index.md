# Habla pausada: tiempo de lectura según sílabas por minuto

> ¿Cuánto tarda un texto en habla pausada? Pega el texto, elige las sílabas por minuto y obtén el tiempo con las reglas de pulso de la app.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/es/paced-speech-reading-time-calculator/
- App: Ejercicios tartamudez: DAF, https://apps.schimpf.es/android-stutter-practice-offline/es/index.md
## Cómo se calcula el tiempo

En el habla pausada va una sílaba en cada pulso de un metrónomo. La calculadora divide tu texto en palabras, cuenta las sílabas de cada una y añade un pulso de pausa después de cada frase que termina en punto, signo de interrogación o signo de exclamación. Es la misma regla con la que el modo de lectura en voz alta de Stutter Practice programa sus textos.

- Duración del pulso en ms = 60 000 ÷ SPM
- Pulsos = sílabas + número de finales de frase
- Tiempo = pulsos × duración del pulso

El ritmo puede ir de 40 a 200 sílabas por minuto, igual que en la app. Las sílabas se cuentan con reglas sencillas para el inglés, así que una palabra poco común puede fallar por una. La calculadora espera texto en inglés, porque los textos de la app están en inglés.

## Ejemplo resuelto

Texto: "Good morning, I would like a cup of coffee. Could you tell me the way to the station?"

1. La primera frase tiene 11 sílabas y la segunda 10. En total son 21 sílabas.
2. Las dos frases terminan con un signo, así que hay 2 pulsos de pausa. En total son 23 pulsos.
3. A 110 SPM (el ritmo inicial del lector) un pulso dura 60 000 ÷ 110 = 545 ms.
4. 23 × 545 ms = 12,5 segundos.
5. A 80 SPM el pulso dura 750 ms y el mismo texto tarda 17,3 segundos.

## Qué no incluye la calculadora

- Las pausas que añades tú, para respirar o para un inicio suave en una palabra difícil.
- Números, abreviaturas y nombres que la regla de sílabas cuenta mal.
- Los descansos entre sesiones o entre textos.

El modo de lectura en voz alta de la app resalta cada palabra de 30 textos en inglés al ritmo que elijas, y puedes combinarlo con el feedback auditivo retardado. Para una tabla de duraciones del pulso, mira la [tabla de sílabas por minuto](../syllables-per-minute-chart/). Para ajustar el retardo del DAF, mira los [ajustes de retardo DAF](../daf-delay-settings-ms/).

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/es/paced-speech-reading-time-calculator/
