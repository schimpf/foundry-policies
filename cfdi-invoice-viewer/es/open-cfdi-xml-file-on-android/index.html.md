# Abrir XML de factura CFDI en Android

> Cómo abrir un XML de factura CFDI 3.3 o 4.0 en tu teléfono, importar un ZIP del SAT de una vez y qué hacer con los archivos que no abren.

- Web: https://werkalio.com/cfdi-invoice-viewer/es/open-cfdi-xml-file-on-android/
- App: CFDI Viewer: Visor CFDI, https://werkalio.com/cfdi-invoice-viewer/es/index.md
## Qué es un archivo XML CFDI

Un CFDI es la factura electrónica que se usa en México. El archivo XML es la factura en sí. El PDF que a veces llega junto a él es solo una copia impresa. El SAT (Servicio de Administración Tributaria) define el formato en su anexo técnico para CFDI (Anexo 20), y siguen en circulación dos versiones: 3.3 y 4.0.

La mayoría recibe el XML por WhatsApp, por correo o con un enlace de descarga. Android no trae ninguna app que entienda el formato, así que el archivo aparece como texto plano o con el aviso "ninguna app puede abrir este archivo".

## Tres formas de abrir un archivo XML

1. Desde WhatsApp o el correo. Toca el archivo adjunto, elige Compartir o Abrir con, y selecciona CFDI Invoice Viewer.
2. Desde Descargas. Abre tu administrador de archivos, toca el archivo .xml y elige el visor.
3. Desde la app. Usa el botón de importar y elige uno o varios archivos con el selector de archivos de Android.

Puedes seleccionar muchos archivos XML a la vez. La app no necesita cuenta, y leer un archivo no requiere conexión a internet.

## Importa un ZIP completo del SAT

Cuando descargas tus facturas del portal del SAT para un periodo, recibes un ZIP con un XML por factura. Guarda el ZIP en tu teléfono e impórtalo como cualquier otro archivo. La app detecta un ZIP por sus primeros bytes, así que el nombre del archivo no importa.

Qué pasa dentro del ZIP:

- Solo se leen los archivos que terminan en .xml. Las carpetas, los PDF y los archivos ocultos que empiezan con un punto se omiten.
- La app lee hasta 10,000 archivos XML por ZIP y 500 MB de XML en total.
- Cada XML puede pesar hasta 5 MB. Un archivo más grande se rechaza por demasiado grande.
- Los nombres de carpeta dentro del ZIP se ignoran, así que dos archivos con el mismo nombre en carpetas distintas se leen los dos.
- Si el ZIP se daña a la mitad, las facturas leídas antes del daño quedan importadas y el resto se informa como un solo error.

## Cada archivo recibe un resultado

Después de importar ves una línea por archivo:

- Importada, con el emisor, el total y la moneda.
- Ya está en tu biblioteca. La app compara el UUID, el identificador de 36 caracteres que el SAT timbra en cada factura, así que importar dos veces el mismo ZIP no agrega nada.
- No se pudo leer, con el motivo.
- Bloqueada, cuando la biblioteca ya tiene 50 facturas y Pro no está activo. Las facturas existentes siguen visibles y no se borra nada.

## Por qué un archivo no abre

La app acepta un archivo solo cuando se cumple todo esto:

- El elemento raíz es Comprobante. Otros archivos XML dan el mensaje "No es una factura CFDI 3.3 o 4.0".
- El atributo Version es 3.3 o 4.0. Otras versiones dan "Solo se admiten CFDI 3.3 y 4.0".
- El archivo tiene un Complemento con un TimbreFiscalDigital que lleva un UUID válido. Una factura que nunca se timbró da "Sin timbrar" y no se puede importar.
- El archivo tiene un Emisor, un Receptor y una Fecha.
- El archivo no pesa más de 5 MB.
- El archivo no declara un DOCTYPE. La app rechaza esos archivos por seguridad.

## Qué ves después de abrir

La pantalla de detalle muestra los datos del XML:

- Emisor y receptor con RFC, nombre, régimen fiscal y uso del CFDI.
- Conceptos con clave de producto del SAT, cantidad, valor unitario e importe.
- Impuestos: IVA, ISR e IEPS, trasladados y retenidos.
- Subtotal, descuento, total, moneda y tipo de cambio, método de pago y forma de pago.
- El complemento de pagos 2.0 y el complemento de nómina 1.2 completos. Cualquier otro complemento aparece como un árbol desplegable de sus nodos.
- Un PDF de la factura con el código QR de verificación del SAT, generado en el teléfono.

Leer un XML en tu teléfono no lo valida. La app no compara el sello digital ni el timbre con el SAT. Para verificar un UUID, abre la página de verificación del SAT desde la factura; mira [campos del XML CFDI, tipos de comprobante y verificación del UUID](../cfdi-xml-fields-and-types/).

## Dónde se guardan los archivos

Los archivos XML importados y la base de datos de facturas se cifran en el teléfono con una llave guardada en el Android Keystore. La app nunca pide tu e.firma, tus archivos CSD (.cer y .key) ni tu contraseña del SAT.

## Abre archivos CFDI con CFDI Invoice Viewer

CFDI Invoice Viewer abre facturas XML CFDI 3.3 y 4.0 desde el menú Compartir, desde Descargas o desde el selector de archivos, importa archivos ZIP del SAT en lote, y después busca en la biblioteca por RFC, nombre, importe o fecha y suma cada mes. Mira [totales mensuales de IVA de tus facturas CFDI](../cfdi-monthly-iva-totals/) para saber cómo funcionan las sumas.
