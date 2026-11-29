# Alertas de ventas: porcentaje sobre la media de 7 días

> Cómo se calcula una alerta de ventas para instalaciones e ingresos frente a la media de 7 días, con ejemplo resuelto, valores por defecto y calculadora.

- Web: https://apps.schimpf.es/android-developer-manager/es/sales-spike-alerts-percent-formula/
- App: Dev: Estadísticas Play Console, https://apps.schimpf.es/android-developer-manager/es/index.md
## Qué comprueba una alerta de ventas

Una alerta de ventas te avisa cuando las instalaciones o los ingresos netos de una app se disparan por encima de lo normal. Normal significa aquí la media de los 7 días anteriores. Developer Manager hace esta comprobación después de cada sincronización, por separado para instalaciones y para ingresos netos, en cada app.

Sirve como control de ventas de tu app porque un pico suele ser la primera señal de una mención, de una función o de un cambio en la tienda, y puedes reaccionar el mismo día.

## La fórmula

Para el día más reciente del informe:

1. Toma los 7 días anteriores.
2. Suma sus valores y divide entre 7. Los días sin datos cuentan como 0.
3. Porcentaje del pico = (hoy menos la media) dividido entre la media por 100, redondeado a un porcentaje entero.
4. La alerta salta cuando el porcentaje del pico es al menos tu umbral.

Dos reglas protegen contra falsas alarmas:

- Al menos 3 de los 7 días anteriores deben tener datos. Con menos historial la app no juzga.
- Si la media es 0 no hay base de comparación, así que no salta ninguna alerta.

Los ingresos se comparan en neto (después de impuestos y comisión), de modo que los reembolsos y la comisión de servicio ya están dentro de las cifras. Ese cálculo está en [ingresos netos tras las comisiones de Play](../app-revenue-tracker-net-revenue/).

## Ejemplo resuelto

Instalaciones de una app en los 7 días anteriores al día más reciente del informe:

| Día | Instalaciones |
|---|---|
| 1 | 20 |
| 2 | 24 |
| 3 | 18 |
| 4 | 22 |
| 5 | 26 |
| 6 | 20 |
| 7 | 22 |

El total es 152, así que la media es 152 / 7 = 21,7. El día más reciente tiene 40 instalaciones.

Porcentaje del pico = (40 - 21,7) / 21,7 x 100 = 84 por ciento.

Con el umbral por defecto de 50 por ciento, la alerta salta. Con un umbral de 100 por ciento no.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/android-developer-manager/es/sales-spike-alerts-percent-formula/

Deja un día vacío cuando el informe no tenga fila para él.

## Ajustes

| Ajuste | Por defecto | Rango |
|---|---|---|
| Umbral de pico | 50 por ciento | de 10 a 500 por ciento |
| Tiempo de espera | 12 horas | de 1 a 72 horas |
| Alertas de ventas | activadas | activadas o desactivadas |

Un umbral bajo va bien con una app de cifras diarias estables. Una app con 2 instalaciones casi todos los días sube un 100 por ciento con 4 instalaciones, así que un umbral más alto mantiene las alertas útiles.

## Tiempo de espera

Una alerta salta una vez por fecha de informe. Después de saltar, la misma clase de alerta para la misma app espera a que pase el tiempo de espera y exista un día de informe más reciente. Repetir la comprobación con los mismos datos nunca envía un segundo mensaje.

## Las alertas llegan agrupadas

Las alertas de una sincronización llegan como una sola notificación de resumen en lugar de un mensaje por app. También puedes elegir un resumen, una notificación cada hora o cada día a la hora que elijas. Las notificaciones ocultan los importes en la pantalla de bloqueo.

## Elegir un umbral

Mira las cifras diarias de tu app con más movimiento durante un mes normal. Si las instalaciones oscilan entre 40 y 60 con una media de 50, un día con 75 está un 50 por ciento por encima de la media y ya es un día fuerte, así que el valor por defecto encaja. Si una app está en 5 instalaciones al día, 8 instalaciones son un 60 por ciento sobre la media, es decir, solo tres instalaciones más. Sube el umbral en las apps pequeñas, por ejemplo a 150 o 200 por ciento, y deja el valor por defecto en las apps con volumen estable.

Los picos de instalaciones y de ingresos usan el mismo umbral, pero se juzgan con su propio historial. Un día con muchas instalaciones e ingresos normales avisa solo de las instalaciones.

## Momento de los informes

Google actualiza los informes más o menos una vez al día, y la app sincroniza cada hora. El día más reciente puede estar incompleto cuando aparece por primera vez, así que una alerta de ventas refleja el informe tal como Google lo había publicado en ese momento.

## Alertas de fallos y de tasa de ANR

Las alertas de ventas cubren instalaciones e ingresos. La estabilidad tiene sus propias alertas. Lee [los límites de fallos y tasa de ANR en Google Play](../crash-and-anr-rate-alerts-play-limits/) para ver los umbrales.

## Recibe las alertas en tu móvil

Developer Manager es una app de estadísticas Play Console con panel de ingresos de tus apps, seguimiento de instalaciones y alertas de ventas para todas tus apps en un solo sitio. Fija el porcentaje y el tiempo de espera en Ajustes, y la app hace las comprobaciones después de cada sincronización.
