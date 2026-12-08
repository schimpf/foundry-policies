# Calculadora de tensión de eslinga: 2, 3 y 4 ramales

> Calcula la tensión de eslinga por ramal en una eslinga de cuatro ramales o con ramales desiguales. Ejemplos resueltos y una calculadora pequeña.

- Web: https://apps.schimpf.es/sling-angle-calc/es/sling-tension-calculator/
- App: Slingr: Calculadora Eslingas, https://apps.schimpf.es/sling-angle-calc/es/index.md
Esta página calcula la tensión de cada ramal de una eslinga de izaje y la compara con el límite de la eslinga. Usa las mismas fórmulas que la app Sling Angle Calc.

## Calculadora de tensión de eslinga

Introduce la carga, el número de ramales, el ángulo respecto a la horizontal y el límite de un ramal (la capacidad de carga, WLL, de tu enganche). Los valores van en kg.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/es/sling-tension-calculator/

La calculadora trabaja con ramales iguales. Los ramales desiguales y la carga descentrada se tratan más abajo.

## Ramales iguales: la fórmula

**Tensión por ramal = carga / (ramales que cargan x sen(ángulo))**

- El ángulo se mide respecto a la horizontal. Un ramal vertical tiene 90 grados.
- Las eslingas de 2 y 3 ramales cuentan todos sus ramales.
- Una eslinga de 4 ramales cuenta con 3 ramales que cargan. Es la regla prudente de la práctica de ASME B30.9, y la app la aplica siempre.
- La carga es el peso completo, más el factor de impacto que añadas.

El ramal pasa cuando su tensión es igual o menor que su límite. El porcentaje de la app es la tensión dividida entre el límite.

## Ejemplo de eslinga de cuatro ramales

Una carga de 3000 kg se iza con una eslinga de cadena de 4 ramales, grado 80, a 60 grados respecto a la horizontal.

1. Ramales que cargan: 3.
2. sen(60) = 0,866.
3. Tensión por ramal = 3000 / (3 x 0,866) = 1155 kg.

Comparación con la tabla EN de cadena grado 8 de la app, enganche vertical:

| Tamaño de cadena | WLL | Tensión como % de la WLL | Resultado |
|---|---|---|---|
| 6 mm | 1,12 t | 103 % | Sobre el límite |
| 7 mm | 1,5 t | 77 % | OK |
| 8 mm | 2,0 t | 58 % | OK |

La cadena de 6 mm supera su límite en un 3 %. La de 7 mm es la más pequeña que pasa.

## Avisos con ángulos bajos

- Por debajo de 45 grados la app avisa de ángulo bajo.
- Por debajo de 30 grados la app dice NO IZAR. Un ramal a 30 grados carga el doble de su parte vertical, y el valor crece deprisa por debajo.
- La tarjeta de resultado nombra el ramal más cargado y su porcentaje del límite. Los detalles listan cada ramal.

## Calculadora de eslinga con ramales desiguales

Con ramales desiguales, o con un centro de gravedad que no está en el medio, cada ramal tiene su propio reparto de la carga y su propio ángulo. La fórmula por ramal pasa a ser:

**Tensión = reparto x carga x factor de impacto / sen(ángulo del ramal)**

Con 2 ramales el reparto sale de un equilibrio de palanca. Para puntos de izaje en x1 y x2 y un centro de gravedad en cx:

- Reparto del ramal 1 = (x2 - cx) / (x2 - x1)
- Reparto del ramal 2 = 1 menos ese valor

El gancho queda justo sobre el centro de gravedad. El ángulo del ramal sale de su longitud L y del alcance horizontal r desde el centro de gravedad hasta el punto de izaje: la altura del gancho es la raíz cuadrada de L al cuadrado menos r al cuadrado, y el ángulo es el arcoseno de la altura dividida entre L.

### Ejemplo resuelto

Una carga de 4000 kg cuelga de 2 ramales. Los puntos de izaje están a 2 m de distancia, en -1 m y +1 m. El centro de gravedad está en -0,5 m, más cerca del punto izquierdo. El gancho está 2 m por encima de los puntos de izaje.

1. Reparto izquierdo = (1 - (-0,5)) / 2 = 0,75. Reparto derecho = 0,25.
2. Alcance izquierdo 0,5 m, así que el ramal izquierdo mide 2,06 m y forma 76 grados.
3. Alcance derecho 1,5 m, así que el ramal derecho mide 2,5 m y forma 53 grados.
4. Tensión izquierda = 0,75 x 4000 / sen(76) = 3092 kg.
5. Tensión derecha = 0,25 x 4000 / sen(53) = 1250 kg.

El ramal corto carga casi 2,5 veces la tensión del largo. Dimensionar ambos ramales para 2000 kg no sería seguro.

En Sling Angle Calc, Pro resuelve esto para 2, 3 y 4 ramales. Con 4 ramales los repartos no se pueden obtener solo con el equilibrio, así que la app supone una carga rígida sobre cuatro ramales igual de rígidos y después aplica la regla de 4 ramales como 3. Si las longitudes de los ramales no coinciden en una misma altura del gancho, la app avisa de que la carga se inclinará.

## Factor de impacto

Pro también admite un factor de impacto de 1,00 a 3,00. Multiplica la carga antes del cálculo. Un factor de 1,5 en el primer ejemplo sube 1155 kg a 1732 kg por ramal.

## Comprobar el tamaño de la eslinga

El límite que introduces arriba sale de la etiqueta de la eslinga o de la tabla. La [guía de capacidad de carga de eslingas](../sling-wll-calculator/) explica cómo lo cambian el lazo corredizo y la canasta. Para ver rápido el factor de tensión con un ángulo, usa la [tabla de tensión por ángulo de eslinga](../sling-angle-chart/).

## Fuentes

- ASME B30.9, Slings (ASME), para la práctica con 4 ramales.
- EN 818-4, cadenas de eslabón corto para elevación. Seguridad. Eslingas de cadena. Grado 8, para los límites de cadena mostrados.

La calculadora ayuda a planificar. Una persona competente debe revisar el izaje en obra.
