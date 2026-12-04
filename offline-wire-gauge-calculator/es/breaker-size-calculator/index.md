# Calculadora de interruptor NEC para carga continua

> Calculadora de interruptor: escribe amperios o vatios y obtén el siguiente tamaño estándar NEC, con el 125 % de la carga continua aplicado.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/es/breaker-size-calculator/
- App: Wire Gauge: Calibre de cable, https://apps.schimpf.es/offline-wire-gauge-calculator/es/index.md
## Cómo se calcula la respuesta

La calculadora convierte la carga en amperios, suma un 25 % si la carga es continua y elige el tamaño estándar más pequeño que sea igual o superior a ese número.

- Amperios desde vatios, CC: W / V
- Amperios desde vatios, CA monofásica: W / (V × factor de potencia)
- Amperios desde vatios, CA trifásica: W / (√3 × V × factor de potencia)
- Carga continua (3 horas o más): corriente de cálculo = 125 % de la carga
- Los tamaños estándar siguen NFPA 70 (la NEC), edición 2023, 240.6(A): 15, 20, 25, 30, 35, 40, 45, 50, 60, 70, 80, 90, 100, 110, 125, 150, 175, 200 A y tamaños mayores

La regla del 125 % para el dispositivo de sobrecorriente viene de 210.20(A) para circuitos derivados y de 215.3 para alimentadores, en la misma edición.

## Ejemplo resuelto

Una carga de 7000 W funciona de forma continua a 240 V monofásica con un factor de potencia de 0,85.

- Corriente de la carga: 7000 / (240 × 0,85) = 34,31 A
- Corriente de cálculo: 34,31 × 1,25 = 42,89 A
- Siguiente tamaño estándar: 45 A

La misma carga tratada como no continua necesita 34,31 A, es decir, un interruptor de 35 A.

Para la red europea, escribe 230 V (monofásica) o 400 V (trifásica). Los tamaños son los de la NEC, y tamaños europeos como 16 A no figuran en la lista.

## Lo que la calculadora no comprueba

El interruptor protege el cable, así que el cable tiene que encajar con él. Offline Wire Gauge Calculator también hace estos pasos:

- elige el cable según ampacidad, caída de tensión y reglas del interruptor a la vez, y nombra el límite que fijó el calibre
- reduce la ampacidad por temperatura ambiente y por más de tres conductores con corriente
- aplica los límites de 240.4(D) para conductores pequeños, como 15 A en 14 AWG de cobre, y la temperatura de terminales de 110.14(C)
- comprueba un tamaño de interruptor que escribas y te avisa si es demasiado pequeño para la carga o demasiado grande para el cable
- te deja cambiar el interruptor sugerido

Los resultados son estimaciones. Verifícalos con la normativa local y la autoridad competente.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/es/breaker-size-calculator/
