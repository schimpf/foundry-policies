# Calculadora de lista de reposición para la despensa

> Anota tus productos con stock y stock mínimo. Verás cuáles están bajos y cuánto comprar, como en la lista de reposición de la app.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/es/pantry-restock-list-calculator/
- App: Pantry: Inventario NFC, https://apps.schimpf.es/nfc-pantry-restock-tags/es/index.md
## Cómo se arma la lista

La calculadora sigue la lista de reposición de la app NFC Pantry Restock Tags. Cada fila tiene un nombre, las unidades en stock y un stock mínimo.

1. Un producto está bajo cuando su mínimo es mayor que 0 y su stock es igual o menor que el mínimo.
2. Solo los productos bajos entran en la lista. Los que están por encima del mínimo quedan fuera, igual que los de mínimo 0.
3. La cantidad sugerida para un producto bajo es 2 x mínimo - stock, nunca menos de 1.
4. El total es la suma de las cantidades sugeridas.

Deja una fila vacía para saltarla. Los nombres son solo etiquetas y no cambian el resultado.

## Ejemplo resuelto

Cinco productos de la despensa, como se rellenan arriba.

| Producto | Stock | Mínimo | ¿Bajo? | Cálculo | Comprar |
|---|---|---|---|---|---|
| Pasta | 3 | 4 | sí | 2 x 4 - 3 | 5 |
| Tomate en lata | 12 | 6 | no | | |
| Café | 0 | 3 | sí | 2 x 3 - 0 | 6 |
| Arroz | 5 | 2 | no | | |
| Aceite de oliva | 1 | 2 | sí | 2 x 2 - 1 | 3 |

Tres de los cinco productos están bajos y la compra suma 14 unidades. Cada compra devuelve el producto al doble de su mínimo, así que la próxima alerta queda a un mínimo completo de consumo.

## Qué no incluye la calculadora

- La app lleva el stock por ti. Un toque en la etiqueta NFC de la estantería suma o resta 1 o el paso que hayas fijado, así que no escribes cantidades.
- La app arma sola la lista de reposición y envía una notificación cuando un producto cruza su mínimo.
- Puedes cambiar una cantidad de la lista antes de comprar, hasta 9.999 por entrada.
- El historial de cada producto muestra cada reposición y cada uso, con la hora de cada cambio.
- La calculadora no recuerda tus filas. La app guarda los productos en el móvil y funciona sin internet.

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/es/pantry-restock-list-calculator/
