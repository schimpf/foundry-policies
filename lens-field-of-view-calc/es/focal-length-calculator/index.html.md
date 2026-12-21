# Calculadora de distancia focal para encuadrar

> Calcula la distancia focal que encuadra un sujeto de cierto ancho a cierta distancia en tu sensor, y el ángulo de visión que da.

- Web: https://werkalio.com/lens-field-of-view-calc/es/focal-length-calculator/
- App: Lens FoV: Profundidad de campo, https://werkalio.com/lens-field-of-view-calc/es/index.md
Antes de una sesión sueles saber dos cosas: lo ancha que es la escena y lo lejos que puedes situarte. Un grupo de cuatro personas mide unos 4 m de ancho, y la valla te deja a 8 m. La distancia focal sale de esas cifras y del tamaño del sensor.

## Cómo se obtiene el resultado

Un objetivo proyecta una escena de ancho W a distancia D sobre un sensor de ancho w mediante la distancia focal f, con W ÷ D = w ÷ f. Despejando el objetivo:

**f = w × D ÷ W**

Usa el lado largo del sensor para un encuadre horizontal y el corto para uno vertical. El ángulo de visión sale entonces de la misma fórmula que usa la app, 2 × arctan(lado ÷ (2 × f)). El equivalente en formato completo es f multiplicada por el factor de recorte, que es 43,27 mm dividido entre la diagonal del sensor.

## Ejemplo resuelto

Un grupo de 4 m de ancho, fotografiado desde 8 m con una cámara de formato completo en horizontal (36 × 24 mm).

- Distancia focal: 36 × 8 ÷ 4 = 72 mm
- Alto del encuadre a 8 m: 24 ÷ 36 × 4 = 2,67 m
- Ángulo horizontal: 2 × arctan(36 ÷ 144) = 28,1°

Los objetivos comunes más cercanos son un 70 mm o un zoom 24-70 mm cerca de su extremo largo. Con un 70 mm el encuadre cubre unos 4,1 m, así que el grupo cabe con algo de margen.

En un sensor APS-C (23,5 × 15,6 mm) el mismo encuadre necesita 23,5 × 8 ÷ 4 = 47 mm, que encuadra como 72 mm en formato completo.

## Qué deja fuera la calculadora

La fórmula supone que el sujeto está lo bastante lejos como para que la distancia de enfoque no cambie el ángulo. De cerca, muchos objetivos pierden algo de distancia focal al enfocar (focus breathing), así que el encuadre real es más ancho que el calculado. Los gran angulares estiran los bordes del encuadre. La página no lo corrige.

Lens FoV Calc usa una base de datos de 63 sensores y 286 objetivos y muestra el ángulo horizontal, vertical y diagonal para el rango focal real de cada objetivo, para que veas si un zoom llega a tu encuadre. La misma pantalla muestra la profundidad de campo a tu distancia y apertura. La app funciona sin conexión.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/es/focal-length-calculator/
