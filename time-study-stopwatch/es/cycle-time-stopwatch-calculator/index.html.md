# Calculadora de tiempo de ciclo: media y desviación

> Calculadora de tiempo de ciclo para la toma de tiempos con cronómetro: introduce las lecturas y obtén media, mínimo, máximo y desviación estándar.

- Web: https://apps.schimpf.es/time-study-stopwatch/es/cycle-time-stopwatch-calculator/
- App: Cronómetro Estudio de Tiempos, https://apps.schimpf.es/time-study-stopwatch/es/index.md
## Cómo se calcula la respuesta

Introduce una lectura del cronómetro por ciclo, en segundos. La calculadora devuelve las mismas estadísticas básicas que la app:

- Media: la suma de todos los tiempos de ciclo dividida entre el número de ciclos.
- Más rápido y más lento: la lectura mínima y la máxima.
- Desviación estándar: la versión muestral, que divide entre n - 1. Necesita al menos 2 ciclos.

Los ciclos por hora son 3600 divididos entre el tiempo de ciclo medio en segundos. Las lecturas se redondean a milisegundos.

Una desviación estándar pequeña junto a la media indica que los ciclos se parecen. Una grande indica que el método, el operario o la forma de dividir los elementos de trabajo todavía no es estable. Revísalo antes de aplicar una valoración o un suplemento.

## Ejemplo resuelto

Cinco ciclos cronometrados: 61, 63, 60, 64 y 62 s.

- Media: 310 / 5 = 62,00 s
- Más rápido 60,00 s, más lento 64,00 s
- Distancias al cuadrado respecto a la media: 1 + 1 + 4 + 4 + 0 = 10
- Desviación estándar: la raíz cuadrada de 10 / 4 = 1,58 s
- Ciclos por hora: 3600 / 62 = 58,06

El ciclo más lento está 4 s por encima del más rápido, y la dispersión es de alrededor del 2,5 % de la media.

## Lo que la calculadora no hace

- Trata cada lectura como un ciclo completo. No divide un ciclo en elementos de trabajo.
- No aplica valoración ni suplemento PF&D, así que el resultado es el tiempo observado.
- No señala valores atípicos ni calcula cuántos ciclos necesitas.

Cronómetro Estudio de Tiempos registra cada elemento de un ciclo con un botón de vuelta grande, guarda varios ciclos y muestra media, mínimo, máximo y desviación estándar por elemento. La exportación CSV lleva las lecturas a una hoja de cálculo. La valoración, el suplemento y el tiempo estándar forman parte de Time Study Pro.

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/es/cycle-time-stopwatch-calculator/
