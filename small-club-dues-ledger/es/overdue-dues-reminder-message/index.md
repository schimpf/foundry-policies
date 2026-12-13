# Mensaje de recordatorio de cuotas pendientes: ejemplos

> Cómo escribir a un socio un recordatorio de cuotas pendientes, con mensajes de ejemplo, los campos que se rellenan y cómo se cuentan los días de retraso.

- Web: https://apps.schimpf.es/small-club-dues-ledger/es/overdue-dues-reminder-message/
- App: Dues Ledger: Cuotas de socios, https://apps.schimpf.es/small-club-dues-ledger/es/index.md
## Quién cuenta como vencido

Antes de enviar un recordatorio, comprueba que el socio está vencido. En Dues Ledger un socio está vencido cuando se cumplen dos cosas: no ha pagado nada del año fiscal y hoy es posterior a la fecha de vencimiento. Quien ha pagado una parte de la cuota figura como parcial, y el importe pendiente se sigue mostrando. Quien no ha pagado pero aún está antes de la fecha de vencimiento figura como pendiente.

Los días de retraso son los días entre la fecha de vencimiento y hoy, y 0 antes de esa fecha. Si el vencimiento es el 31 de enero y hoy es 15 de febrero, el socio lleva 15 días de retraso.

## Qué contiene un buen recordatorio

Un recordatorio que recibe respuesta nombra cinco cosas:

1. El nombre de pila del socio
2. La tarifa (familiar, estudiante)
3. El importe que sigue pendiente
4. El periodo al que corresponde
5. El nombre del club, para que el mensaje se entienda cuando llega desde un número personal

Mantén el texto corto y amable, indica lo que queda pendiente y cómo pagar, y escribe a cada socio por separado, sin nombrar a otros socios.

## Mensajes de ejemplo

Corto y amable, que es también el texto por defecto de la app:

> Hola Carlos, un recordatorio amistoso: tu cuota familiar de 120,00 € de 2026 sigue pendiente. ¡Gracias! Club de Ajedrez Ribera

Para un segundo recordatorio, con una forma de pago:

> Hola Carlos, tu cuota familiar de 120,00 € de 2026 lleva 15 días vencida. Puedes pagarla por transferencia, por Bizum o en mano en la próxima reunión. Gracias, Club de Ajedrez Ribera

Para un pago parcial:

> Hola Beto, gracias por los 20,00 € que has pagado hasta ahora. De tu cuota de estudiante de 2026 quedan 20,00 € pendientes. Club de Ajedrez Ribera

Envíalos por SMS, WhatsApp o correo. Usa el canal que el socio ya usa con el club.

## Campos que rellena Dues Ledger

El mensaje de recordatorio de Dues Ledger es una plantilla que editas una sola vez. La app rellena estos campos para cada socio:

| Campo | Se sustituye por |
|---|---|
| {name} | El nombre de pila del socio (el texto hasta el primer espacio) |
| {tier} | El nombre de la tarifa |
| {amount} | El importe pendiente |
| {period} | La etiqueta del año fiscal, como 2026 o 2026–2027 |
| {club} | El nombre de tu club en la configuración |

El texto por defecto de la app está en inglés: “Hi {name}, a friendly reminder: your {tier} dues of {amount} for {period} are still open. Thank you! {club}”. Escríbelo en español con los mismos campos y guarda la plantilla. Si vacías la plantilla y guardas, la app vuelve al texto por defecto.

## El recordatorio en tu móvil

Dues Ledger envía al tesorero una notificación el día y a la hora que elijas. Indica cuántos socios están vencidos y el total pendiente. En la pantalla de bloqueo la notificación no muestra nombres ni importes.

La pantalla Reminders lista cada socio vencido con sus días de retraso. Pulsa un socio, elige SMS, WhatsApp o correo en el menú de compartir y el mensaje rellenado queda listo para enviar. La app no envía nada por sí sola. Tú decides quién recibe un mensaje y cuándo.

Un widget de la pantalla de inicio muestra los socios vencidos y el total pendiente. Con el bloqueo de la app activo, el widget oculta los importes salvo que los permitas.

Todo funciona en el dispositivo, sin cuenta ni permiso de internet. Hasta 15 socios activos funcionan sin comprar nada. Pro añade socios sin límite, exportación a PDF y CSV y el archivo de copia de seguridad. La app está en inglés.

Antes de enviar recordatorios, comprueba que el estado de cada socio es correcto. [La plantilla de control de cuotas de un club](../club-dues-tracker-template/) muestra cómo se decide cada uno de los cuatro estados. Al cerrar el año, [el ejemplo de informe anual de cuotas](../annual-treasurer-report-example/) muestra qué entregar a la junta.
