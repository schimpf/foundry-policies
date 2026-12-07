# Calculadora string fotovoltaico: Voc, Vmp y MPPT

> Calcula Voc en frío, Vmp en caliente y módulos por string para tu inversor, con fórmulas y un ejemplo. Comprueba la tensión de string solar aquí.

- Web: https://apps.schimpf.es/solar-string-voltage-check/es/pv-string-calculator/
- App: String Check: Calculadora PV, https://apps.schimpf.es/solar-string-voltage-check/es/index.md
Una calculadora de string fotovoltaico comprueba si un número de módulos en serie se mantiene dentro de los límites de tensión del inversor a tus temperaturas de diseño más fría y más cálida. Esta página muestra las tres comprobaciones, las fórmulas, un ejemplo resuelto y una calculadora que puedes usar aquí mismo.

## Las tres comprobaciones de tensión del string

Las fichas técnicas dan Voc y Vmp a 25 °C (STC). La tensión sube con las células frías y baja con las calientes, así que un string se comprueba en los dos extremos.

| Comprobación | Valor | Límite | Pasa cuando |
|---|---|---|---|
| Voc en frío | Voc a la temperatura mínima de diseño, por módulos | Tensión máxima de entrada del inversor | El valor es igual o menor que el límite |
| Vmp en frío | Vmp a la temperatura mínima de diseño, por módulos | Límite superior de la ventana MPPT | El valor es igual o menor que el límite |
| Vmp en caliente | Vmp a la temperatura máxima de celda, por módulos | Límite inferior de la ventana MPPT | El valor es igual o mayor que el límite |

El margen es la distancia al límite en voltios. El margen en porcentaje es esa distancia dividida por el límite. Un margen negativo no pasa.

## Fórmulas

Los coeficientes de temperatura van en %/°C y son negativos en los módulos de silicio.

1. Voc corregida por temperatura (Voc en frío por módulo) = Voc × (1 + coeficiente de Voc / 100 × (Tmin − 25))
2. Vmp en frío por módulo = Vmp × (1 + coeficiente de Vmp / 100 × (Tmin − 25))
3. Vmp en caliente por módulo = Vmp × (1 + coeficiente de Vmp / 100 × (Tmax + aumento de celda − 25))
4. Valor del string = módulos por string × el valor por módulo

Tmin es la temperatura ambiente mínima de diseño. Tmax es la temperatura ambiente máxima. El aumento de celda indica cuánto más calientes están las células que el aire. La app parte de un rango de diseño de -10 a 40 °C y un aumento de celda de 30 °C. Cambia los tres valores según tu emplazamiento.

Si la ficha no trae coeficiente de Voc, el modo NEC 690.7 usa en su lugar la tabla de corrección. Consulta el [dimensionado de strings NEC 690.7](../nec-690-7-string-sizing/). El modo IEC multiplica la Voc corregida por 1 + margen de seguridad / 100.

## Máximo y mínimo de módulos por string

Cada límite da una cota.

- Máximo por Voc = tensión máxima de entrada del inversor ÷ Voc en frío por módulo, redondeado hacia abajo
- Máximo por Vmp = límite superior de la ventana MPPT ÷ Vmp en frío por módulo, redondeado hacia abajo
- Mínimo = límite inferior de la ventana MPPT ÷ Vmp en caliente por módulo, redondeado hacia arriba

El máximo de módulos por string es el menor de los dos máximos. Si el mínimo es mayor que el máximo, ninguna longitud de string encaja con este módulo e inversor.

## Ejemplo resuelto

Módulo: Voc 41,5 V, Vmp 34,5 V, coeficiente de Voc -0,27 %/°C, coeficiente de Vmp -0,34 %/°C.
Inversor: entrada máxima 600 V, ventana MPPT de 200 a 500 V.
Diseño: -10 °C a 40 °C, aumento de celda 30 °C.

1. Factor de Voc en frío = 1 + (-0,27 / 100) × (-10 − 25) = 1,0945. Voc en frío por módulo = 41,5 × 1,0945 = 45,42 V.
2. Factor de Vmp en frío = 1 + (-0,34 / 100) × (-35) = 1,119. Vmp en frío por módulo = 34,5 × 1,119 = 38,61 V.
3. Factor de Vmp en caliente = 1 + (-0,34 / 100) × (40 + 30 − 25) = 0,847. Vmp en caliente por módulo = 34,5 × 0,847 = 29,22 V.
4. Máximo por Voc = 600 ÷ 45,42 = 13,2, es decir 13.
5. Máximo por Vmp = 500 ÷ 38,61 = 12,95, es decir 12.
6. Mínimo = 200 ÷ 29,22 = 6,84, es decir 7.

Los strings válidos tienen de 7 a 12 módulos. Aquí la Vmp en frío marca el límite superior.

Resultado con 12 módulos:

| Comprobación | Valor | Límite | Margen |
|---|---|---|---|
| Voc en frío | 545,06 V | 600 V | 54,94 V (9,16 %) |
| Vmp en frío | 463,27 V | 500 V | 36,73 V (7,35 %) |
| Vmp en caliente | 350,66 V | 200 V | 150,66 V (75,33 %) |

Con 13 módulos, la Vmp en frío es 501,87 V. Son 1,87 V por encima del límite MPPT, así que la comprobación suspende aunque la Voc en frío todavía pasa.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/es/pv-string-calculator/

## Haz la misma comprobación en la app

String Check: Calculadora PV hace estas tres comprobaciones para cada entrada MPPT. Eliges un módulo y un inversor, fijas los módulos por string y lees aprobado o suspenso con el margen en voltios y en porcentaje. La app muestra el mínimo y el máximo de módulos por string, y Aplicar pone cada entrada MPPT en una longitud válida. Si ninguna longitud encaja, el resultado nombra el límite que lo impide.

- Hasta 60 módulos por string y 20 strings en paralelo por entrada MPPT
- Modos NEC 690.7 e IEC, que fijas una vez en Ajustes o cambias en cada comprobación
- Módulos e inversores incluidos, y entradas propias con Voc, Vmp, Isc, Imp, coeficientes y rango MPPT
- Informe PDF con cada valor, límite y margen
- Funciona sin conexión y sin cuenta

Los valores incluidos son valores típicos de ficha técnica. Compáralos con la ficha del modelo exacto y con tu normativa eléctrica local antes de instalar.
