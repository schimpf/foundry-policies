# Calculadora de riesgo relativo de desencadenantes

> Calcula cuántas veces más apareció un alimento o bebida antes de tus brotes de gota que en los periodos sin brote, con nivel de confianza.

- Web: https://werkalio.com/gout-flare-diet-log/es/trigger-relative-risk-calculator/
- App: Diario de gota y ácido úrico, https://werkalio.com/gout-flare-diet-log/es/index.md
## Cómo se calcula la respuesta

La calculadora sigue el ranking de la app para un elemento en una ventana de tiempo (de 0 a 24, de 24 a 48 o de 48 a 72 horas antes de que empiece un brote).

1. Proporción de brotes: brotes con el elemento en la ventana, divididos por todos los brotes.
2. Valor base: la app revisa el momento cada 6 horas desde tu primer registro. Se omiten los puntos de control desde 72 horas antes de un brote hasta que termina (o 7 días después del inicio si no hay final). El valor base es (puntos de control con el elemento en la ventana + 0,5) / (todos los puntos de control + 1). El 0,5 y el 1 mantienen el valor base por encima de cero.
3. Riesgo relativo: proporción de brotes dividida por el valor base. Un valor por encima de 1 significa que el elemento apareció antes de los brotes más a menudo que antes de los periodos tranquilos.
4. Confianza: el intervalo de Wilson del 95 % de la proporción de brotes. Alta exige 10 o más brotes y un intervalo de anchura máxima 45 puntos. Media exige 5 o más brotes y 65 puntos como máximo. Todo lo demás es Baja.

## Ejemplo

Anotaste 8 brotes. La cerveza estuvo en la ventana de 24 a 48 horas antes de 5 de ellos, así que la proporción de brotes es 5 / 8 = 62,5 %. Entre 120 puntos de control sin brote, la cerveza estuvo en esa ventana en 20. El valor base es 20,5 / 121 = 16,9 %. El riesgo relativo es 0,625 / 0,169 = 3,7.

El intervalo de Wilson para 5 de 8 va del 30,6 % al 86,3 %, una anchura de 55,7 puntos. Con 8 brotes eso da Media.

## Lo que la calculadora no hace

Aquí tienes que contar los puntos de control tú mismo. Gout Flare Diet Log lo hace a partir de tu registro, para todas las comidas y bebidas a la vez y en las tres ventanas. Necesita al menos 3 brotes y 14 días con registros, y omite los elementos anotados menos de 4 veces. El ranking es una función Pro, y cada elemento tiene una vista de detalle con barras de retardo y los brotes que coinciden.

Un riesgo relativo alto muestra un patrón en tu propio registro. No demuestra que el alimento cause brotes, y no es un consejo médico.

An interactive calculator is on the web page: https://werkalio.com/gout-flare-diet-log/es/trigger-relative-risk-calculator/
