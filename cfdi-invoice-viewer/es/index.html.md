# CFDI Viewer: Visor CFDI

> Visor CFDI y lector XML CFDI: abre tu XML de factura y ve totales por mes

- app para Android, Gerrit Schimpf
- Web: https://werkalio.com/cfdi-invoice-viewer/es/
- Pronto en Google Play
- Privacidad: https://werkalio.com/cfdi-invoice-viewer/privacy/
- Business
- Contacto: apps@schimpf.es
- EN: https://werkalio.com/cfdi-invoice-viewer/index.md
- DE: https://werkalio.com/cfdi-invoice-viewer/de/index.md

## Acerca de la app

Este visor CFDI abre archivos CFDI 3.3 y CFDI 4.0 en tu móvil y muestra toda la factura: emisor, receptor, conceptos, impuestos, totales, método de pago y UUID.

Es un lector XML CFDI para personas en RESICO o que cobran por honorarios, pequeños negocios y sus contadores en México que reciben los XML por WhatsApp, correo o descarga. No necesitas cuenta.

## Funciones

### Abre un xml de factura desde cualquier lugar

- Comparte un XML desde WhatsApp o el correo, ábrelo desde Descargas o elige archivos en la app
- Importar un ZIP del SAT añade todos sus XML de una vez y detecta los duplicados por UUID
- Cada archivo tiene su resultado: importado, ya estaba en tu biblioteca o por qué no se pudo leer

### Cada detalle de la factura

- Emisor y receptor con RFC, nombre, régimen fiscal y uso del CFDI
- Conceptos con clave SAT, cantidad, valor unitario e importe
- IVA, ISR e IEPS, trasladados y retenidos
- Complemento de pagos 2.0 y nómina 1.2 completos, y los demás complementos en un árbol desplegable
- PDF imprimible con el código QR de verificación y un botón para consultar la factura en el portal del SAT

### Totales mensuales con iva

- Escribe tu RFC una vez y la app separa tus facturas recibidas y emitidas
- Subtotal, IVA y total de cada mes
- Notas de crédito y nómina en líneas propias
- Cada moneda extranjera en su propia línea, sin conversiones
- Un widget en la pantalla de inicio con los totales del mes

### Encuentra cualquier factura

- Busca por RFC, nombre, importe o fecha
- Filtra por emitidas o recibidas, año y tipo

### Privacidad en tu móvil

- Tus facturas se guardan en tu móvil, sin cuenta y sin analítica
- Los XML y la biblioteca se cifran con una clave guardada en el hardware seguro del móvil
- Bloqueo opcional con huella, rostro o PIN del dispositivo
- Nunca pide tu e.firma, tu CSD (.cer/.key) ni tu contraseña del SAT

### Biblioteca gratuita y pro

La app está en español e inglés. Este visor de facturas lee el propio archivo y no valida facturas con el SAT. No está afiliado al SAT.

- La biblioteca gratuita guarda hasta 50 facturas y todas siguen visibles
- Pro quita el límite de 50 facturas
- Pro añade carpetas para organizar facturas por cliente, año o tema
- Pro añade exportación en lote a CSV y PDF para tu contador
- Pro añade una copia de seguridad cifrada para pasar tu biblioteca a un móvil nuevo

## Capturas

- [Screenshot 1](https://werkalio.com/cfdi-invoice-viewer/screen-1.png)
- [Screenshot 2](https://werkalio.com/cfdi-invoice-viewer/screen-2.png)
- [Screenshot 3](https://werkalio.com/cfdi-invoice-viewer/screen-3.png)
- [Screenshot 4](https://werkalio.com/cfdi-invoice-viewer/screen-4.png)
- [Screenshot 5](https://werkalio.com/cfdi-invoice-viewer/screen-5.png)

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
