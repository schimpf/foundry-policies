# Campos del XML CFDI, tipos de comprobante y UUID

> Qué significan los campos principales de un XML CFDI 3.3 o 4.0, qué son los tipos I, E, P, N y T y cómo verificar un UUID en el portal del SAT.

- Web: https://werkalio.com/cfdi-invoice-viewer/es/cfdi-xml-fields-and-types/
- App: CFDI Viewer: Visor CFDI, https://werkalio.com/cfdi-invoice-viewer/es/index.md
## Dónde están los datos en el XML

Un archivo XML CFDI parece largo, pero casi todo lo que necesitas está en pocos lugares. El elemento raíz es Comprobante. Sus atributos guardan los totales, y sus hijos guardan las partes, los conceptos, los impuestos y el timbre. La estructura y los catálogos vienen del anexo técnico del SAT para CFDI (Anexo 20) y de los catálogos publicados con él.

| Atributo | Significado |
|---|---|
| Version | 3.3 o 4.0 |
| Fecha | Fecha y hora de emisión de la factura |
| Serie, Folio | La numeración propia del emisor, ambos opcionales |
| TipoDeComprobante | Tipo de comprobante, mira la sección siguiente |
| Moneda | Código de moneda, por ejemplo MXN o USD. La app usa MXN cuando falta |
| TipoCambio | Tipo de cambio, presente cuando hay moneda extranjera |
| SubTotal | Suma de los conceptos antes de impuestos |
| Descuento | Descuento, opcional |
| Total | Importe a pagar después de impuestos |
| MetodoPago | Clave del método de pago, normalmente PUE (pago en una sola exhibición) o PPD (pago en parcialidades o diferido) |
| FormaPago | Clave de la forma de pago, por ejemplo 03 para transferencia electrónica |
| LugarExpedicion | Código postal del lugar de expedición |

El elemento Emisor es quien emite y el elemento Receptor es quien recibe. Cada uno tiene un Rfc y un Nombre. En la versión 4.0 el receptor lleva además RegimenFiscalReceptor, UsoCFDI y DomicilioFiscalReceptor.

## Los cinco tipos de comprobante

TipoDeComprobante toma uno de cinco códigos del catálogo c_TipoDeComprobante del SAT:

| Código | Nombre | Uso |
|---|---|---|
| I | Ingreso | Una factura de venta normal |
| E | Egreso | Una nota de crédito, por devoluciones, descuentos o correcciones |
| P | Pago | Un recibo de pago, que se emite cuando una factura se pagó después o en parcialidades |
| N | Nómina | Un recibo de nómina |
| T | Traslado | Un traslado de mercancías |

Un archivo con un código ausente o desconocido se muestra en la app como tipo I.

## Impuestos en el XML

Cada línea de impuesto tiene una clave Impuesto del catálogo c_Impuesto del SAT: 001 es ISR, 002 es IVA y 003 es IEPS. Los impuestos trasladados (Traslados) se cobran al receptor. Los impuestos retenidos (Retenciones) los retiene el receptor y los entera al SAT.

TasaOCuota es la tasa en decimal. Un valor de 0.160000 significa 16 %, la tasa general del IVA en el artículo 1 de la Ley del Impuesto al Valor Agregado. Las líneas con TipoFactor Exento no tienen tasa ni importe.

El elemento Impuestos al final del Comprobante lleva los totales (TotalImpuestosTrasladados y TotalImpuestosRetenidos). Si esos atributos faltan, CFDI Invoice Viewer suma las líneas de impuesto por su cuenta.

## El UUID y el timbre

El UUID es el identificador de la factura. Está en el elemento TimbreFiscalDigital, dentro de Complemento, y tiene 36 caracteres en grupos de 8, 4, 4, 4 y 12 separados por guiones. El SAT lo timbra cuando el PAC (el proveedor autorizado de certificación) certifica la factura. Un archivo sin él no es un CFDI válido. El mismo elemento guarda FechaTimbrado, la hora del timbrado.

El atributo Sello del Comprobante es el sello digital del emisor. Los últimos 8 caracteres se usan en el enlace de verificación del SAT.

## Verifica un UUID en el portal del SAT

El SAT tiene una página pública para verificar un CFDI: verificacfdi.facturaelectronica.sat.gob.mx. Pide estos valores, y un enlace puede llevarlos:

1. El UUID (parámetro id).
2. El RFC del emisor (parámetro re).
3. El RFC del receptor (parámetro rr).
4. El total tal como está escrito en el atributo Total (parámetro tt).
5. Los últimos 8 caracteres del sello (parámetro fe).

La página muestra entonces el estatus que tiene el SAT para esa factura. La app envía el total tal como está escrito en el archivo, así que si capturas los valores a mano, copia el atributo Total carácter por carácter. La misma dirección va en el código QR del PDF que genera CFDI Invoice Viewer.

## Complementos que te vas a encontrar

- Pagos 2.0 pertenece al tipo P. Lista cada pago con fecha, forma, moneda e importe, y los documentos relacionados con su saldo anterior, importe pagado y saldo insoluto.
- Nomina 1.2 pertenece al tipo N. Lista percepciones, deducciones y otros pagos, el periodo de pago y los datos del empleado.
- Otros complementos, como comercio exterior o carta porte, tienen su propia estructura y se leen mejor como un árbol de nodos.

## Lee todo esto en CFDI Invoice Viewer

CFDI Invoice Viewer muestra estos campos como una factura legible, con los complementos de pagos y de nómina completos y cualquier otro complemento como un árbol desplegable. La pantalla de detalle marca cada factura como "Sin verificar", porque la app lee el archivo sin conexión y no puede confirmar su estatus ante el SAT. El botón Verificar en el SAT abre la página de verificación del SAT con el UUID, los dos RFC, el total y el final del sello ya en el enlace, y la página necesita conexión a internet. Para importar archivos mira [cómo abrir un XML CFDI en Android](../open-cfdi-xml-file-on-android/).
