# Presupuesto de fontanería: total, impuesto y depósito

> Suma las líneas de un presupuesto de fontanería, aplica impuesto solo a las sujetas a él y obtén el total y el depósito. Redondea como la app.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/es/plumbing-estimate-total-calculator/
- App: Plumber Invoice: Presupuestos, https://apps.schimpf.es/offline-plumber-invoice-app/es/index.md
## Cómo se calcula el total del presupuesto

Un presupuesto de fontanería es una lista de líneas. Cada línea es una cantidad por un precio unitario, y marcas cada línea como sujeta a impuesto o no. El total sale en cuatro pasos.

1. Total de línea = cantidad × precio unitario, redondeado al céntimo (la mitad hacia arriba).
2. Subtotal = suma de todos los totales de línea.
3. Impuesto sobre ventas = suma de los totales de las líneas sujetas × tipo de impuesto, redondeado al céntimo.
4. Total = subtotal + impuesto. Depósito = total × porcentaje de depósito, redondeado igual.

Las cantidades pueden tener hasta 3 decimales, así que valen 2,5 horas o 12,375 m. El impuesto se aplica una sola vez a toda la base sujeta, por eso se redondea una sola vez.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/es/plumbing-estimate-total-calculator/

La calculadora usa el punto como separador decimal (1.20) y trabaja en dólares con el impuesto sobre ventas (sales tax) de los estados de EE. UU.

## Ejemplo: renovar las tuberías de un baño

| Línea | Cant. | Precio unitario | Sujeta a impuesto | Total de línea |
|-------|-------|-----------------|-------------------|----------------|
| Tubería PEX, 3/4 in | 100 m | 1,20 $ | sí | 120,00 $ |
| Accesorios y válvulas | 1 | 292,00 $ | sí | 292,00 $ |
| Mano de obra | 6 h | 50,00 $ | no | 300,00 $ |

- Subtotal: 712,00 $
- Base sujeta a impuesto: 120,00 $ + 292,00 $ = 412,00 $
- Impuesto del 8,25 %: 412,00 $ × 0,0825 = 33,99 $
- Total: 745,99 $
- Depósito del 30 %: 223,797 $, redondeado a 223,80 $
- Saldo tras el depósito: 522,19 $

Si marcas la mano de obra como sujeta a impuesto, el impuesto pasa a 58,74 $ y el total a 770,74 $. Que la mano de obra lleve impuesto depende del estado y del tipo de trabajo, así que consulta la norma en la agencia tributaria de tu estado.

## Lo que la calculadora no tiene en cuenta

- Tiene tres líneas. Un presupuesto real suele tener diez o más.
- No elige precios de una lista ni suma un recargo a tu coste.
- Usa un solo tipo de impuesto combinado (estado, condado y ciudad juntos).
- No guarda el cliente, la dirección de la obra ni la firma.
- No guarda nada. Si cierras la página, los números desaparecen.

## Del presupuesto a la factura en la app

Offline Plumber Invoice App hace presupuestos de fontanería para fontaneros que trabajan solos y usa estas reglas. Añades líneas de tu lista de precios fontanería o escribes texto libre. El impuesto y el depósito se actualizan mientras escribes. El cliente firma el presupuesto con el dedo en la pantalla, y un toque convierte el presupuesto firmado en una factura con las mismas líneas.

La app funciona sin cobertura. Puedes preparar el presupuesto en un sótano y enviar el PDF más tarde desde la bandeja de salida.
