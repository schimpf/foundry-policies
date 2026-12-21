# Calculadora de factor de recorte y focal equivalente

> Convierte una distancia focal al mismo ángulo de visión en otro sensor, con factores de recorte calculados a partir de la diagonal del sensor.

- Web: https://werkalio.com/lens-field-of-view-calc/es/crop-factor-calculator/
- App: Lens FoV: Profundidad de campo, https://werkalio.com/lens-field-of-view-calc/es/index.md
Un objetivo encuadra una parte distinta de la escena en cada tamaño de sensor. El factor de recorte te dice cuánto, para que puedas comparar un objetivo de 50 mm en formato completo con uno en un sensor menor o mayor.

## Cómo se obtiene el resultado

El factor de recorte compara un sensor con el formato completo por la diagonal:

**factor de recorte = 43,27 mm ÷ diagonal del sensor**

La diagonal es la raíz cuadrada de ancho² + alto². Para el mismo ángulo de visión en un segundo sensor hace falta esta distancia focal:

**nueva distancia focal = distancia focal × factor de recorte del primer sensor ÷ factor de recorte del segundo sensor**

Es el cálculo que usa la app para el factor de recorte de cada sensor de su base de datos.

## Ejemplo resuelto

Un objetivo de 50 mm en formato completo, y quieres la misma vista en APS-C (23,5 × 15,6 mm).

- Diagonal del APS-C: 28,21 mm, así que el factor de recorte es 43,27 ÷ 28,21 = 1,53
- Distancia focal equivalente: 50 × 1,00 ÷ 1,53 = 32,6 mm

Un objetivo de 33 mm en esa cámara APS-C encuadra como uno de 50 mm en formato completo. En sentido contrario, un 50 mm en APS-C encuadra como un 76,7 mm en formato completo. En Micro Cuatro Tercios (factor de recorte 2,0) necesitas 25 mm para la misma vista.

| Sensor | Tamaño | Factor de recorte |
|---|---|---|
| Formato completo | 36 × 24 mm | 1,00 |
| APS-C | 23,5 × 15,6 mm | 1,53 |
| Micro Cuatro Tercios | 17,3 × 13 mm | 2,00 |
| Tipo 1 pulgada | 13,2 × 8,8 mm | 2,73 |

## Qué deja fuera la calculadora

El resultado coincide con el ángulo de visión diagonal. Los sensores con otra proporción, como el 4:3 de Micro Cuatro Tercios, muestran un ángulo horizontal y vertical algo distinto al de un sensor 3:2 con la misma diagonal. La distancia focal equivalente tampoco dice nada de la profundidad de campo ni de la luz. Con el mismo encuadre y el mismo número f, el sensor más pequeño tiene más profundidad de campo.

Lens FoV Calc muestra el factor de recorte y el ángulo horizontal, vertical y diagonal de 63 sensores y 286 objetivos. Puedes añadir un sensor propio con su ancho y alto, y todo funciona sin conexión.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/es/crop-factor-calculator/
