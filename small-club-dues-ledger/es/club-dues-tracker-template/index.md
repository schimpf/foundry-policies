# Control de cuotas de un club: plantilla, columnas y estados

> Cómo montar un control de cuotas de socios: las columnas, los cuatro estados de cada socio y un ejemplo con pagos completos y parciales.

- Web: https://apps.schimpf.es/small-club-dues-ledger/es/club-dues-tracker-template/
- App: Dues Ledger: Cuotas de socios, https://apps.schimpf.es/small-club-dues-ledger/es/index.md
## Qué debe registrar un control de cuotas

Un control de cuotas responde a una pregunta del tesorero: quién ha pagado y cuánto queda por pagar. Una hoja de cálculo o una libreta sirven si recogen los mismos datos de cada socio. Mantén estas columnas para cada socio y cada año fiscal:

| Columna | Qué contiene | Ejemplo |
|---|---|---|
| Socio | Nombre completo | Ana Torres |
| Tarifa | El grupo de cuota al que pertenece el socio | Familiar |
| Cuota | La cuota del año en esa tarifa | 120,00 |
| Pagado | La suma de todos los pagos del año | 120,00 |
| Pendiente | Cuota menos pagado, nunca por debajo de 0 | 0,00 |
| Último pago el | Fecha del último pago | 3 de marzo |
| Estado | Pagado, parcial, vencido o pendiente | Pagado |

Añade una segunda tabla para los pagos: socio, fecha, importe, forma de pago (efectivo, transferencia, tarjeta, cheque) y una nota. La columna Pagado es siempre la suma de esta tabla para un socio y un año. Si escribes un total a mano en Pagado, las dos cifras dejarán de coincidir en menos de un año.

## Configurar las tarifas

La mayoría de los clubes pequeños cobran más de una cuota. Dues Ledger trae tres tarifas que puedes editar o ampliar: familiar, estudiante y honorario. Cada tarifa tiene un importe por año. Los socios honorarios tienen cuota 0, así que siempre aparecen como pagados y nunca como vencidos.

Cada año fiscal tiene además una fecha de vencimiento. La cuota se considera vencida solo después de esa fecha. El inicio y el fin del año fiscal los eliges tú, de modo que un club que va de septiembre a agosto, como un AMPA con curso escolar, funciona igual que uno con año natural.

## Los cuatro estados de un socio

El estado depende de tres datos: lo que debe el socio, lo que ha pagado y si hoy es posterior a la fecha de vencimiento. La app aplica estas reglas en este orden:

1. Pagado: el socio ha pagado el importe completo o más (lo pagado es al menos la cuota).
2. Parcial: el socio ha pagado algo, pero menos del importe completo.
3. Vencido: el socio no ha pagado nada y hoy es posterior a la fecha de vencimiento.
4. Pendiente: el socio no ha pagado nada y la fecha de vencimiento aún no ha pasado.

Un socio con un pago parcial sigue como parcial después de la fecha de vencimiento. Pasa a vencido solo si no ha pagado nada. El importe pendiente sigue mostrando lo que falta.

## Ejemplo con números

Un club tiene cinco socios y fecha de vencimiento el 31 de enero. Hoy es 15 de febrero.

| Socio | Tarifa | Cuota | Pagado | Pendiente | Estado |
|---|---|---|---|---|---|
| Ana | Familiar | 120 | 120 | 0 | Pagado |
| Beto | Estudiante | 40 | 20 | 20 | Parcial |
| Carlos | Familiar | 120 | 0 | 120 | Vencido |
| Dana | Honorario | 0 | 0 | 0 | Pagado |
| Elena | Estudiante | 40 | 50 | 0 | Pagado |

Elena pagó 10 euros más que la tarifa de estudiante. Lo pendiente es la cuota menos lo pagado con un mínimo de 0, así que Elena muestra 0 y los 10 euros de más no reducen lo que debe ningún otro socio. El total pendiente es 20 + 120 = 140. Carlos lleva 15 días de retraso, contados desde la fecha de vencimiento.

Si Beto paga otros 20 euros el 16 de febrero, la suma pasa a 40, que es al menos la cuota, y Beto cambia a pagado.

## Mantén cada año separado

Cada año fiscal empieza de cero. Un pago pertenece a un solo año, y los pagos del año pasado nunca cuentan para las cuotas de este. Cuando empieza un año nuevo, copia las fechas exactamente un año hacia delante y guarda la tabla antigua para el informe anual. Dues Ledger lo hace con un toque: el siguiente año fiscal toma el inicio, el fin y el vencimiento del actual, desplazados un año, y el año anterior sigue disponible en “Reports”.

## Las mismas reglas en Dues Ledger

Dues Ledger es una app de Android para el control de cuotas que aplica estas reglas en tu móvil. Das de alta a los socios, asignas a cada uno una tarifa y registras pagos completos o parciales con fecha, forma de pago y nota. Antes de guardar un pago, la pantalla muestra cuánto queda por pagar de la cuota del socio. La lista de socios se filtra por estado y se busca por nombre, así que ves enseguida quién ha pagado.

Todo se queda en el dispositivo. La app no tiene cuenta ni permiso de internet. Hasta 15 socios activos funcionan sin comprar nada, y los archivados no cuentan para ese límite. Pro añade socios sin límite, exportación a PDF y CSV y un archivo de copia de seguridad. La app está en inglés.

Para convertir el registro en un informe para la junta, lee [el ejemplo de informe anual de cuotas](../annual-treasurer-report-example/). Para reclamar las cuotas pendientes, mira [el mensaje de recordatorio de cuotas pendientes](../overdue-dues-reminder-message/).
