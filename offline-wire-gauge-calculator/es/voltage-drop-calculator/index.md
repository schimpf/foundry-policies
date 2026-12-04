# Calculadora de caída de tensión y calibre de cable

> Calculadora de caída de tensión para corriente continua, monofásica y trifásica. Encuentra el calibre de cable más pequeño que cumple tu objetivo.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/es/voltage-drop-calculator/
- App: Wire Gauge: Calibre de cable, https://apps.schimpf.es/offline-wire-gauge-calculator/es/index.md
## Cómo se calcula la respuesta

La calculadora prueba cada calibre de menor a mayor y se detiene en el primero cuya caída está dentro de tu objetivo.

- Caída en voltios = factor × L × I × R
- Factor: 2 para CC y CA monofásica (la corriente va y vuelve), 1,732 (√3) para CA trifásica
- L es la longitud en un sentido en pies (1 ft = 0,3048 m), I es la corriente en amperios y R es la resistencia del cable en ohmios por pie
- Caída permitida = objetivo % / 100 × tensión de alimentación

La resistencia sale de la fórmula pública del diámetro AWG y de la resistividad del cobre recocido a 20 °C. El aluminio usa el 61 % de la conductividad del cobre, así que su resistencia es cerca de 1,64 veces mayor con el mismo calibre. NFPA 70 (la NEC), edición 2023, da el 3 % para un circuito derivado y el 5 % para alimentador y circuito derivado juntos, en notas informativas de los artículos 210 y 215. Estas notas no imponen ningún requisito, así que puedes fijar un objetivo más estricto.

## Ejemplo resuelto

Un circuito monofásico de 240 V lleva 32 A a lo largo de 100 ft (30,5 m) en un sentido, en cobre, con un objetivo del 3 %.

- Caída permitida: 3 % × 240 V = 7,2 V
- Ida y vuelta, 2 × 100 ft × 32 A = 6400 ft·A, multiplicado por R de cada calibre

| Calibre | Caída (V) | Caída (%) | ¿Dentro del 3 %? |
|---|---|---|---|
| 14 AWG | 16,16 | 6,73 | No |
| 12 AWG | 10,16 | 4,24 | No |
| 10 AWG | 6,39 | 2,66 | Sí |
| 8 AWG | 4,02 | 1,68 | Sí |

El calibre más pequeño que cumple es 10 AWG (5,26 mm²), con una caída de 6,39 V (2,66 %).

## Lo que la calculadora no comprueba

Esta herramienta solo comprueba la caída de tensión. El cable también tiene que soportar la corriente, y 32 A al 125 % para una carga continua dan una corriente de diseño de 40 A, que puede exigir un cable mayor que 10 AWG. Offline Wire Gauge Calculator comprueba todo a la vez y muestra qué fijó el calibre:

- ampacidad de la tabla 310.16 o 310.17 de la NEC, con reducción por temperatura ambiente y número de conductores
- la regla de carga continua del 125 % y los límites de 240.4(D) para conductores pequeños
- la temperatura de terminales de 110.14(C)
- reactancia en CA y factor de potencia del capítulo 9, tabla 9, y resistencia en CC de la tabla 8
- longitud máxima para un cable elegido, y carga máxima para un cable y una longitud elegidos

Los resultados son estimaciones. Verifícalos con la normativa local y la autoridad competente.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/es/voltage-drop-calculator/
