# Metrónomo para hablar: tabla de sílabas por minuto

> Tabla de habla pausada: sílabas por minuto (SPM) a duración del pulso y de la frase, con ejemplo resuelto y una calculadora.

- Web: https://apps.schimpf.es/android-stutter-practice-offline/es/syllables-per-minute-chart/
- App: Ejercicios tartamudez: DAF, https://apps.schimpf.es/android-stutter-practice-offline/es/index.md
La práctica de habla pausada te pide decir una sílaba en cada pulso de un ritmo constante, como con un metrónomo para hablar. El único número que necesitas es el ritmo, en sílabas por minuto (SPM). Esta página convierte ese ritmo en milisegundos por pulso, sílabas por segundo y el tiempo que tarda una frase. Para el feedback auditivo retardado, mira los [ajustes de retardo DAF](../daf-delay-settings-ms/).

## La fórmula

- Duración del pulso en ms = 60 000 ÷ SPM
- Sílabas por segundo = SPM ÷ 60
- Tiempo de una frase = (sílabas + 1) × duración del pulso, donde el pulso extra es una pausa corta al final de la frase

Así programa el modo de lectura en voz alta de Stutter Practice su texto: cada palabra recibe tantos pulsos como sílabas tiene, y una palabra que cierra una frase añade un pulso más de pausa.

## Tabla de SPM

La app acepta de 40 a 200 SPM. Esta tabla recoge los pasos habituales. La última columna es para una frase de 11 sílabas (11 pulsos más 1 pulso de pausa).

| SPM | Duración del pulso | Sílabas por segundo | Frase de 11 sílabas |
|---|---|---|---|
| 40 | 1500 ms | 0,67 | 18,0 s |
| 60 | 1000 ms | 1,00 | 12,0 s |
| 80 | 750 ms | 1,33 | 9,0 s |
| 100 | 600 ms | 1,67 | 7,2 s |
| 120 | 500 ms | 2,00 | 6,0 s |
| 150 | 400 ms | 2,50 | 4,8 s |
| 200 | 300 ms | 3,33 | 3,6 s |

## Ejemplo resuelto

Toma la frase de práctica en inglés "Good morning, I would like a cup of coffee."

1. Cuenta las sílabas: Good (1), morn-ing (2), I (1), would (1), like (1), a (1), cup (1), of (1), cof-fee (2). Total: 11.
2. Elige un ritmo. La app arranca el metrónomo a 120 SPM y el lector a 110 SPM.
3. A 120 SPM el pulso dura 60 000 ÷ 120 = 500 ms.
4. La frase necesita 11 pulsos más 1 pulso de pausa: 12 × 500 ms = 6000 ms, es decir, 6 segundos.
5. A 110 SPM el pulso dura unos 545 ms, así que la misma frase tarda unos 6,5 segundos.

Si una frase te resulta apresurada, baja el ritmo. Pasar de 120 a 80 SPM añade tres segundos a esta frase.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/android-stutter-practice-offline/es/syllables-per-minute-chart/

## Cómo practicar el habla pausada a un ritmo fijo

1. Empieza despacio, muy por debajo de la velocidad de conversación, para decir cada sílaba con soltura.
2. Di exactamente una sílaba en cada pulso. Cuenta sílabas, no palabras: "coffee" ocupa dos pulsos.
3. Mantén la voz relajada y el primer sonido de cada grupo suave.
4. Sube el ritmo en pasos pequeños y solo cuando el ritmo actual te resulte fácil.
5. Haz sesiones cortas y regulares.

Un logopeda puede decirte qué ritmo te conviene. Esta página es información general y no es consejo médico.

## Palabras por minuto y sílabas por minuto

Muchas tablas usan palabras por minuto. Las palabras tienen longitudes distintas, así que las mismas palabras por minuto pueden significar números de sílabas distintos. La práctica con metrónomo trabaja con sílabas porque cada pulso coincide con una sílaba. La app no convierte entre las dos medidas: cuenta ella misma las sílabas de sus frases de práctica y de sus textos.

## Ejercicios de tartamudez en la app

Stutter Practice es una app Android de habla pausada que funciona sin conexión a internet. Su modo de habla pausada muestra un metrónomo visual de 40 a 200 SPM e ilumina una sílaba de una frase de práctica por pulso, con la siguiente frase debajo. Puedes activar la vibración para sentir cada pulso. El modo de lectura en voz alta resalta cada palabra de 30 textos en inglés al ritmo que elijas. Tu voz se procesa en directo y nunca se graba.
