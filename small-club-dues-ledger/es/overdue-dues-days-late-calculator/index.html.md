# Cuotas vencidas: calculadora de días de retraso y estado

> Comprueba si un socio figura como pagado, parcial, pendiente o vencido, cuántos días de retraso lleva y cuánto debe. Úsalo antes de reclamar la cuota.

- Web: https://apps.schimpf.es/small-club-dues-ledger/es/overdue-dues-days-late-calculator/
- App: Dues Ledger: Cuotas de socios, https://apps.schimpf.es/small-club-dues-ledger/es/index.md
## Cómo se calcula el resultado

La calculadora usa las reglas de estado de Dues Ledger, comprobadas en este orden:

1. Pagado: lo pagado es igual o superior a la cuota. Los socios honorarios con cuota 0 siempre están pagados.
2. Parcial: se ha pagado algo, pero menos que la cuota.
3. Vencido: no se ha pagado nada y hoy es posterior a la fecha de vencimiento.
4. Pendiente: no se ha pagado nada y hoy es la fecha de vencimiento o una anterior.

Los días de retraso son los días entre la fecha de vencimiento y hoy. Antes de esa fecha, y en ella, el resultado es 0. El importe pendiente es la cuota menos lo pagado, nunca por debajo de cero.

## Ejemplo con números

Un socio familiar debe 120,00 € por 2026. La fecha de vencimiento es el 31 de enero de 2026 y no ha pagado nada. El 15 de febrero de 2026 el calendario marca 15 días después del vencimiento, así que el socio está vencido, con 15 días de retraso y 120,00 € pendientes.

Si el socio hubiera pagado 40,00 € para entonces, el estado sería parcial con 80,00 € pendientes. Los días de retraso siguen contando, porque la fecha de vencimiento ya ha pasado. Si hubiera pagado 120,00 € o más, el estado sería pagado con 0,00 € pendientes.

| Pagado | Hoy | Estado | Pendiente |
|---|---|---|---|
| 0,00 € | 31 de enero de 2026 | Pendiente | 120,00 € |
| 0,00 € | 15 de febrero de 2026 | Vencido | 120,00 € |
| 40,00 € | 15 de febrero de 2026 | Parcial | 80,00 € |
| 120,00 € | 15 de febrero de 2026 | Pagado | 0,00 € |

## Qué no incluye la calculadora

Esta página comprueba un socio cada vez. Dues Ledger comprueba toda la lista de socios de una vez, la filtra por estado y lista cada socio vencido con sus días de retraso. Pulsa un socio y el mensaje de recordatorio de cuotas pendientes se rellena con el nombre, la tarifa, el importe pendiente, el periodo y el nombre del club, listo para enviar por SMS, WhatsApp o correo. El tesorero recibe además una notificación local con el número de socios vencidos y el total pendiente.

An interactive calculator is on the web page: https://apps.schimpf.es/small-club-dues-ledger/es/overdue-dues-days-late-calculator/
