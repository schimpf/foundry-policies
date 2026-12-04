# Calculadora de calibre de cable 24V: longitud máxima

> Calculadora de calibre de cable para 12V, 24V y 48V. Indica hasta qué longitud llega cada calibre AWG antes de superar tu caída de tensión.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/es/24v-wire-gauge-calculator/
- App: Wire Gauge: Calibre de cable, https://apps.schimpf.es/offline-wire-gauge-calculator/es/index.md
## Cómo se calcula la respuesta

La calculadora fija la caída permitida en voltios y la divide entre la caída que causa cada pie de cable.

- Caída permitida = objetivo % / 100 × tensión de alimentación
- Longitud máxima en un sentido = caída permitida / (2 × I × R)
- I es la corriente en amperios y R es la resistencia del cable en ohmios por pie

La resistencia sale de la fórmula pública del diámetro AWG y de la resistividad del cobre recocido a 20 °C. El aluminio usa el 61 % de la conductividad del cobre. El factor 2 cuenta el conductor de ida y el de vuelta.

Al duplicar la tensión se duplica la caída permitida en voltios y la corriente baja a la mitad para la misma potencia. La longitud máxima se multiplica por cuatro.

## Ejemplo resuelto

Una carga de 20 A a 24 V, cobre, objetivo del 3 %. La caída permitida es 0,72 V.

| Calibre | Longitud máxima en un sentido |
|---|---|
| 12 AWG | 11,3 ft (3,5 m) |
| 10 AWG | 18,0 ft (5,5 m) |
| 8 AWG | 28,7 ft (8,7 m) |
| 6 AWG | 45,6 ft (13,9 m) |
| 4 AWG | 72,4 ft (22,1 m) |

Para 10 AWG: 0,72 / (2 × 20 × 0,000999) = 18,0 ft.

Los mismos 480 W a 12 V consumen 40 A y con 10 AWG solo llegan a 4,5 ft (1,4 m). A 48 V consumen 10 A y llegan a 72,1 ft (22,0 m).

## Lo que la calculadora no comprueba

Esta herramienta solo comprueba la caída de tensión. El cable también tiene que soportar la corriente y encajar con el fusible o el interruptor. Offline Wire Gauge Calculator cubre el resto sin cobertura:

- valores de CC para 12 V y 24 V, con calibres desde 18 AWG
- dimensionado por caída de tensión con la ampacidad NEC como mínimo, usando la resistencia de la tabla 8 del capítulo 9
- reducción por temperatura ambiente y número de conductores
- tamaño del interruptor y la regla de carga continua del 125 %
- carga máxima para un cable y una longitud elegidos

Los resultados son estimaciones. Verifícalos con la normativa local y la autoridad competente.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/es/24v-wire-gauge-calculator/
