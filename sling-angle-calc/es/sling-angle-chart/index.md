# Calculadora de ángulo de eslinga y tabla de tensión

> Tabla de tensión por ángulo de eslinga para izajes de 2, 3 y 4 ramales, con la fórmula y un ejemplo resuelto. Ángulos respecto a la horizontal.

- Web: https://apps.schimpf.es/sling-angle-calc/es/sling-angle-chart/
- App: Slingr: Calculadora Eslingas, https://apps.schimpf.es/sling-angle-calc/es/index.md
Una calculadora de ángulo de eslinga muestra qué fuerza carga cada ramal cuando los ramales no están verticales. Cuanto más plano el ramal, más tensión soporta. Esta página trae la tabla, la fórmula que hay detrás y un ejemplo resuelto.

## Qué ángulo usa la tabla

El ángulo se mide aquí respecto a la horizontal, igual que en la app Sling Angle Calc. Un ramal vertical tiene 90 grados. Algunas tablas y etiquetas miden respecto a la vertical. Si tu tabla dice 30 grados respecto a la vertical, son 60 grados respecto a la horizontal.

## Tabla de tensión por ángulo de eslinga

El factor de tensión es 1 dividido entre el seno del ángulo. Indica cuántas veces la parte vertical de la carga tiene que soportar cada ramal.

| Ángulo respecto a la horizontal | Factor de tensión | 2 ramales, por ramal (% de la carga) | 3 o 4 ramales, por ramal (% de la carga) |
|---|---|---|---|
| 90 | 1,000 | 50,0 | 33,3 |
| 75 | 1,035 | 51,8 | 34,5 |
| 60 | 1,155 | 57,7 | 38,5 |
| 50 | 1,305 | 65,3 | 43,5 |
| 45 | 1,414 | 70,7 | 47,1 |
| 40 | 1,556 | 77,8 | 51,9 |
| 30 | 2,000 | 100,0 | 66,7 |

Así se lee la tabla: con 2 ramales a 60 grados, cada ramal carga el 57,7 % del peso. Una carga de 1000 kg pone 577 kg de tensión en cada ramal.

## La fórmula

Para ramales iguales:

**Tensión por ramal = carga / (número de ramales x sen(ángulo))**

La app la usa para 2, 3 y 4 ramales. Una eslinga de cuatro ramales cuenta con 3 ramales que cargan, porque la carga casi nunca se reparte por igual entre cuatro ramales. Es la regla prudente habitual en la práctica de ASME B30.9. Por eso las columnas de 3 y 4 ramales de la tabla son iguales.

Para un solo ramal, o para un ramal que toma un reparto conocido de la carga, vale la misma idea: la parte vertical dividida entre sen(ángulo).

## Ejemplo resuelto

Una carga de 6000 kg cuelga de una eslinga de 4 ramales. Los ramales están a 60 grados respecto a la horizontal.

1. Ramales que cargan: 3.
2. sen(60) = 0,866.
3. Tensión por ramal = 6000 / (3 x 0,866) = 2309 kg.

Una eslinga de cable de acero de 14 mm tiene un límite vertical de 2,1 t (tabla EN 13414 de la app). 2309 kg es el 110 % de 2100 kg, así que no pasa. Una eslinga de 16 mm con 2,75 t da el 84 % y pasa.

Ahora el gruista baja el gancho y el ángulo cae a 45 grados:

- sen(45) = 0,707
- Tensión por ramal = 6000 / (3 x 0,707) = 2828 kg
- En la eslinga de 16 mm es el 103 %. Ya no pasa.

## Límites de ángulo en la app

- Por debajo de 45 grados la app muestra un aviso de ángulo bajo.
- Por debajo de 30 grados el resultado dice NO IZAR, digan lo que digan los demás números. A 30 grados el factor de tensión es 2,0 y sube deprisa: 2,9 a 20 grados y 5,8 a 10 grados.
- El campo del ángulo acepta de 5 a 90 grados. Cualquier otro valor muestra un error bajo el campo.

## Cuando los ramales no son iguales

La tabla supone ramales iguales y una carga que cuelga a nivel. Si el centro de gravedad queda descentrado, los ramales cargan repartos distintos y forman ángulos distintos. Una calculadora de eslinga con ramales desiguales tiene que calcular primero el reparto de cada punto de izaje y después la tensión con el ángulo propio de cada ramal.

La app lo hace en Pro. Con 2 ramales el reparto es una palanca: si los puntos de izaje están en x1 y x2 y el centro de gravedad en cx, el primer ramal carga (x2 - cx) / (x2 - x1) de la carga. El ángulo del ramal sale de su longitud y de la distancia horizontal desde el centro de gravedad hasta el punto de izaje. La [página de la calculadora de tensión de eslinga](../sling-tension-calculator/) tiene un ejemplo resuelto.

## Comprobar con el límite de la eslinga

La tensión dice poco hasta que la comparas con la capacidad de carga de la eslinga que cuelgas. Mira la [guía de capacidad de carga de eslingas](../sling-wll-calculator/) para las tablas y los factores de enganche.

## Fuentes

- ASME B30.9, Slings (American Society of Mechanical Engineers), para la práctica con 4 ramales y las capacidades ASME.
- EN 13414-1, eslingas de cable de acero. Seguridad. Eslingas para usos generales de elevación, para los valores europeos.

Los factores de tensión salen de la trigonometría. Una persona competente debe revisar igualmente cada izaje en obra.

## Úsalo en la app

Sling Angle Calc hace este cálculo en tu móvil sin cobertura. Elige 2, 3 o 4 ramales, introduce la carga y el ángulo, elige la eslinga y muestra la tensión de cada ramal con su estado: OK, Ángulo bajo, Sobre el límite o No izar.
