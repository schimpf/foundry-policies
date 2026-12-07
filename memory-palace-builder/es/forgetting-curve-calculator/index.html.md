# Curva del olvido: calculadora de repetición espaciada FSRS

> Introduce la estabilidad de una tarjeta y los días desde el último repaso. Verás cuánto recuerdas y cuándo baja al 90, 80 y 50 % en FSRS.

- Web: https://apps.schimpf.es/memory-palace-builder/es/forgetting-curve-calculator/
- App: Palacio de la Memoria: Loci, https://apps.schimpf.es/memory-palace-builder/es/index.md
## Cómo se calcula el resultado

FSRS-5 describe el olvido con una sola fórmula. Pasados t días, para una tarjeta con estabilidad S, la probabilidad de recuerdo es:

R = (1 + 19/81 × t / S) ^ -0,5

La estabilidad es el número de días que tarda R en bajar del 100 % al 90 %. Una tarjeta con S = 10 días está al 90 % a los 10 días, sea cual sea su dificultad. Memory Palace Builder usa esta curva para cada estación, con un objetivo del 90 % para el siguiente repaso.

Para hallar el día en que R llega a un objetivo r, la calculadora despeja t en la misma fórmula:

t = S / (19/81) × (r ^ -2 - 1)

La curva baja rápido al principio y se aplana después. La probabilidad de recuerdo cae más justo después de un repaso, y los últimos puntos porcentuales son los que más tardan.

## Ejemplo resuelto

Una estación tiene S = 10,7 días (la estabilidad tras el segundo repaso con Bien en la [calculadora de calendario de repaso](../spaced-repetition-schedule-calculator/)). La miras 11 días después del último repaso.

- R = (1 + 19/81 × 11 / 10,7) ^ -0,5 = 0,898, es decir, un 89,8 % aproximadamente.
- R llega al 90 % a los 10,7 días.
- R llega al 80 % a los 25,7 días, más o menos.
- R llega al 50 % a los 137 días, más o menos.

Un repaso el día 11 queda justo después del punto del 90 %, y por eso la app lo pide entonces.

## Lo que la calculadora no incluye

- Tienes que conocer la estabilidad. Memory Palace Builder la guarda para cada estación y la actualiza tras cada valoración, así que nunca la introduces.
- La curva es un modelo de la memoria media. Una estación concreta puede olvidarse antes o después de lo que predice.
- La app convierte la curva en una fecha de repaso para cada estación, reúne las estaciones pendientes en un repaso en el orden de tu ruta y te avisa una vez al día si hay algo pendiente. Las fórmulas completas están en [repetición espaciada FSRS explicada](../fsrs-spaced-repetition-explained/).

An interactive calculator is on the web page: https://apps.schimpf.es/memory-palace-builder/es/forgetting-curve-calculator/
