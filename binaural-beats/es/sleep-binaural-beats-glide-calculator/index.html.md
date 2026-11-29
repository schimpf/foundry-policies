# Tonos binaurales para dormir: calculadora de recorrido

> Un recorrido de tonos binaurales para dormir de 12 a 3 Hz: cuántos minutos pasa en alfa, theta y delta, y el pulso en cada momento.

- Web: https://apps.schimpf.es/binaural-beats/es/sleep-binaural-beats-glide-calculator/
- App: Orb: Tonos Binaurales, https://apps.schimpf.es/binaural-beats/es/index.md
## Cómo se calcula el deslizamiento

En la app Binaural Beats, un paso del recorrido puede deslizar el pulso de un valor inicial a uno final. El deslizamiento es geométrico, es decir, en tramos iguales sobre una escala logarítmica. Pasar de 12 a 6 Hz tarda lo mismo que pasar de 6 a 3 Hz. El pulso en un punto del paso es:

pulso = inicio × (final ÷ inicio) ^ (minutos transcurridos ÷ duración del paso)

Si el inicio y el final son iguales, el pulso se mantiene.

La calculadora divide el deslizamiento en los límites de banda de la app: delta por debajo de 4 Hz, theta por debajo de 8, alfa por debajo de 12, beta por debajo de 30 y gamma desde 30. El tiempo en cada banda es la parte de la distancia logarítmica que cae en esa banda, multiplicada por la duración del paso.

## Ejemplo resuelto

Es la idea del ajuste Desconectar de la app, como un único deslizamiento de 30 minutos de 12 Hz a 3 Hz, por ejemplo para tonos binaurales para dormir.

- 12 Hz es el inicio. Según los límites de la app es beta, y el pulso entra enseguida en alfa.
- Alfa (de 12 a 8 Hz): 8,8 minutos
- Theta (de 8 a 4 Hz): 15 minutos
- Delta (de 4 a 3 Hz): 6,2 minutos

El pulso a mitad del paso es la media geométrica, 12 × (3 ÷ 12) ^ 0,5 = 6 Hz. Una línea recta daría 7,5 Hz, así que el deslizamiento logarítmico baja más rápido al principio y más despacio al final.

## Qué deja fuera la calculadora

- Varios pasos. La app encadena pasos, cada uno con su rango de pulso, su portadora y su duración. El Desconectar integrado usa tres: de 12 a 6 Hz en 15 minutos, de 6 a 3 Hz en 10 minutos y luego 3 Hz mantenidos durante 5.
- El tiempo tras el último paso. La app mantiene los valores finales hasta alcanzar la duración de la sesión.
- El sonido. El tono portador, el tipo de pulso, el ruido y el volumen se fijan en la app, y allí un gráfico muestra el pulso durante toda la sesión.
- Los fundidos. Cada sesión sube durante 10 segundos y baja al final.

Los nombres de las bandas son etiquetas y no prometen ninguna sensación concreta. Las pruebas sobre los tonos binaurales son mixtas.

An interactive calculator is on the web page: https://apps.schimpf.es/binaural-beats/es/sleep-binaural-beats-glide-calculator/
