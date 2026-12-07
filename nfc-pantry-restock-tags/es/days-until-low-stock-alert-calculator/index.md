# Calculadora: días hasta la alerta de stock bajo

> Calcula en cuántos días tu inventario NFC avisará de stock bajo y cuándo se vacía la estantería, según tu consumo diario.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/es/days-until-low-stock-alert-calculator/
- App: Pantry: Inventario NFC, https://apps.schimpf.es/nfc-pantry-restock-tags/es/index.md
## Cómo se calcula

La calculadora usa la regla de la app NFC Pantry Restock Tags. Un producto está bajo cuando su stock mínimo es mayor que 0 y la cantidad es igual o menor que ese mínimo. La app envía una alerta en el momento en que un cambio lleva el producto de por encima del mínimo al mínimo o por debajo.

La calculadora pide tres números: unidades en stock, el stock mínimo y las unidades que consumes de media al día.

- Días hasta la alerta = (stock - mínimo) / consumo diario, redondeado hacia arriba al siguiente día entero.
- Días hasta quedarse sin stock = stock / consumo diario, redondeado hacia arriba.
- Unidades que comprar cuando llega la alerta = 2 x mínimo - stock en ese momento, nunca menos de 1.

Un mínimo de 0 desactiva la alerta, así que para ese producto la calculadora solo muestra el día en que se vacía. Si el stock ya está en el mínimo o por debajo, el producto está bajo ahora y no llegará ninguna alerta, porque la app avisa solo al pasar de por encima a por debajo.

## Ejemplo resuelto

Bebida de avena, 14 briks en stock, stock mínimo 4, consumo de 2 briks al día.

| Paso | Cálculo | Resultado |
|---|---|---|
| Briks que gastar antes de la alerta | 14 - 4 | 10 |
| Días hasta la alerta | 10 / 2 | 5 días |
| Días hasta quedarse sin stock | 14 / 2 | 7 días |
| Stock el día 5 | 14 - 5 x 2 | 4 |
| Cantidad que comprar el día 5 | 2 x 4 - 4 | 4 |

La alerta llega el día 5 y te quedan 2 días para comprar antes de que se vacíe la estantería. Con un mínimo de 6, la alerta llegaría a los 4 días y te dejaría 3 días de margen.

## Qué no incluye la calculadora

- El consumo real varía. Usa la media de las últimas semanas.
- La app registra la cantidad real. Cada toque en una etiqueta NFC suma o resta 1 o el paso que hayas fijado, y el historial de cada producto muestra lo que has gastado de verdad.
- La app envía la alerta en el móvil cuando la cantidad cruza el mínimo, así que no tienes que vigilar ninguna fecha.
- El plazo de entrega no cuenta. Si un producto tarda 3 días en llegar, fija el mínimo para que la alerta salte al menos 3 días antes de quedarte sin stock.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/es/days-until-low-stock-alert-calculator/
