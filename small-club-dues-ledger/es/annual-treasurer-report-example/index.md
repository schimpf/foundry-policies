# Informe anual de cuotas de un club: ejemplo y fórmulas

> Qué incluye el informe anual de cuotas del tesorero de un club y cómo se calculan lo previsto, lo cobrado, lo pendiente y el porcentaje.

- Web: https://apps.schimpf.es/small-club-dues-ledger/es/annual-treasurer-report-example/
- App: Dues Ledger: Cuotas de socios, https://apps.schimpf.es/small-club-dues-ledger/es/index.md
## Qué incluye el informe anual de cuotas del tesorero

En la asamblea anual, la junta y los socios esperan que el tesorero muestre lo que ha entrado y lo que aún se debe. Para las cuotas de socios basta una tabla con una fila por socio y las mismas columnas cada año:

| Columna | Significado |
|---|---|
| Socio | Nombre, en orden alfabético |
| Tarifa | Familiar, estudiante, honorario o una tarifa propia |
| Cuota | Cuota del año fiscal en esa tarifa |
| Pagado | Todos los pagos registrados en ese año fiscal |
| Pendiente | Cuota menos pagado, nunca por debajo de 0 |

La última fila suma Cuota, Pagado y Pendiente. Este es también el formato del informe anual de cuotas de Dues Ledger, tanto en PDF como en CSV.

## Quién aparece en el informe

El informe incluye a todos los socios activos. Un socio archivado aparece solo si pagó algo en ese año fiscal. Quien se dio de baja en marzo y pagó en enero sigue figurando con su pago. Un socio archivado que no pagó nada queda fuera de la tabla. Así los ingresos están completos y los antiguos socios no aparecen como cuotas pendientes.

## Las fórmulas

Cuatro cifras resumen la tabla:

1. Previsto es la suma de la columna Cuota.
2. Cobrado es la suma de la columna Pagado.
3. Pendiente es la suma del importe pendiente de cada socio, que es la cuota menos lo pagado y como mínimo 0.
4. El porcentaje cobrado es (previsto menos pendiente) por 100, dividido entre previsto, redondeado hacia abajo a un número entero. Si lo previsto es 0, el resultado es 100.

Como lo pendiente nunca baja de 0, el pago de más de un socio no puede compensar la deuda de otro. Tampoco puede llevar el porcentaje por encima de 100.

## Ejemplo con números

Año fiscal 2026, cinco socios. La tarifa familiar es de 120 euros, la de estudiante de 40 euros y la de honorario de 0 euros.

| Socio | Tarifa | Cuota | Pagado | Pendiente |
|---|---|---|---|---|
| Ana | Familiar | 120 | 120 | 0 |
| Beto | Estudiante | 40 | 20 | 20 |
| Carlos | Familiar | 120 | 0 | 120 |
| Dana | Honorario | 0 | 0 | 0 |
| Elena | Estudiante | 40 | 50 | 0 |
| Total | | 320 | 190 | 140 |

- Previsto: 120 + 40 + 120 + 0 + 40 = 320
- Cobrado: 120 + 20 + 0 + 0 + 50 = 190
- Pendiente: 0 + 20 + 120 + 0 + 0 = 140
- Porcentaje cobrado: (320 - 140) x 100 / 320 = 56,25, que se muestra como 56

Lo cobrado (190) es mayor que lo previsto menos lo pendiente (180) porque Elena pagó 10 euros de más. El informe indica ambas cifras tal como son. Di a la asamblea que ha llegado el 56 % de las cuotas previstas y que quedan 140 euros por cobrar, y menciona los 10 euros como un pago de más que el club puede abonar al año siguiente o devolver.

## Qué presentar en la asamblea

Limita la hoja a tres cosas: la línea de totales, la lista de socios con importe pendiente y el porcentaje. Entrega la tabla completa a la junta en PDF o CSV. Un CSV se abre en cualquier hoja de cálculo, así que quien revise las cuentas puede comprobar cada fila.

## Crear el informe en Dues Ledger

Dues Ledger es una app para el tesorero de club que genera este informe con un toque. Abre “Reports”, elige el año fiscal y revisa la vista previa en pantalla. Después exporta el informe en PDF (A4, con título, totales y una fila por socio) o en CSV, y compártelo desde el móvil con la junta. Exportar requiere Pro. Hasta 15 socios activos y la vista previa funcionan sin comprar nada. La app está en inglés.

El año anterior sigue en “Reports” cuando empiezas el siguiente año fiscal, así que puedes volver a imprimir las cifras del año pasado. El dinero se guarda en unidades menores enteras (céntimos), por lo que los totales cuadran sin errores de redondeo.

Antes de generar el informe, comprueba que cada pago está en el año correcto y que los estados son los adecuados. [La plantilla de control de cuotas de un club](../club-dues-tracker-template/) explica las columnas y los estados en los que se basa el informe.
