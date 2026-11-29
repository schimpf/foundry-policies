# Ingresos netos: estadísticas Play Console tras comisiones

> Calcula los ingresos netos de tu app en Google Play tras impuestos, comisión y cambio de moneda, con ejemplo resuelto y calculadora.

- Web: https://apps.schimpf.es/android-developer-manager/es/app-revenue-tracker-net-revenue/
- App: Dev: Estadísticas Play Console, https://apps.schimpf.es/android-developer-manager/es/index.md
## Qué son los ingresos netos de una app de Google Play

El informe de ventas de Play Console lista cada pedido con el importe que pagó el comprador. Tú no te quedas con todo ese importe. Primero salen los impuestos, después la comisión de servicio de Google, y el resto llega en tu moneda de pago.

Un panel de ingresos de tus apps debe mostrar la última cifra. Developer Manager lo hace con cada app de tu cuenta: a cada venta se le restan impuestos y comisión, y luego la app la convierte a la moneda que elegiste. Los ingresos netos de la app son lo que queda después de ambos.

## La fórmula

Por app, por día y por moneda de venta, la app suma los pedidos y los reembolsos del día y calcula:

1. Neto de impuestos = importe cobrado menos impuestos cobrados.
2. Comisión de servicio = neto de impuestos por 15 por ciento, redondeada a la unidad menor de la moneda (redondeo al par).
3. Ingresos netos = neto de impuestos menos comisión de servicio.
4. Ingresos netos convertidos = ingresos netos por el tipo de cambio de referencia del Banco Central Europeo del día de la venta.

El informe de ventas no tiene columna de comisión, así que el 15 por ciento es una estimación. Es la comisión de servicio de Play para el primer millón de USD de ingresos al año (fuente: Ayuda de Google Play Console, "Comisiones de servicio"). Por encima de esa cifra, o con otros tipos de producto, tu comisión real puede ser distinta. Consulta los informes de pagos de Play Console para el dato final.

Los importes se guardan como números enteros de céntimos (unidad menor), de modo que un día con muchos pedidos pequeños suma exacto.

## Ejemplo resuelto

Un pedido de 12,10 EUR, con 2,10 EUR de IVA incluido (21 por ciento), y ves tus estadísticas en USD a un tipo de 1,10 USD por EUR.

| Paso | Cálculo | Resultado |
|---|---|---|
| Importe cobrado | del informe de ventas | 12,10 EUR |
| Impuestos cobrados | del informe de ventas | 2,10 EUR |
| Neto de impuestos | 12,10 - 2,10 | 10,00 EUR |
| Comisión de servicio | 10,00 x 15 % | 1,50 EUR |
| Ingresos netos | 10,00 - 1,50 | 8,50 EUR |
| Convertido | 8,50 x 1,10 | 9,35 USD |

El tipo de este ejemplo es inventado. La app usa el tipo real del BCE del día en que se cobró el pedido, así que una venta conserva su valor en tu moneda aunque el cambio varíe después.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/android-developer-manager/es/app-revenue-tracker-net-revenue/

La calculadora sigue los mismos pasos que la app. Cambia la comisión si tu cuenta tiene otro porcentaje.

## Reembolsos

Un reembolso resta su importe el día en que el informe lo recoge, que puede ser distinto del día de la venta original. El reembolso reduce el importe cobrado y los impuestos en las mismas cantidades que muestra el informe. Por eso un día puede acabar por debajo de cero cuando un reembolso grande cae en un día tranquilo.

## Qué monedas puedes usar

En Ajustes puedes elegir una de 31 monedas: AUD, BGN, BRL, CAD, CHF, CNY, CZK, DKK, EUR, GBP, HKD, HUF, IDR, ILS, INR, ISK, JPY, KRW, MXN, MYR, NOK, NZD, PHP, PLN, RON, SEK, SGD, THB, TRY, USD y ZAR. Son las monedas que el BCE publica a través de Frankfurter. La app empieza con la moneda de la región de tu dispositivo y usa USD cuando la región no tiene país.

Las monedas sin céntimos, como JPY y KRW, se tratan con cero decimales.

## De dónde salen las cifras de hoy

Google actualiza los informes de ventas más o menos una vez al día. "Hoy" en la app es el día más reciente que aparece en los informes, así que la cifra del día natural en curso puede estar incompleta hasta que llegue el siguiente informe. La app busca informes nuevos cada hora.

## Todas tus apps en un solo sitio

Developer Manager lee tus informes de Play, calcula los ingresos netos por app y de toda la cartera, y muestra hoy, los últimos 30 días y el cambio frente a la media de 7 días. Es un panel para desarrolladores Android con estadísticas Play Console en el móvil, y el widget de ingresos muestra los ingresos netos y las instalaciones de hoy. Para recibir un aviso cuando las ventas se disparan, lee [cómo funcionan las alertas de ventas](../sales-spike-alerts-percent-formula/).
