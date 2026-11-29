# Calculadora de tensión arterial media para tu informe

> Calcula la media de tus mediciones de tensión arterial para el informe: mínima, máxima y categoría AHA, con la fórmula y un ejemplo resuelto.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/es/average-blood-pressure-calculator/
- App: BP: Informe tensión arterial, https://apps.schimpf.es/health-connect-pdf-reports/es/index.md
Al médico suele interesarle la media de varias mediciones de tensión arterial tomadas en casa. Esta página ofrece una calculadora sencilla para una lista de mediciones. Después explica la fórmula y un ejemplo resuelto, para que puedas comprobar el resultado a mano.

## Calculadora

Escribe una medición por línea como sistólica/diastólica, por ejemplo `122/78`. Nada de lo que escribes sale de tu navegador.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/es/average-blood-pressure-calculator/

## La fórmula

La sistólica y la diastólica se promedian por separado.

- Sistólica media = suma de todos los valores sistólicos ÷ número de mediciones
- Diastólica media = suma de todos los valores diastólicos ÷ número de mediciones

Cada resultado se redondea al número entero más cercano, y 0,5 se redondea hacia arriba. La medición mínima y la máxima son las que tienen el valor sistólico más bajo y más alto. Si dos mediciones tienen el mismo valor sistólico, decide el valor diastólico.

Después la media se coloca en una categoría con los límites de la AHA.

| Categoría | Sistólica | | Diastólica |
|---|---|---|---|
| Normal | menos de 120 | y | menos de 80 |
| Elevada | 120–129 | y | menos de 80 |
| Etapa 1 | 130–139 | o | 80–89 |
| Etapa 2 | 140 o más | o | 90 o más |
| Por encima de 180/120 | más de 180 | y/o | más de 120 |

Fuente: Whelton PK, et al. *2017 ACC/AHA/AAPA/ABC/ACPM/AGS/APhA/ASH/ASPC/NMA/PCNA Guideline for the Prevention, Detection, Evaluation, and Management of High Blood Pressure in Adults*. Hypertension, 2018; 71(6): e13–e115.

Los valores van en mmHg, como en tu tensiómetro. Las guías europeas (ESC/ESH), que se usan en España, ponen otros nombres a los grados. La app y la calculadora usan los límites de la AHA de la tabla.

## Ejemplo resuelto

Siete mediciones de la mañana durante una semana:

| Día | Medición |
|---|---|
| Lunes | 128/82 |
| Martes | 122/78 |
| Miércoles | 135/85 |
| Jueves | 126/80 |
| Viernes | 131/84 |
| Sábado | 120/76 |
| Domingo | 124/79 |

### Paso 1: sumar los valores sistólicos

128 + 122 + 135 + 126 + 131 + 120 + 124 = 886

### Paso 2: sumar los valores diastólicos

82 + 78 + 85 + 80 + 84 + 76 + 79 = 564

### Paso 3: dividir entre el número de mediciones

- 886 ÷ 7 = 126,57, que se redondea a 127
- 564 ÷ 7 = 80,57, que se redondea a 81

La media es 127/81.

### Paso 4: buscar la mínima y la máxima

- Sistólica más baja: 120/76
- Sistólica más alta: 135/85

### Paso 5: colocar la media en una categoría

La sistólica 127 está en la fila 120–129. La diastólica 81 está en la fila 80–89. Los dos números apuntan a filas distintas, así que gana la más alta: Etapa 1.

La misma semana habría quedado en Elevada si la diastólica media hubiera sido 79 o menos. Uno o dos puntos pueden mover una media al otro lado de un límite. Mira la lista completa y no solo la media.

## Categoría de la media y categoría de cada medición

La calculadora promedia primero los números y asigna la categoría después. También puedes clasificar cada medición por separado. En el ejemplo:

- Etapa 1: 128/82, 135/85, 126/80, 131/84 (4 mediciones)
- Elevada: 122/78, 120/76, 124/79 (3 mediciones)
- Normal, Etapa 2 y Por encima de 180/120: 0 mediciones

La categoría de la media y el recuento por categoría pueden diferir. Los dos datos sirven para enseñárselos al médico.

## Consejos para una media útil

- Mide durante varios días.
- Usa el mismo brazo, el mismo tensiómetro y una hora del día parecida.
- Incluye todas las mediciones válidas. Si quitas las altas, la media no sirve para nada.
- No mezcles mediciones de aparatos distintos sin anotarlo. Los tensiómetros pueden diferir en unos mmHg.

Una calculadora no puede decidir si un número es un problema para ti. Lleva la lista y la media a tu médico.

## Exportar la tensión arterial de Health Connect a un informe

La app para Android Health Connect PDF Reports hace este trabajo con las mediciones de tensión arterial guardadas en Health Connect. Su página de resumen muestra la tensión arterial media, mínima y máxima, la tendencia de la frecuencia cardíaca en reposo, la duración media del sueño y cuántas mediciones caen en cada categoría AHA. Las páginas de detalle listan cada medición con su hora y la app de origen. La media usa el mismo método de arriba: sistólica y diastólica promediadas por separado y redondeadas a números enteros. Las mediciones que dos apps registraron para el mismo suceso se unen antes y cuentan una sola vez.

También puedes añadir una medición a mano en la app. Se guarda en Health Connect. La app solo muestra valores registrados y no da diagnósticos ni consejos médicos. La interfaz y los nombres de categoría del PDF están en inglés.

Consulta también: [Tabla de categorías de tensión arterial](../blood-pressure-categories-chart/) y [Health Connect PDF: exportar un informe de tensión arterial](../health-connect-blood-pressure-pdf/).
