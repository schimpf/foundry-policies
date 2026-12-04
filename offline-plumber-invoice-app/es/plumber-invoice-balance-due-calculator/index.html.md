# Saldo pendiente de una factura de fontanería

> Calcula cuánto debe aún el cliente de una factura de fontanería tras el depósito y los cobros parciales, y si queda parcialmente pagada o pagada.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/es/plumber-invoice-balance-due-calculator/
- App: Plumber Invoice: Presupuestos, https://apps.schimpf.es/offline-plumber-invoice-app/es/index.md
## Cómo se calcula el saldo pendiente

El saldo pendiente de una factura de fontanería es el total de la factura menos todos los cobros registrados hasta ahora.

1. Subtotal = suma de todas las líneas (cantidad × precio unitario, redondeado al céntimo).
2. Impuesto = líneas sujetas a impuesto × tipo de impuesto, redondeado (la mitad hacia arriba).
3. Total = subtotal + impuesto.
4. Saldo pendiente = total − suma de los cobros.

El estado sigue a los cobros. Sin ningún cobro, la factura sigue abierta. Cualquier cobro por debajo del total da el estado Partially paid (parcialmente pagada). Cuando los cobros alcanzan el total, la factura queda Paid (pagada).

Un depósito es un cobro más. Si cobraste el 30 % por adelantado en el presupuesto, es el primer cobro de la factura.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/es/plumber-invoice-balance-due-calculator/

La calculadora usa el punto como separador decimal (223.80) y trabaja en dólares.

## Ejemplo: renovar las tuberías de un baño

- Líneas sujetas a impuesto: 412,00 $. Mano de obra sin impuesto: 300,00 $.
- Impuesto del 8,25 %: 33,99 $
- Total de la factura: 745,99 $
- Cobro 1, depósito del 30 % con cheque: 223,80 $. Saldo: 522,19 $
- Cobro 2, en efectivo al segundo día: 200,00 $. Saldo: 322,19 $, estado Partially paid.
- Cobro 3, el cheque final: 322,19 $. Saldo: 0,00 $, estado Paid.

La app rechaza un cobro mayor que el saldo. Si el cliente te entrega 350,00 $ con un saldo de 322,19 $, la app no admite los 350,00 $ y registras 322,19 $.

## Lo que la calculadora no tiene en cuenta

- Toma los subtotales de las líneas, no las líneas. Para obtenerlos usa la [calculadora del total del presupuesto](../plumbing-estimate-total-calculator/).
- Admite tres cobros. Una factura en la app puede tener cualquier número.
- No guarda la fecha del cobro, el método (efectivo, cheque u otro) ni el número de cheque.
- No conoce la fecha de vencimiento ni envía recordatorios.
- No guarda nada.

## Saldos en la app de facturas

En Offline Plumber Invoice App, cada cobro de una factura tiene un importe, una fecha, un método y una referencia opcional, como el número de cheque. El detalle de la factura muestra la lista de cobros y el saldo pendiente, y la lista de trabajos muestra el estado Invoiced, Partially paid o Paid. El widget de inicio muestra el saldo abierto y el número de facturas sin pagar de todos los trabajos.

Todo se guarda en el dispositivo, así que puedes registrar un cobro en efectivo en la obra sin cobertura.
