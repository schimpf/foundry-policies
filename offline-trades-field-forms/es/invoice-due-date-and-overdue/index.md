# Fecha de vencimiento de una factura y factura vencida

> Calcula la fecha de vencimiento de una factura, cuándo está vencida y cómo pasar de presupuesto a factura, con un ejemplo y una rutina de cobro.

- Web: https://apps.schimpf.es/offline-trades-field-forms/es/invoice-due-date-and-overdue/
- App: Partes de trabajo con fotos, https://apps.schimpf.es/offline-trades-field-forms/es/index.md
"Pago a 14 días" suena claro hasta que alguien pregunta cuándo es el día 14 y desde cuándo la factura está vencida. Esta página explica cómo contar, qué significa vencida y cómo llevar el control sin una hoja de cálculo.

## Fórmula de la fecha de vencimiento

- **Fecha de vencimiento** = fecha de la factura + plazo de pago (en días).
- **Vencida** = la factura está sin pagar y hoy es posterior a la fecha de vencimiento.

Una factura que vence el 17 de marzo sigue en plazo el 17 de marzo. Pasa a estar vencida el 18 de marzo. Una factura pagada nunca está vencida, por antigua que sea.

## Ejemplo práctico

Emites una factura el 3 de marzo con un plazo de 14 días.

1. Empieza en el 3 de marzo.
2. Suma 14 días: 3 + 14 = 17, así que la fecha de vencimiento es el 17 de marzo.
3. El 17 de marzo la factura está sin pagar, pero todavía no está vencida.
4. El 18 de marzo lleva 1 día vencida.
5. El 25 de marzo lleva 8 días vencida.

Al cruzar un fin de mes se cuenta igual. Con un plazo de 30 días desde el 20 de junio, el vencimiento es el 20 de julio. Con un plazo de 14 días desde el 25 de febrero en un año no bisiesto, el vencimiento es el 11 de marzo.

| Fecha de la factura | Plazo | Vencimiento | Primer día vencida |
|---|---|---|---|
| 3 de marzo | 14 días | 17 de marzo | 18 de marzo |
| 20 de junio | 30 días | 20 de julio | 21 de julio |
| 25 de febrero (año no bisiesto) | 14 días | 11 de marzo | 12 de marzo |

## Cómo elegir el plazo de pago

- **Los plazos cortos van bien en trabajos pequeños.** De siete a catorce días es habitual en reparaciones para particulares.
- **Los plazos largos van bien con clientes empresa,** que suelen tener su propio ciclo de pagos. Acuérdalo antes de empezar.
- **Indica el plazo en el presupuesto.** Así el cliente ya lo ha aceptado cuando llega la factura.
- **Consulta la normativa.** Los plazos máximos y los intereses de demora dependen de si el cliente es una empresa o un consumidor. Mira las reglas que te afectan, por ejemplo la Ley 3/2004 contra la morosidad en operaciones comerciales, o pregunta a tu gestor.

## Una rutina sencilla para cobrar

1. **Envía la factura el mismo día** del trabajo, en PDF, al correo del cliente.
2. **Revisa las facturas pendientes una vez por semana,** mejor un día fijo.
3. **El día del vencimiento** no hagas nada, porque la factura aún no está vencida.
4. **Con un día de retraso,** envía un recordatorio breve y amable con el número de factura y el importe.
5. **Con una semana de retraso,** llama al cliente.
6. **Marca la factura como pagada** el día que llega el dinero, con la fecha de pago.

## Qué poner en la factura

Incluye esto en cada factura para que después no haya discusiones:

- El número y la fecha de la factura.
- La fecha de vencimiento, escrita como fecha y también como "14 días".
- El total a pagar, con el IVA en una línea propia.
- Nombre, dirección, teléfono, correo y número fiscal de tu negocio.
- Cómo quieres cobrar, por ejemplo con el IBAN para la transferencia.

Escribir la fecha exacta evita dudas sobre cuándo empieza la cuenta. Si el cliente firma antes un presupuesto, la fecha de la factura es el día en que la emites.

## Anticipos y descuentos

Un anticipo que ya has cobrado reduce lo que queda por pagar. Introdúcelo en la factura como una línea negativa, y el total muestra solo el saldo. Los descuentos funcionan igual. En el ejemplo de la página del total de la factura se ve cómo afecta al IVA.

## Presupuesto a factura con una app de partes de trabajo

La app Android **Offline Trades Field Forms**, una app para partes de trabajo con firma y facturas, hace las cuentas de fechas por ti. La app está en inglés.

- El plazo de pago se fija una vez en los ajustes. Por defecto son 14 días, y puedes cambiar la fecha de vencimiento en cada factura.
- Un interruptor de pagada o pendiente guarda la fecha de pago.
- Una factura muestra **Overdue** (vencida) cuando está sin pagar y ha pasado su fecha de vencimiento. La etiqueta lleva texto además de color.
- Un trabajo muestra su estado más urgente: vencida, luego pendiente, luego presupuesto aceptado y luego borrador.
- El widget de la pantalla de inicio muestra el total de facturas pendientes y vencidas y un botón para crear un trabajo. Con el bloqueo de la app activado, los importes se ocultan.
- Las facturas se numeran solas (INV-0001 y siguientes), y un presupuesto firmado pasa a factura con un toque.
- Funciona sin cobertura y sin cuenta.
