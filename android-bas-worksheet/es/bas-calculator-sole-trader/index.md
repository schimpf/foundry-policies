# Calculadora BAS Australia para autónomos (G1, 1A, 1B)

> Calcula G1, 1A, 1B y el GST neto de tu BAS trimestral, con las fórmulas, un ejemplo resuelto y una calculadora para tus propios totales.

- Web: https://werkalio.com/android-bas-worksheet/es/bas-calculator-sole-trader/
- App: BAS Worksheet: GST Australia, https://werkalio.com/android-bas-worksheet/es/index.md
Para el GST, el IVA australiano, el BAS (Business Activity Statement) trimestral de un autónomo usa cuatro cifras: las ventas totales (G1), el GST de esas ventas (1A), los créditos de GST de las compras del negocio (1B) y la diferencia entre las dos últimas. Escribe abajo tus totales para calcularlas.

An interactive calculator is on the web page: https://werkalio.com/android-bas-worksheet/es/bas-calculator-sole-trader/

Esta calculadora solo cubre el GST. No incluye los pagos a cuenta PAYG, las retenciones PAYG ni ninguna otra casilla del BAS, y no presenta nada ante la Australian Taxation Office (ATO). Deja las ventas exentas (input-taxed) fuera de las casillas y lee más abajo la nota sobre G1.

## Las fórmulas

El GST en Australia es del 10 % (A New Tax System (Goods and Services Tax) Act 1999). La operación depende de si tu importe ya lo incluye.

| Tienes | GST | Ejemplo |
| --- | --- | --- |
| Un precio con GST incluido | importe ÷ 11 | 550,00 AUD incluyen 50,00 AUD de GST |
| Un precio sin GST | importe × 10 % | 500,00 AUD más 50,00 AUD de GST |

Los resultados se redondean al céntimo más cercano, y medio céntimo se redondea hacia arriba. Por ejemplo, 100,00 AUD con GST incluido contienen 9,09 AUD de GST.

## Qué va en cada casilla

### G1 ventas totales

G1 son tus ventas del trimestre, con GST incluido. La calculadora suma las ventas gravadas y las ventas sin GST.

Las instrucciones de la ATO sobre el GST cuentan también en G1 las ventas exentas (input-taxed), como los alquileres de vivienda o los servicios financieros. Si tienes alguna, súmala tú a la cifra de G1. No añaden nada a 1A.

### 1A GST de las ventas

1A es el GST incluido en tus ventas gravadas, es decir, una undécima parte del total con GST. Las ventas sin GST no suman nada aquí.

### 1B créditos de GST

1B es el GST que has pagado en compras para tu negocio. Solo puedes reclamar la parte profesional. Si una factura de teléfono es de uso profesional al 60 %, reclamas el 60 % de su GST. Según la ATO, necesitas una factura fiscal (tax invoice) para reclamar el crédito de una compra de más de 82,50 AUD con GST incluido.

Las compras sin GST o exentas no tienen GST que reclamar.

### GST neto

El GST neto es 1A menos 1B. Un resultado positivo es un importe a pagar. Un resultado negativo es una devolución.

## Un ejemplo resuelto

Un autónomo tiene este trimestre:

- Ventas gravadas de 13.200,00 AUD con GST incluido
- Ventas sin GST de 500,00 AUD
- Compras solo para el negocio de 2200,00 AUD con GST incluido
- Gastos de teléfono de 110,00 AUD con GST incluido, con un 60 % de uso profesional

| Casilla | Cálculo | Resultado |
| --- | --- | --- |
| G1 | 13.200,00 AUD + 500,00 AUD | 13.700,00 AUD |
| 1A | 13.200,00 AUD ÷ 11 | 1200,00 AUD |
| 1B | 2200,00 AUD ÷ 11 = 200,00 AUD, más el 60 % de 10,00 AUD | 206,00 AUD |
| GST neto | 1200,00 AUD − 206,00 AUD | 994,00 AUD a pagar |

## Antes de copiar las cifras en tu BAS

- **Dólares enteros.** La ATO pide los importes del BAS sin céntimos. No redondees hacia arriba.
- **Qué trimestre.** Con criterio de caja, una venta cuenta cuando la cobras. Con criterio de devengo, suele contar cuando emites la factura. La [guía de registros de GST](../gst-record-keeping-sole-trader/) muestra la diferencia.
- **Redondeo.** Calcular el GST de cada factura y sumar los resultados puede diferir en unos céntimos de dividir entre 11 el total del trimestre.
- **Vencimiento.** Consulta los [vencimientos del BAS trimestral](../quarterly-bas-due-dates/).

Para tu caso concreto, consulta las páginas sobre el GST en [ato.gov.au](https://www.ato.gov.au) o pregunta a un asesor fiscal o agente BAS registrado.

## Lleva la hoja de trabajo del BAS en el móvil

Si sumas los recibos del trimestre al final, es fácil que se te escapen movimientos. BAS Worksheet es una app Android para autónomos registrados en el GST. Anotas cada venta y compra cuando ocurre, eliges el tipo de GST y el porcentaje de uso profesional, y ves cómo se actualizan 1A, 1B y el GST neto del trimestre. En G1 la app deja fuera las ventas exentas, así que súmalas tú como se explica arriba. La app es una hoja de trabajo y no presenta nada ante la ATO.
