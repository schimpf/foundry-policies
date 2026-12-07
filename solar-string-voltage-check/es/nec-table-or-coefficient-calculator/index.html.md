# NEC 690.7: tabla o coeficiente de Voc en frío

> Compara el cálculo de strings NEC 690.7 con la tabla 690.7(A) y con el coeficiente Voc de la ficha: cuántos módulos permite cada método.

- Web: https://apps.schimpf.es/solar-string-voltage-check/es/nec-table-or-coefficient-calculator/
- App: String Check: Calculadora PV, https://apps.schimpf.es/solar-string-voltage-check/es/index.md
La NEC 690.7 permite corregir la Voc para el frío de dos formas. Las dos dan valores distintos de Voc en frío, y la diferencia puede costar un módulo en el string.

Fuente: NFPA 70, National Electrical Code, edición 2020, sección 690.7(A). La numeración y el texto cambian entre ediciones, y las autoridades locales pueden modificarlos.

## Cómo se calcula

- Método del coeficiente: Voc en frío = Voc × (1 + coeficiente / 100 × (Tmin − 25))
- Método de la tabla: Voc en frío = Voc × factor de la tabla 690.7(A) para la temperatura ambiente mínima esperada

La tabla tiene un factor por cada banda de 5 °C, desde 1,02 (24 a 20 °C) hasta 1,25 (-36 a -40 °C). Con una temperatura con decimales se usa la fila más fría. La tabla vale para módulos de silicio cristalino y multicristalino y termina en -40 °C.

Con cada método, el máximo de módulos por Voc es la tensión máxima de entrada del inversor dividida por la Voc en frío, redondeado hacia abajo.

## Ejemplo resuelto

Voc del módulo 45 V, coeficiente -0,26 %/°C, Tmin -20 °C, inversor con máximo de 1000 V.

| Método | Factor | Voc en frío por módulo | Máximo de módulos |
|---|---|---|---|
| Coeficiente | 1,117 | 50,27 V | 19 |
| Tabla 690.7(A) | 1,18 | 53,10 V | 18 |

La tabla da 2,84 V más por módulo. Con 19 módulos son 1008,9 V frente a 955,0 V, así que el método de la tabla rechaza el módulo 19.

## Lo que la calculadora no incluye

La app usa el coeficiente de la ficha técnica cuando el módulo lo tiene y recurre a la tabla solo cuando falta el coeficiente de Voc. También incluye:

- Vmp en frío y Vmp en caliente frente a la ventana MPPT
- Modo IEC con un margen de seguridad opcional sobre la Voc en frío
- Mínimo y máximo de módulos por string para cada entrada MPPT
- Un informe PDF con cada valor, límite y margen

Pregunta a la autoridad de tu proyecto qué método acepta.

An interactive calculator is on the web page: https://apps.schimpf.es/solar-string-voltage-check/es/nec-table-or-coefficient-calculator/
