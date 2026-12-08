# Calculadora de eslinga con ramales desiguales

> Calculadora de eslinga con ramales desiguales y centro de gravedad descentrado. Muestra la tensión de cada ramal y la compara con la capacidad de carga.

- Web: https://apps.schimpf.es/sling-angle-calc/es/unequal-leg-sling-calculator/
- App: Slingr: Calculadora Eslingas, https://apps.schimpf.es/sling-angle-calc/es/index.md
## Cómo se obtiene el resultado

Esta calculadora cubre una eslinga de 2 ramales en un gancho que cuelga justo sobre el centro de gravedad. Los puntos de izaje están en una línea, centrada en 0. El centro de gravedad se introduce como desplazamiento respecto a ese centro (negativo es hacia el punto izquierdo).

- Reparto del ramal izquierdo = (punto derecho - centro de gravedad) / (punto derecho - punto izquierdo). El ramal derecho toma el resto.
- Alcance de un ramal = distancia horizontal del centro de gravedad a su punto de izaje.
- Altura del gancho de un ramal = raíz cuadrada de (longitud del ramal al cuadrado - alcance al cuadrado).
- Ángulo del ramal respecto a la horizontal = arcoseno de (altura del gancho / longitud del ramal).
- Tensión = reparto x carga x factor de impacto / sen(ángulo del ramal).

Un ramal pasa cuando su tensión es igual o menor que el límite que introduces. Por debajo de 45 grados el resultado avisa de ángulo bajo. Por debajo de 30 grados dice no izar. Si las dos alturas del gancho difieren en más de un 5 %, la carga colgará inclinada y el resultado lo indica.

## Ejemplo resuelto

Una carga de 4000 kg cuelga de 2 ramales. Los puntos de izaje están a 2 m de distancia, en -1 m y +1 m. El centro de gravedad está en -0,5 m. Los ramales miden 2,06 m y 2,5 m. El límite es de 3000 kg por ramal.

1. Reparto izquierdo = (1 - (-0,5)) / 2 = 0,75. Reparto derecho = 0,25.
2. Alcance izquierdo 0,5 m, altura del gancho 2,0 m, ángulo 76 grados.
3. Alcance derecho 1,5 m, altura del gancho 2,0 m, ángulo 53 grados.
4. Tensión izquierda = 0,75 x 4000 / sen(76) = 3092 kg, es decir, el 103 % de 3000 kg.
5. Tensión derecha = 0,25 x 4000 / sen(53) = 1250 kg, o el 42 %.

El ramal corto carga casi 2,5 veces la tensión del largo y supera su límite. Dos ramales dimensionados para la mitad de la carga cada uno no bastarían.

## Qué deja fuera la calculadora

La app maneja más que una línea de dos puntos de izaje.

- Triángulos de 3 ramales y rectángulos de 4 ramales, con el desplazamiento del centro de gravedad en las dos direcciones.
- La regla que cuenta 4 ramales como 3, aplicada sobre los repartos de una carga rígida sobre cuatro ramales igual de rígidos.
- Tamaños de eslinga y factores de reducción de las tablas de ASME B30.9 y EN 13414, para elegir un tamaño en lugar de escribir un límite.
- Planes guardados y exportación a PDF.

Fuente: ASME B30.9, Slings, y EN 13414-1, eslingas de cable de acero. La calculadora ayuda a planificar. Una persona competente debe revisar el izaje en obra.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/es/unequal-leg-sling-calculator/
