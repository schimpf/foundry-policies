# Voc en frío: calculadora de corrección por temperatura

> Calcula la tensión Voc en frío a tu temperatura mínima de diseño y comprueba el string frente a la tensión máxima de entrada del inversor.

- Web: https://apps.schimpf.es/solar-string-voltage-check/es/cold-voc-temperature-correction-calculator/
- App: String Check: Calculadora PV, https://apps.schimpf.es/solar-string-voltage-check/es/index.md
Las fichas técnicas dan la Voc a 25 °C. La tensión sube cuando las células se enfrían, así que el string se comprueba a la temperatura más baja para la que diseñas.

## Cómo se calcula

Voc en frío por módulo = Voc × (1 + coeficiente de Voc / 100 × (Tmin − 25))

El coeficiente va en %/°C y es negativo en los módulos de silicio. Tmin es la temperatura ambiente mínima de diseño en °C. El valor del string es el número de módulos por la Voc en frío. El string pasa si es igual o menor que la tensión máxima de entrada del inversor. Un string que cae justo en el límite pasa.

Dos reglas cambian el factor:

- Sin coeficiente de Voc, el modo NEC 690.7 usa la tabla 690.7(A) de NFPA 70, National Electrical Code, edición 2020. La tabla termina en -40 °C.
- El modo IEC multiplica el valor corregido por 1 + margen de seguridad / 100.

## Ejemplo resuelto

Voc del módulo 49,8 V, coeficiente -0,25 %/°C, Tmin -20 °C, 18 módulos, inversor con máximo de 1000 V.

- Factor = 1 + (-0,25 / 100) × (-20 − 25) = 1,1125
- Voc en frío por módulo = 49,8 × 1,1125 = 55,40 V
- String = 18 × 55,40 = 997,25 V
- Margen = unos 2,8 V (0,28 %)

El string pasa con poco margen. Con un módulo 19 el valor es 1052,65 V, por encima del límite. El máximo para este módulo es 18.

## Lo que la calculadora no incluye

La Voc en frío es una de las tres comprobaciones del string. La app también hace:

- Vmp en frío frente al máximo de la ventana MPPT
- Vmp en caliente frente al mínimo de la ventana MPPT, con la temperatura ambiente más el aumento de celda
- El mínimo y el máximo de módulos por string
- Un informe PDF con cada valor, límite y margen

Usa la temperatura más baja que acepte tu autoridad y el coeficiente de la ficha técnica del modelo exacto de módulo.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/es/cold-voc-temperature-correction-calculator/
