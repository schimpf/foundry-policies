# Calcular conicidad en torno, calculadora de conos

> Calcula el semiángulo, el ángulo del cono, la conicidad 1:x o el diámetro menor a partir del plano, con fórmulas, ejemplos y código G.

- Web: https://werkalio.com/cnc-lathe-calculator/es/lathe-taper-calculator/
- App: Calculadora Torno CNC, https://werkalio.com/cnc-lathe-calculator/es/index.md
Un plano puede dar un cono como dos diámetros y una longitud, como un ángulo o como una relación, por ejemplo 1:5. Tu torno necesita una forma concreta: las coordenadas finales para un programa CNC o el semiángulo para el carro orientable. Esta página convierte entre ellas.

## Calculadora de conicidad

Usa la misma unidad, mm o pulgadas, en todas las longitudes. Elige si conoces los dos diámetros o el semiángulo.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/es/lathe-taper-calculator/

## Fórmulas del cono

D es el diámetro mayor, d el diámetro menor y L la longitud del cono medida sobre el eje.

| Valor | Fórmula |
|---|---|
| Conicidad | (D − d) ÷ L |
| Forma «1:x» | x = L ÷ (D − d) |
| Semiángulo (α/2) | arctan((D − d) ÷ (2 × L)) |
| Ángulo del cono (α) | 2 × semiángulo |
| Diámetro menor a partir del semiángulo | d = D − 2 × L × tan(α/2) |

Salen del triángulo rectángulo entre el eje y la superficie del cono. El cateto largo es L y el corto es la diferencia de **radios**, (D − d) ÷ 2.

## Ejemplo 1: a partir de dos diámetros

D = 50 mm, d = 40 mm, L = 50 mm.

- Conicidad: (50 − 40) ÷ 50 = 0,2, es decir, 1:5
- Semiángulo: arctan(10 ÷ 100) = 5,711°
- Ángulo del cono: 11,421°

## Ejemplo 2: a partir del ángulo

D = 30 mm, L = 40 mm, semiángulo 5°.

- d = 30 − 2 × 40 × tan 5° = 23,001 mm

Si el resultado fuera menor que cero, el ángulo es demasiado grande para esa longitud: el cono acabaría en punta antes del final.

## ¿Semiángulo o ángulo del cono?

Es el error más común con los conos. El **semiángulo** se mide entre el eje y la superficie. Es el valor que se pone en el carro orientable, o el que sirve para comprobar una inclinación en un programa. El **ángulo del cono** se mide entre los dos lados opuestos. Los planos suelen dar el ángulo del cono, así que mira las flechas de cota antes de escribir el número.

La conicidad se basa en diámetros. Un cono 1:5 cambia 1 mm de diámetro por cada 5 mm de longitud, que son 0,5 mm en el radio.

## Código G para la pasada de acabado de un cono

Con programación en diámetros, el cono es un solo movimiento G01 que cambia X y Z a la vez. Para el ejemplo 1, con el extremo pequeño en la cara (Z0):

1. G00 X40.0 Z2.0
2. G01 Z0.0 F0.1
3. G01 X50.0 Z-50.0
4. G00 X52.0
5. G00 Z2.0

F0.1 es solo un avance de ejemplo en mm por vuelta. Esta es únicamente la pasada de acabado, así que desbasta antes la pieza. Ajusta el cabezal, la herramienta y las líneas de seguridad a tu máquina.

## Cuidado con el radio de punta

Un programa que sigue los puntos del plano sin G41 ni G42 deja un pequeño error en cualquier cono, porque la plaquita tiene la punta redondeada. Los cilindros y las caras salen a medida, pero la inclinación no. Consulta la [compensación de radio de punta](../nose-radius-compensation/) para saber cuánto.

## Comprobar el cono

- Mide los dos diámetros a distancias conocidas de la cara y pasa esos valores por la fórmula del diámetro.
- Un diámetro medido justo en un extremo vivo no es fiable si la arista tiene chaflán o rebaba. Mide un poco más adentro y usa la longitud más corta.
- Si el ángulo es correcto pero los dos diámetros fallan en la misma cantidad, corrige el corrector en X. Si el ángulo está mal, revisa la altura de la herramienta y la compensación de radio de punta.

## En la app

La app CNC Lathe Calculator para Android tiene una calculadora de conicidad que parte de dos diámetros o del ángulo. Muestra el semiángulo, el ángulo del cono, la relación 1:x y (D − d) ÷ L, y dibuja D, d, L y el ángulo para que los compares con tu plano. Funciona en métrico o en pulgadas. Con la compra Pro escribe la pasada de acabado del cono para Fanuc, Siemens o Haas.

¿Lo siguiente es una rosca? Usa la [calculadora de roscas G76](../g76-threading-calculator/).
