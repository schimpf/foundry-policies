# Totales mensuales de IVA de tus facturas CFDI

> Cómo sumar por mes tus facturas CFDI emitidas y recibidas: subtotal, IVA y total, con notas de crédito, nómina y moneda extranjera por separado.

- Web: https://werkalio.com/cfdi-invoice-viewer/es/cfdi-monthly-iva-totals/
- App: CFDI Viewer: Visor CFDI, https://werkalio.com/cfdi-invoice-viewer/es/index.md
## Qué necesitas sumar

Para cada mes necesitas tres sumas, una para las facturas que emitiste y otra para las facturas que recibiste:

- Subtotal, el importe antes de impuestos.
- IVA, el impuesto que se cobra en las facturas.
- Total, el importe que aparece en la factura.

Esta página describe las reglas que usa CFDI Invoice Viewer. Puedes aplicar las mismas reglas en una hoja de cálculo. Los totales son un resumen de trabajo de tus archivos XML. No son una declaración de impuestos, y en qué mes cuenta el IVA lo fija la ley fiscal, así que consúltalo con tu contador.

## Paso 1: decide cuáles facturas son tuyas

Un CFDI tiene un emisor y un receptor, cada uno con su RFC. La dirección de una factura depende de tu propio RFC:

- Tu RFC es el emisor: la factura es emitida.
- Tu RFC es el receptor: la factura es recibida.
- Tu RFC es ambos: cuenta como emitida.
- Tu RFC no es ninguno: la factura no pertenece a nadie de tu lista y queda fuera de las sumas. Solo se cuenta como no asignada.

Si tienes dos RFC, por ejemplo uno personal y otro de una empresa, captura los dos. Una factura coincide cuando cualquiera de los dos es el emisor o el receptor. Los RFC se comparan en mayúsculas, sin espacios ni guiones. Un RFC tiene 3 letras si es persona moral o 4 si es persona física, luego una fecha de 6 dígitos (AAMMDD) y una homoclave de 3 caracteres, 12 o 13 caracteres en total.

## Paso 2: asigna cada factura a un mes

El mes es el del atributo Fecha, la fecha de emisión escrita en el XML. La fecha de timbrado no se usa.

## Paso 3: ordena por tipo

TipoDeComprobante decide dónde va cada factura:

| Tipo | Dónde va |
|---|---|
| I (Ingreso) | En la línea principal de su dirección |
| E (Egreso, nota de crédito) | En su propia línea de notas de crédito |
| N (Nómina) | En su propia línea de nómina |
| P (Pago) y T (Traslado) | Se cuentan como comprobantes, sin sumar importes |

Las notas de crédito se muestran junto a la línea principal y no se restan de ella. Si quieres una cifra neta, resta tú la línea de notas de crédito.

Los comprobantes de pago no traen un importe de venta propio. Los importes ya estaban en la factura original, y sumarlos otra vez contaría la venta dos veces.

## Paso 4: separa las monedas

Agrupa las facturas por el atributo Moneda. Cada moneda tiene su propia línea, y no se convierte nada con TipoCambio. Un mes con 12 facturas en MXN y 2 en USD da dos líneas por dirección y tipo.

## Paso 5: suma tres números

Para cada grupo:

1. El subtotal es la suma de los atributos SubTotal.
2. El total es la suma de los atributos Total.
3. El IVA es la suma del Importe de cada línea de impuesto trasladado con Impuesto 002 (IVA). El IVA retenido (Retenciones) no se resta.

Para el IVA, suma las líneas Traslado del elemento Impuestos al final del Comprobante. No uses el Total menos el SubTotal. Esa diferencia incluye también los impuestos retenidos y otras líneas de impuesto como el IEPS.

## Ejemplo

Marzo, con el RFC de la persona freelance capturado entre "mis RFC". Los importes están en pesos mexicanos, con coma para los miles y punto para los decimales:

| Factura | Dirección | Tipo | Moneda | Subtotal | IVA | Total |
|---|---|---|---|---|---|---|
| A | Emitida | I | MXN | 10,000.00 | 1,600.00 | 11,600.00 |
| B | Emitida | I | MXN | 2,500.00 | 400.00 | 2,900.00 |
| C | Recibida | I | MXN | 3,000.00 | 480.00 | 3,480.00 |
| D | Emitida | E | MXN | 1,000.00 | 160.00 | 1,160.00 |
| E | Emitida | I | USD | 500.00 | 0.00 | 500.00 |

El resultado de marzo:

- Emitidas, MXN: 2 facturas, subtotal 12,500.00, IVA 2,000.00, total 14,500.00.
- Notas de crédito emitidas, MXN: 1 factura, subtotal 1,000.00, IVA 160.00, total 1,160.00.
- Emitidas, USD: 1 factura, subtotal 500.00, IVA 0.00, total 500.00.
- Recibidas, MXN: 1 factura, subtotal 3,000.00, IVA 480.00, total 3,480.00.

El IVA aquí es el 16 % del subtotal (0.160000 en TasaOCuota). Es la tasa general del artículo 1 de la Ley del Impuesto al Valor Agregado. Las líneas exentas y las de tasa cero suman 0.00.

## Hazlo en CFDI Invoice Viewer

CFDI Invoice Viewer aplica estas reglas a cada factura de la biblioteca. Captura tu RFC una vez en Ajustes, importa tus archivos XML o un ZIP del SAT (mira [cómo abrir un XML CFDI en Android](../open-cfdi-xml-file-on-android/)), y la pantalla Totales del mes muestra subtotal, IVA y total de cada mes, separados en emitidas y recibidas, con las notas de crédito, la nómina y cada moneda extranjera en su propia línea. También muestra cuántas facturas no coincidieron con ninguno de tus RFC, y un widget en la pantalla de inicio muestra los totales del mes en curso. Los campos que lee la app se explican en [campos del XML CFDI, tipos de comprobante y verificación del UUID](../cfdi-xml-fields-and-types/).
