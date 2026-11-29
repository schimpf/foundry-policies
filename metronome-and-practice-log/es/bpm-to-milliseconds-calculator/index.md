# Calculadora de BPM a milisegundos para metrónomo

> Convierte BPM a milisegundos por pulso con una fórmula, una calculadora y una tabla de duración de figuras. Útil para tu registro de práctica.

- Web: https://apps.schimpf.es/metronome-and-practice-log/es/bpm-to-milliseconds-calculator/
- App: Metrónomo y diario de práctica, https://apps.schimpf.es/metronome-and-practice-log/es/index.md
Los tiempos de delay, las pistas de clic y los efectos sincronizados con el tempo suelen pedir milisegundos, mientras que la música se escribe en pulsaciones por minuto (BPM). La conversión es una división.

## La fórmula

Un minuto tiene 60.000 milisegundos. Si un tempo tiene cierto número de pulsos en ese minuto, divide:

**milisegundos por pulso = 60.000 / BPM**

Para ir en sentido contrario:

**BPM = 60.000 / milisegundos por pulso**

## Calculadora

An interactive calculator is on the web page: https://apps.schimpf.es/metronome-and-practice-log/es/bpm-to-milliseconds-calculator/

## Ejemplo resuelto

Practicas a 90 BPM y quieres saber el tiempo entre clics.

1. Escribe la fórmula: 60.000 / 90.
2. Divide: 666,67.
3. El intervalo entre pulsos es de unos 667 ms.

Compruébalo: 90 pulsos de 666,67 ms son 60.000 ms, es decir, un minuto.

## Tempos habituales

| BPM | ms por pulso |
|---|---|
| 40 | 1500 |
| 60 | 1000 |
| 72 | 833,3 |
| 80 | 750 |
| 100 | 600 |
| 120 | 500 |
| 144 | 416,7 |
| 180 | 333,3 |
| 240 | 250 |
| 300 | 200 |

```
 60 BPM |##########  1000 ms
120 BPM |#####       500 ms
240 BPM |###         250 ms
```

Al duplicar los BPM, el intervalo se reduce a la mitad.

## Duración de las figuras a un tempo dado

El número de BPM cuenta un tipo de pulso, normalmente la negra. Las demás figuras son fracciones de ella. A 100 BPM, con la negra como pulso (600 ms):

| Figura | Parte de una negra | Duración a 100 BPM |
|---|---|---|
| Redonda | 4 | 2400 ms |
| Blanca | 2 | 1200 ms |
| Negra | 1 | 600 ms |
| Corchea | 1/2 | 300 ms |
| Tresillo de corchea | 1/3 | 200 ms |
| Semicorchea | 1/4 | 150 ms |

Para obtener cualquiera de ellas, calcula la negra con la fórmula y multiplica por su parte. Una figura con puntillo dura 1,5 veces su valor normal. Una negra con puntillo a 100 BPM dura 600 x 1,5 = 900 ms.

## Qué cuenta como pulso

El pulso no siempre es una negra. En 6/8, una partitura puede marcar la negra con puntillo como pulso, lo que da dos pulsos por compás. Si un metrónomo suena en cada corchea, los BPM que fijas son las corcheas por minuto, es decir, tres veces el tempo en negras con puntillo. Una negra con puntillo a 60 BPM equivale a corcheas a 180 BPM.

Metrónomo y diario de práctica sigue la misma regla. Los BPM que fijas son los clics por minuto, y cada pulso del compás recibe un clic. En 6/8 son seis clics por compás. Por defecto la app acentúa el primer y el cuarto clic, así que oyes dos pulsos de negra con puntillo. Puedes cambiar el acento de cada pulso.

## Por qué un metrónomo con tap tempo necesita precisión

A 120 BPM un pulso dura 500 ms. Un error de 10 ms es el 2 por ciento del pulso, y los errores de los temporizadores normales se acumulan en un compás o dos. Los metrónomos de móvil que los usan pueden desviarse, sobre todo con la pantalla apagada.

La app cuenta muestras de audio en lugar de usar temporizadores. Cada pulso se escribe en la salida de audio con su duración exacta, y la parte fraccionaria de esa duración pasa al pulso siguiente, así que el tempo no se desvía. Por ejemplo, a 48.000 muestras por segundo y 100 BPM, un pulso tiene 28.800 muestras, un número exacto. A 70 BPM son 41.142,857 muestras, y la fracción sobrante se arrastra para que la media quede exactamente en 70 BPM. Los cambios de tempo se aplican desde el pulso siguiente.

## Redondeo

- Para plugins de delay, redondea al milisegundo entero más cercano. El error es menor que medio milisegundo.
- Para pistas de clic, conserva dos decimales si la herramienta lo permite.
- No redondees los BPM. 666,67 ms corresponden a 90 BPM, y 667 ms dan 89,96 BPM.

## Pruébalo en la app

Metrónomo y diario de práctica es un metrónomo con registro de práctica para Android que funciona sin conexión y anota cada sesión automáticamente. También es un metrónomo con tap tempo, y cuatro toques fijan el tempo. Va de 30 a 300 BPM, es decir, de 2000 ms a 200 ms por pulso. Mantiene el tempo en segundo plano y con la pantalla apagada, y ofrece destello y vibración en cada pulso.

Para ver cómo calcula la app el tempo medio de una sesión, mira el [tempo medio de una sesión de práctica](../average-bpm-practice-session/). Para nombres como Andante y Allegro, mira la [tabla de tempos y BPM](../tempo-markings-bpm-chart/).
