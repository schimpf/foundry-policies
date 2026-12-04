# Calculadora de calibre de cable 12V 24V y caída de tensión

> Calcula el calibre de cable para 12V y 24V según la caída de tensión: fórmula, un ejemplo resuelto y la longitud máxima de cada calibre AWG.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/es/12v-wire-size-voltage-drop/
- App: Wire Gauge: Calibre de cable, https://apps.schimpf.es/offline-wire-gauge-calculator/es/index.md
A 12 V, una pérdida pequeña de tensión es una parte grande de la alimentación. Una caída de 0,6 V es el 5 % a 12 V y solo el 0,25 % a 240 V. Por eso los tendidos de 12 V y 24 V suelen dimensionarse primero por la caída de tensión y se comprueban después por ampacidad. Esta página muestra la fórmula, un ejemplo resuelto y una tabla de longitudes máximas.

## Calcular la caída de tensión: fórmula para corriente continua

La corriente sale por un conductor y vuelve por el otro, así que cuenta la resistencia del doble de la longitud en un sentido.

1. Caída en voltios: caída = 2 × L × I × R
2. Caída en porcentaje: caída / tensión de alimentación × 100
3. Caída permitida en voltios: objetivo % / 100 × tensión de alimentación
4. Longitud máxima en un sentido: L máx = caída permitida / (2 × I × R)

Aquí L es la longitud en un sentido en pies (1 ft = 0,3048 m), I es la corriente en amperios y R es la resistencia del cable en ohmios por pie (el valor de la tabla por 1000 ft dividido entre 1000). En corriente continua, los vatios divididos entre los voltios dan los amperios.

Un objetivo habitual es el 3 % para un circuito derivado. NFPA 70 (la NEC), edición 2023, sugiere el 3 % para un circuito derivado y el 5 % para alimentador y circuito derivado juntos, en notas informativas de los artículos 210 y 215. Son notas informativas y no imponen ningún requisito. Tu propio objetivo puede ser más estricto, por ejemplo para electrónica sensible o iluminación LED.

## Resistencia del cobre usada en los ejemplos

Estos valores son para cobre macizo a 20 °C. Se calculan con la fórmula pública del diámetro AWG y la resistividad del cobre recocido. En la [tabla AWG a mm²](../awg-to-mm2-chart/) se explica cómo se obtienen.

| AWG | Ω por 1000 ft |
|---|---|
| 12 | 1,59 |
| 10 | 0,999 |
| 8 | 0,628 |
| 6 | 0,395 |
| 4 | 0,248 |

## Ejemplo de cable para 12V: carga de 240 W, a 15 ft (4,6 m) de la batería

Una carga de 12 V consume 240 W. El tendido mide 15 ft (4,6 m) en un sentido. Cable de cobre, objetivo del 3 %.

1. Corriente: 240 W / 12 V = 20 A.
2. Caída permitida: 3 % × 12 V = 0,36 V.
3. Longitud de ida y vuelta: 2 × 15 ft = 30 ft. Multiplícala por la corriente: 30 × 20 = 600 ft·A.
4. Prueba cada calibre:

| AWG | Caída (V) | Caída (%) | ¿Dentro del 3 %? |
|---|---|---|---|
| 12 | 0,953 | 7,9 | No |
| 10 | 0,599 | 5,0 | No |
| 8 | 0,377 | 3,1 | No, 0,14 % por encima |
| 6 | 0,237 | 2,0 | Sí |
| 4 | 0,149 | 1,2 | Sí |

5. El calibre más pequeño que cumple es 6 AWG (13,3 mm²). Caída con 6 AWG: 600 × 0,000395 = 0,237 V, o 1,98 %.

Con 8 AWG la caída es del 3,14 % y no cumple el objetivo del 3 %, así que comprueba cada calibre antes de redondear.

## Calibre de cable para 12V y 24V: longitud máxima a 20 A, 12 V, 3 %

Se usa L máx = 0,36 / (2 × 20 × R).

| AWG | Longitud máxima, ft (m) |
|---|---|
| 10 | 9,0 (2,7) |
| 8 | 14,3 (4,4) |
| 6 | 22,8 (6,9) |
| 4 | 36,2 (11,0) |

Al duplicar la tensión a 24 V se duplica la caída permitida en voltios. La misma carga consume la mitad de corriente, así que la longitud máxima es cuatro veces mayor con el mismo cable.

## La ampacidad NEC y el interruptor siguen aplicando

La caída de tensión es solo un límite. El cable también tiene que soportar la corriente, y el interruptor tiene que proteger el cable. Una calculadora NEC de cable e interruptor comprueba la ampacidad en la tabla 310.16 de la NEC (tubo o cable) o en la tabla 310.17 (aire libre) y la reduce por temperatura ambiente y por el número de conductores con corriente. Para cargas continuas, la NEC exige dimensionar el circuito para el 125 % de la carga (NFPA 70, edición 2023, 210.19(A)(1) y 215.2(A)(1)). Cumplir la caída de tensión no sustituye la comprobación de ampacidad. Vale el mayor de los dos calibres.

## Fórmula de caída de tensión en corriente alterna

En corriente alterna, la fórmula usa la impedancia en lugar de la resistencia sola:

- Ohmios efectivos por pie: R × cos θ + X × sin θ, donde cos θ es el factor de potencia, R es la resistencia y X es la reactancia.
- Monofásica: el factor 2 se mantiene.
- Trifásica: el factor 2 pasa a ser √3 (1,732).

La NEC da R y X en el capítulo 9, tabla 9. La tabla 8 contiene las resistencias en corriente continua. Los valores de las tablas de arriba son las cifras de la fórmula pública a 20 °C, así que difieren un poco de las tablas de la NEC, y en el límite el resultado puede cambiar un calibre.

## Calculadora NEC de calibre de cable en la app

Offline Wire Gauge Calculator hace este cálculo por ti sin cobertura, como calculadora NEC con la NEC 2023 como edición predeterminada y la NEC 2020 a un toque. Escribe amperios, o vatios y voltios, la longitud (en pies o metros) y tu objetivo. La app comprueba caída de tensión, ampacidad, reducción, tamaño del interruptor y temperatura de terminales, y muestra cuál fijó el calibre. Usa la tabla 8 del capítulo 9 de la NEC para CC y la tabla 9 para CA, y cita la tabla y la edición en cada resultado. La app tiene además dos cálculos inversos: la longitud máxima para un cable elegido y la carga máxima para un cable y una longitud elegidos. Los valores de CC cubren 12 V y 24 V, y 18 AWG y 16 AWG se ofrecen para CC.

Los resultados son estimaciones. Verifícalos con la normativa local y la autoridad competente. La NEC es la norma de Estados Unidos y no rige en España, donde se aplica el REBT.
