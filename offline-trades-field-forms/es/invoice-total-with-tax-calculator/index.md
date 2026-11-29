# Calculadora de presupuestos y facturas con IVA

> Calcula el total de un presupuesto o factura con IVA a partir de las líneas, con subtotal, descuentos, redondeo, un ejemplo y una calculadora.

- Web: https://apps.schimpf.es/offline-trades-field-forms/es/invoice-total-with-tax-calculator/
- App: Partes de trabajo con fotos, https://apps.schimpf.es/offline-trades-field-forms/es/index.md
Las facturas fallan por detalles pequeños, como el IVA aplicado sobre la cifra equivocada, un descuento aplicado dos veces o un céntimo de redondeo que hace que el total no coincida con la suma del cliente. Esta página muestra los pasos exactos, un ejemplo y una calculadora que puedes usar aquí mismo.

## Fórmula del total de presupuestos y facturas

Un presupuesto o una factura con un solo tipo de IVA sigue tres pasos:

1. **Total de línea** = cantidad × precio unitario, para cada línea.
2. **Subtotal** = la suma de todos los totales de línea.
3. **IVA** = subtotal × tipo de IVA. **Total** = subtotal + IVA.

Los precios de las líneas se introducen sin IVA. El IVA se añade una sola vez, al final, sobre el subtotal. Así la factura es fácil de comprobar, con un tipo y una cifra de IVA.

## Ejemplo práctico

Un técnico de calefacción factura mano de obra, una bomba y un descuento de cortesía. El tipo de IVA es del 21 %.

| Descripción | Cant. | Precio unitario | Total de línea |
|---|---|---|---|
| Mano de obra (horas) | 2,5 | 48,00 | 120,00 |
| Bomba | 1 | 86,40 | 86,40 |
| Descuento | 1 | -20,00 | -20,00 |

- Subtotal: 120,00 + 86,40 − 20,00 = 186,40
- IVA al 21 %: 186,40 × 0,21 = 39,144, redondeado 39,14
- Total: 186,40 + 39,14 = 225,54

El descuento es una línea con precio negativo. Como está dentro del subtotal, el IVA se calcula sobre el importe reducido. Un anticipo ya cobrado funciona igual: introdúcelo como línea negativa.

## Calculadora

An interactive calculator is on the web page: https://apps.schimpf.es/offline-trades-field-forms/es/invoice-total-with-tax-calculator/

## Reglas de redondeo

El dinero no tiene fracciones de céntimo, así que cada paso se redondea a la unidad más pequeña de la moneda. La app redondea hacia arriba en la mitad: un valor que termina justo en medio céntimo se aleja de cero.

- Se redondea cada total de línea y después, una vez más, el IVA.
- Ejemplo: 1,5 × 3,33 = 4,995, que se redondea a 5,00.
- Ejemplo: el IVA de un subtotal de 10,50 al 21 % es 2,205, que se redondea a 2,21.

La app guarda todos los importes como céntimos enteros y nunca usa números de coma flotante, así que el resultado es siempre el mismo. Redondear el IVA una vez sobre el subtotal, y no por línea, evita diferencias entre las líneas y el total.

Algunas monedas, como el yen japonés, no tienen unidad menor. La app lee el número de decimales del código de la moneda, así que esos importes se redondean a unidades enteras.

## Errores frecuentes

- **IVA sobre IVA.** No sumes IVA a precios que ya lo incluyen. Introduce los precios sin IVA y deja que el total lo añada.
- **Descuento después del IVA.** Si restas un descuento del total en lugar del subtotal, el cliente paga IVA sobre el descuento.
- **Tipos mezclados.** Si una parte del trabajo lleva otro tipo de IVA, sepárala en dos facturas o pregunta a tu gestor cómo mostrarla. La app usa un tipo por documento.
- **Cantidad en minutos.** Usa horas con decimales: 90 minutos son 1,5 y 20 minutos son 0,333.

## Qué tipo de IVA usar

El tipo depende de dónde trabajas y de lo que vendes. Consúltalo con tu gestor o con la Agencia Tributaria. Esta página no indica un tipo para ningún país. El 21 % de arriba es solo un ejemplo.

## Presupuesto a factura en la obra con una app de partes de trabajo

En la app Android **Offline Trades Field Forms**, una app para partes de trabajo con firma y facturas, añades líneas con descripción, cantidad y precio unitario. La app hace las cuentas de arriba, suma el IVA con el tipo que fijas una vez en los ajustes y numera el documento sola (INV-0001, INV-0002 y siguientes, con un prefijo que puedes cambiar). La app está en inglés.

- Fija un tipo de IVA por defecto y cámbialo en cada documento si hace falta.
- Introduce descuentos y anticipos como líneas negativas.
- Los presupuestos firmados por el cliente en la pantalla pasan a factura con un toque.
- Las facturas tienen fecha de vencimiento, un interruptor de pagada y una marca de vencida.
- Todo funciona sin conexión y la factura sale de tu móvil en PDF con el menú de compartir.
