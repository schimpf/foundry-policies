# Calculadora de chaflán y radio para torno CNC

> Puntos inicial y final en X y Z de un chaflán o radio de esquina en torno CNC, exterior o interior, con centro del arco, G02 o G03 e I/K.

- Web: https://werkalio.com/cnc-lathe-calculator/es/chamfer-and-radius-calculator/
- App: Calculadora Torno CNC, https://werkalio.com/cnc-lathe-calculator/es/index.md
El plano pone «C1» o «R3» en una esquina, pero el programa necesita los dos puntos donde empieza y termina. Esta calculadora los obtiene para la esquina delantera de un diámetro exterior o de un agujero.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/es/chamfer-and-radius-calculator/

## Cómo se calcula

D es el diámetro final, Z0 la posición de la cara y s el radio o la longitud del chaflán en Z. X se programa como diámetro, así que cada distancia radial cuenta dos veces.

| Valor | Fórmula |
|---|---|
| Profundidad radial, radio | s |
| Profundidad radial, chaflán | s × tan(ángulo respecto al eje Z) |
| X inicial, exterior | D − 2 × profundidad radial |
| X inicial, interior | D + 2 × profundidad radial |
| Z inicial | Z0 |
| Punto final | X = D, Z = Z0 − s |
| Centro del arco | X = X inicial, Z = Z0 − s |
| Parámetros del arco desde el inicio | I = 0, K = −s |

Los sentidos de arco suponen una torreta detrás del eje con X positivo hacia arriba: G03 para una esquina exterior, G02 para un agujero. Compruébalo con la disposición de tu máquina.

## Ejemplo 1: radio exterior

D = 40 mm, cara en Z0, R3.

1. X inicial: 40 − 2 × 3 = 34, es decir, X34.000 Z0.000
2. Punto final: X40.000, Z = 0 − 3 = −3.000
3. Arco: G03 con I0 K−3, centro en X34 Z−3

## Ejemplo 2: chaflán en un agujero

Agujero de 20 mm, cara en Z0, chaflán de 1 mm a 45°.

1. Profundidad radial: 1 × tan 45° = 1
2. X inicial: 20 + 2 × 1 = 22, es decir, X22.000 Z0.000
3. Punto final: X20.000 Z−1.000

En un chaflán de 30°, comprueba desde qué línea mide el ángulo el plano. Aquí se mide desde el eje Z.

## Lo que no incluye

Estos son los puntos del contorno de la pieza. La plaquita tiene la punta redondeada, así que un chaflán o radio programado con estos puntos sin G41 ni G42 no sale exactamente según plano. Usa la compensación de radio del control, o consulta la [compensación de radio de punta](../nose-radius-compensation/) para obtener puntos corregidos en un chaflán.

La calculadora cubre una esquina a escuadra entre una cara y un diámetro. No cubre esquinas junto a un cono, movimientos de entrada ni pasadas de desbaste.

## En la app

La app CNC Lathe Calculator para Android calcula los mismos puntos en mm o pulgadas y te deja copiarlos. Con la compra Pro escribe código G para Fanuc, Siemens o Haas y guarda trabajos.
