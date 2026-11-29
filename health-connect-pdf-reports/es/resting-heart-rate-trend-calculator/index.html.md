# Calculadora de frecuencia cardíaca en reposo y tendencia

> Compara tu frecuencia cardíaca en reposo de los primeros y últimos 7 días de un informe y mira el cambio en lpm, igual que lo calcula la app.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/es/resting-heart-rate-trend-calculator/
- App: BP: Informe tensión arterial, https://apps.schimpf.es/health-connect-pdf-reports/es/index.md
## Cómo se calcula la tendencia

La calculadora compara dos ventanas cortas de un informe: los primeros 7 días y los últimos 7 días. Cada ventana recibe un número, la media de las frecuencias en reposo diarias que contiene, redondeada a lpm enteros (la app y el PDF muestran la unidad como bpm). La tendencia es la última media menos la primera media.

- Un cambio negativo significa que la frecuencia en reposo fue más baja al final.
- Un cambio positivo significa que fue más alta al final.
- Los días sin valor en reposo se dejan fuera de la media y no cuentan como cero.

Las ventanas no pueden solaparse. Un informe necesita al menos 14 días para una tendencia, así que un informe de 7 días no la muestra.

## Ejemplo resuelto

Un informe de 30 días. Los primeros 7 días tienen frecuencias en reposo de 64, 63, 65, 62, 64, 63 y 66 lpm. Los últimos 7 días tienen 61, 62, 60, 63, 61, 62 y 60 lpm.

| Ventana | Suma | Días | Media | Redondeada |
|---|---|---|---|---|
| Primeros 7 días | 447 | 7 | 63,86 | 64 lpm |
| Últimos 7 días | 429 | 7 | 61,29 | 61 lpm |

Cambio: 61 menos 64 es -3 lpm. El redondeo ocurre antes de la resta, así que el resultado siempre es un número entero.

## Lo que la calculadora no cubre

Tú escribes los valores diarios a mano. La app Health Connect PDF Reports los lee de Health Connect, toma la frecuencia en reposo de cada día y une los duplicados cuando dos apps escribieron el mismo día. Además muestra:

- la frecuencia cardíaca mínima, máxima y media de cada día
- la media en reposo de todo el periodo
- un gráfico de tendencia en el informe de frecuencia cardíaca
- tensión arterial y sueño en el mismo PDF, si los seleccionas

La app solo muestra valores registrados. No da diagnósticos ni consejos. Un cambio de unos pocos lpm puede deberse a una enfermedad, la cafeína, el entrenamiento, el estrés o un reloj nuevo. Lleva el informe a tu médico y deja que lo interprete.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/es/resting-heart-rate-trend-calculator/
