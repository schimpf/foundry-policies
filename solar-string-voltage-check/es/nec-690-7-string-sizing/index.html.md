# NEC 690.7: dimensionado de strings y tabla de Voc

> Factores de corrección de Voc de la NEC 690.7, con la tabla 690.7(A), el método del coeficiente y un ejemplo de cálculo de strings.

- Web: https://apps.schimpf.es/solar-string-voltage-check/es/nec-690-7-string-sizing/
- App: String Check: Calculadora PV, https://apps.schimpf.es/solar-string-voltage-check/es/index.md
La NEC 690.7 fija la tensión máxima de un sistema fotovoltaico. Hay que corregir la Voc del módulo para la temperatura mínima esperada, multiplicarla por el número de módulos en serie y mantener el resultado igual o por debajo de la tensión máxima de entrada del equipo. Esta página lista los factores de corrección y muestra el cálculo para dimensionar strings.

Fuente: NFPA 70, National Electrical Code, edición 2020, sección 690.7(A). La numeración y el texto cambian entre ediciones, y las autoridades locales pueden modificarlos. Consulta la edición que rige en tu jurisdicción. La NEC no se aplica en España. Para proyectos allí, la app ofrece el modo IEC.

## Dos formas de corregir la Voc

1. Coeficiente de la ficha técnica. Si la ficha del módulo da un coeficiente de temperatura de Voc, úsalo con la temperatura ambiente mínima esperada.
2. Tabla 690.7(A). Si el módulo no tiene coeficiente de Voc, multiplica la Voc por el factor de la tabla. La tabla vale para módulos de silicio cristalino y multicristalino.

El método del coeficiente es el más usado porque casi todas las fichas lo incluyen.

## Método del coeficiente

Voc en frío por módulo = Voc × (1 + coeficiente / 100 × (Tmin − 25))

El coeficiente va en %/°C y es negativo. Tmin es la temperatura ambiente mínima esperada en °C.

Ejemplo: Voc 41,5 V, coeficiente -0,27 %/°C, Tmin -10 °C.

- Factor = 1 + (-0,27 / 100) × (-10 − 25) = 1,0945
- Voc en frío = 41,5 × 1,0945 = 45,42 V

## Factores de la tabla 690.7(A)

| Temperatura ambiente mínima esperada (°C) | Factor |
|---|---|
| 24 a 20 | 1,02 |
| 19 a 15 | 1,04 |
| 14 a 10 | 1,06 |
| 9 a 5 | 1,08 |
| 4 a 0 | 1,10 |
| -1 a -5 | 1,12 |
| -6 a -10 | 1,14 |
| -11 a -15 | 1,16 |
| -16 a -20 | 1,18 |
| -21 a -25 | 1,20 |
| -26 a -30 | 1,21 |
| -31 a -35 | 1,23 |
| -36 a -40 | 1,25 |

Con una temperatura con decimales, usa la fila más fría. La tabla termina en -40 °C. Por debajo necesitas el coeficiente del módulo.

Ejemplo: el mismo módulo sin coeficiente, Tmin -10 °C. Factor 1,14, así que la Voc en frío = 41,5 × 1,14 = 47,31 V. Son 1,89 V más por módulo que con el método del coeficiente, porque la tabla es conservadora.

## De la Voc en frío a los módulos por string

Máximo de módulos por string = tensión máxima de entrada del inversor ÷ Voc en frío por módulo, redondeado hacia abajo.

Con un inversor de 600 V y 45,42 V de Voc en frío por módulo: 600 ÷ 45,42 = 13,2, es decir 13 módulos. Con el factor de la tabla: 600 ÷ 47,31 = 12,7, es decir 12 módulos. El método de la tabla cuesta un módulo en este caso.

Este es solo el límite por Voc. El string también tiene que mantener la Vmp en frío por debajo del límite superior de la ventana MPPT y la Vmp en caliente por encima del inferior. Las fórmulas y un ejemplo completo están en la guía de la [calculadora string fotovoltaico](../pv-string-calculator/).

## Comprueba el límite real

- Usa la temperatura más baja que acepte tu autoridad. Algunas usan el mínimo extremo de ASHRAE y otras un récord local.
- Usa la tensión máxima de entrada del inversor para la comprobación de Voc.
- Usa el coeficiente de la ficha técnica del modelo exacto de módulo.
- Redondear hacia abajo es la dirección segura. Un string que cae justo en el límite pasa.

## Calcula strings con NEC 690.7 en la app

String Check: Calculadora PV tiene un modo NEC 690.7. Corrige la Voc en frío con el coeficiente de la ficha. Si un módulo no tiene coeficiente de Voc, usa la tabla 690.7(A) hasta -40 °C. El resultado muestra la Voc en frío frente a la tensión máxima de entrada del inversor con el margen en voltios y en porcentaje, y da el mínimo y el máximo de módulos por string. Fija NEC 690.7 como norma por defecto en Ajustes, o cambia una sola comprobación al modo IEC, que añade un margen de seguridad opcional a la Voc en frío.

La app es una ayuda de cálculo. Compara sus valores con la ficha técnica del módulo y con la normativa que se aplique a tu proyecto.
