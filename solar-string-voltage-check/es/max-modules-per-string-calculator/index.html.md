# Módulos por string: calculadora de máximo y mínimo

> Calcula el mínimo y el máximo de módulos por string con Voc en frío, Vmp en frío y Vmp en caliente. Comprueba la ventana MPPT, con ejemplo.

- Web: https://apps.schimpf.es/solar-string-voltage-check/es/max-modules-per-string-calculator/
- App: String Check: Calculadora PV, https://apps.schimpf.es/solar-string-voltage-check/es/index.md
La calculadora da un rango. El máximo sale de los dos límites superiores y el mínimo del límite inferior de la ventana MPPT.

## Cómo se calcula

Cada valor del módulo se corrige por temperatura con los coeficientes de la ficha técnica (en %/°C).

- Voc en frío = Voc × (1 + coeficiente de Voc / 100 × (Tmin − 25))
- Vmp en frío = Vmp × (1 + coeficiente de Vmp / 100 × (Tmin − 25))
- Vmp en caliente = Vmp × (1 + coeficiente de Vmp / 100 × (Tmax + aumento de celda − 25))

Cada límite da una cota.

- Máximo por Voc = tensión máxima de entrada del inversor ÷ Voc en frío, redondeado hacia abajo
- Máximo por Vmp = límite superior de la ventana MPPT ÷ Vmp en frío, redondeado hacia abajo
- Mínimo = límite inferior de la ventana MPPT ÷ Vmp en caliente, redondeado hacia arriba

El máximo de módulos por string es el menor de los dos máximos. Si el mínimo es mayor, no hay longitud válida. Si la ficha no trae coeficiente de Voc, el modo NEC 690.7 usa la tabla 690.7(A) de NFPA 70, National Electrical Code, edición 2020. El modo IEC multiplica la Voc en frío por 1 + margen de seguridad / 100.

## Ejemplo resuelto

Módulo: Voc 37 V, Vmp 31 V, coeficiente de Voc -0,28 %/°C, coeficiente de Vmp -0,35 %/°C. Inversor: máximo 1000 V, ventana MPPT de 250 a 800 V. Rango de diseño de -15 a 35 °C, aumento de celda 30 °C.

- Voc en frío = 37 × 1,112 = 41,14 V, así que 1000 ÷ 41,14 = 24,3, es decir 24 módulos
- Vmp en frío = 31 × 1,14 = 35,34 V, así que 800 ÷ 35,34 = 22,6, es decir 22 módulos
- Vmp en caliente = 31 × 0,86 = 26,66 V, así que 250 ÷ 26,66 = 9,4, es decir 10 módulos

Los strings válidos tienen de 10 a 22 módulos. La Vmp en frío marca el máximo. Con 22 módulos la Vmp en frío es 777,48 V, 22,52 V por debajo del límite. Con 23 módulos es 812,82 V y no pasa.

## Lo que la calculadora no incluye

Comprueba un tipo de módulo con un inversor. La app también incluye:

- Aprobado o suspenso con el margen en voltios y en porcentaje para cada entrada MPPT
- Varias entradas MPPT, cada una con sus módulos y strings
- Módulos e inversores incluidos, y entradas propias
- Un informe PDF con cada valor, límite y margen

Compara el resultado con las fichas técnicas de los modelos exactos y con la normativa que se aplique a tu proyecto.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/es/max-modules-per-string-calculator/
