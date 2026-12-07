# Calculadora de toques NFC para reponer stock

> ¿Cuántos toques NFC lleva una entrega? Indica las unidades y tu paso para ver los toques, el stock nuevo y el exceso.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/es/tap-to-restock-taps-calculator/
- App: Pantry: Inventario NFC, https://apps.schimpf.es/nfc-pantry-restock-tags/es/index.md
## Cómo se calcula

Con NFC Pantry Restock Tags, cada toque en una etiqueta registra una reposición de un paso fijo. El paso es 1 por defecto y puedes fijarlo de 1 a 9.999. La misma etiqueta tocada de nuevo en menos de 2 segundos se ignora, así que mantener el móvil no registra dos veces.

- Toques = unidades de la entrega / paso, redondeado hacia arriba.
- Unidades registradas = toques x paso.
- Exceso = unidades registradas - unidades de la entrega.
- Stock nuevo = stock anterior + unidades registradas. La calculadora se detiene en 9.999.999, la mayor cantidad que puedes introducir para un producto.

Un toque suma siempre el paso completo. El último toque no puede sumar una cantidad parcial, así que un paso que no divide la entrega de forma exacta deja un exceso.

## Ejemplo resuelto

Llega una entrega de 24 latas. Tienes 3 latas en stock y un stock mínimo de 6.

| Paso | Toques | Unidades registradas | Exceso | Stock nuevo |
|---|---|---|---|---|
| 1 | 24 | 24 | 0 | 27 |
| 6 | 4 | 24 | 0 | 27 |
| 10 | 3 | 30 | 6 | 33 |

De estos pasos, el 6 es el más rápido que coincide exactamente con la entrega. Con un paso de 10 la cantidad quedaría 6 por encima. Puedes corregirlo con la edición de cantidad en la pantalla del producto o deshacer el último toque desde la hoja de resultado.

Para una entrega de 20 con un paso de 6, la calculadora muestra 4 toques, 24 unidades registradas y un exceso de 4.

## Qué no incluye la calculadora

- Los toques de uso funcionan igual en sentido contrario. El stock nunca baja de 0.
- En la app cambias entre reposición y uso, y cada toque aparece en el historial del producto con la opción de deshacer.
- La app comprueba el stock mínimo después de cada toque y envía una alerta cuando un producto lo cruza.
- La calculadora no lee ninguna etiqueta. Lo hace la app, y la etiqueta guarda solo un ID de producto mientras el móvil guarda todos los datos.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/es/tap-to-restock-taps-calculator/
