# CFDI Viewer: Visor CFDI

> Visor CFDI y lector XML CFDI para abrir XML de facturas con totales por mes

- app para Android, Gerrit Schimpf
- Web: https://werkalio.com/cfdi-invoice-viewer/es/
- Pronto en Google Play
- Privacidad: https://werkalio.com/cfdi-invoice-viewer/privacy/
- Business
- Contacto: apps@schimpf.es
- EN: https://werkalio.com/cfdi-invoice-viewer/index.md
- DE: https://werkalio.com/cfdi-invoice-viewer/de/index.md

## Acerca de la app

Visor CFDI y lector XML CFDI para tu teléfono. La app abre archivos CFDI 3.3 y CFDI 4.0 y muestra toda la factura: emisor, receptor, conceptos, impuestos, totales, método de pago y UUID.

Está pensada para personas en RESICO o con honorarios, pequeños negocios y sus contadores, que reciben los XML por WhatsApp, correo o Descargas y quieren abrir cada XML de factura sin complicaciones. No necesitas cuenta.

## Funciones

### Abre xml de factura desde cualquier lugar

- Comparte un XML desde WhatsApp o el correo, ábrelo desde Descargas o elige archivos en la app
- Importar ZIP del SAT: añade un ZIP completo de una vez; los duplicados se detectan por UUID
- Resultado claro de cada archivo: importado, ya estaba en tu biblioteca o por qué no se pudo leer

### Cada detalle de la factura

- Emisor y receptor con RFC, nombre, régimen fiscal y uso del CFDI
- Conceptos con clave SAT, cantidad, valor unitario e importe
- IVA, ISR e IEPS, trasladados y retenidos
- Complemento de pagos 2.0 y nómina 1.2 completos
- Cualquier otro complemento en un árbol desplegable
- Un PDF imprimible de la factura con el código QR de verificación del SAT
- Un botón abre el portal del SAT para consultar el UUID

### Totales mensuales de iva y más

- Escribe tu RFC una vez y el visor de facturas separa cada una en facturas recibidas y emitidas
- Subtotal, IVA y total de cada mes
- Notas de crédito y nómina en su propia línea
- Cada moneda extranjera en su propia línea, sin conversiones
- Un widget en la pantalla de inicio con los totales del mes

### Encuentra cualquier factura

- Busca por RFC, nombre, importe o fecha
- Filtra por emitidas o recibidas, año y tipo

### Privada en tu teléfono

- Tus facturas se quedan en tu teléfono: sin cuenta, sin analítica, nada se envía salvo que toques Enviar en un reporte
- Los XML y la biblioteca se cifran con una llave guardada en el hardware seguro del teléfono
- Bloqueo opcional con huella, rostro o PIN del dispositivo
- Nunca pide tu e.firma, CSD (.cer/.key) ni tu contraseña del SAT

### Gratis y pro

Disponible en español e inglés.

El visor CFDI lee los archivos en tu teléfono y no valida facturas con el SAT. No está afiliado al SAT.

- La biblioteca gratuita guarda hasta 50 facturas y todas siguen visibles
- Pro quita el límite de 50 facturas
- Pro añade carpetas para organizar facturas por cliente, año o tema
- Pro añade exportación en lote a CSV y PDF para tu contador y un respaldo cifrado para pasar tu biblioteca a un teléfono nuevo

## Capturas

- [Screenshot 1](https://werkalio.com/cfdi-invoice-viewer/screen-1.png)
- [Screenshot 2](https://werkalio.com/cfdi-invoice-viewer/screen-2.png)

## Guías

- [Totales mensuales de IVA de tus facturas CFDI](https://werkalio.com/cfdi-invoice-viewer/es/cfdi-monthly-iva-totals/index.md): Cómo sumar por mes tus facturas CFDI emitidas y recibidas: subtotal, IVA y total, con notas de crédito, nómina y moneda extranjera por separado.
- [Calculadora de totales mensuales CFDI: IVA y total](https://werkalio.com/cfdi-invoice-viewer/es/cfdi-monthly-totals-calculator/index.md): Calculadora gratis de totales mensuales de facturas CFDI 3.3 y 4.0. Captura emitidas y recibidas y obtén subtotal, IVA y total por tipo y moneda.
- [Campos del XML CFDI, tipos de comprobante y UUID](https://werkalio.com/cfdi-invoice-viewer/es/cfdi-xml-fields-and-types/index.md): Qué significan los campos principales de un XML CFDI 3.3 o 4.0, qué son los tipos I, E, P, N y T y cómo verificar un UUID en el portal del SAT.
- [Abrir XML de factura CFDI en Android](https://werkalio.com/cfdi-invoice-viewer/es/open-cfdi-xml-file-on-android/index.md): Cómo abrir un XML de factura CFDI 3.3 o 4.0 en tu teléfono, importar un ZIP del SAT de una vez y qué hacer con los archivos que no abren.

## Preguntas frecuentes

### ¿Necesito una cuenta o iniciar sesión?

No. La app no tiene cuenta ni inicio de sesión, y nunca pide tu e.firma, tus archivos CSD (.cer/.key) ni tu contraseña del SAT.

### ¿La app envía mis facturas a algún lado?

No. Las facturas se quedan en tu teléfono, y los XML y la biblioteca se cifran con una llave guardada en el Android Keystore. La app solo envía algo cuando tocas Enviar en un reporte opcional.

### ¿Qué archivos puedo abrir?

Archivos XML CFDI 3.3 y 4.0 desde WhatsApp, el correo, Descargas o el selector de archivos, y un ZIP completo del SAT de una vez (hasta 10,000 archivos XML). Los duplicados se detectan por UUID.

### ¿Puedo usarla gratis?

Sí. La biblioteca gratuita guarda hasta 50 facturas y todas siguen visibles. Pro quita ese límite y añade carpetas, exportación en lote a CSV y PDF y un respaldo cifrado.

### ¿La app comprueba con el SAT que una factura sea válida?

No. La app lee el archivo sin conexión y marca la factura como "Sin verificar". El botón Verificar en el SAT abre la página de verificación del SAT con el UUID, los dos RFC, el total y el final del sello ya en el enlace, y esa página necesita internet.

### ¿La app suma mi IVA mensual?

Sí. Captura tu RFC una vez y la pantalla Totales del mes muestra subtotal, IVA y total de cada mes, separados en emitidas y recibidas. Las notas de crédito, la nómina y cada moneda extranjera van en su propia línea.
