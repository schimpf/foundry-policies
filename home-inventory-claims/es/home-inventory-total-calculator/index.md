# Calculadora de inventario del hogar por habitación

> Suma tu inventario por habitaciones para el seguro. Con cantidad, precio de compra y valor de reposición ves el total de cada habitación.

- Web: https://apps.schimpf.es/home-inventory-claims/es/home-inventory-total-calculator/
- App: Kept: Inventario para seguro, https://apps.schimpf.es/home-inventory-claims/es/index.md
## Cómo se calcula el total

Home Inventory Claims valora cada línea de objeto igual que esta calculadora:

- Valor de la línea = valor de una unidad x cantidad.
- El valor de una unidad es el valor de reposición. Si está vacío, se usa el precio de compra. Si los dos están vacíos, la línea cuenta como 0.
- Total de la habitación = suma de los valores de línea de la habitación.
- Total general = suma de los totales de todas las habitaciones.

Escribe el precio de una unidad y fija la cantidad aparte. Para cuatro sillas a 85 cada una, escribe 85 y cantidad 4. Con 340 y cantidad 4 la calculadora contaría 1360.

## Ejemplo resuelto

| Habitación | Objeto | Cant. | Precio de compra | Valor de reposición | Valor de la línea |
|---|---|---|---|---|---|
| Salón | Televisor | 1 | 800 | 700 | 700 |
| Salón | Sofá | 1 | 950 | ninguno | 950 |
| Cocina | Sillas de comedor | 4 | 85 | ninguno | 340 |
| Cocina | Batidora | 1 | 60 | 90 | 90 |

- Salón: 700 + 950 = 1650
- Cocina: 340 + 90 = 430
- Total general: 1650 + 430 = 2080

El televisor cuenta con 700 porque tiene valor de reposición, y su precio de compra de 800 se ignora. La batidora cuenta con 90 por el mismo motivo, y sus 60 se ignoran.

## Lo que la calculadora no hace

- No deprecia nada. La app guarda una nota de depreciación como texto simple en cada objeto.
- No conoce los límites de tu póliza, tu franquicia ni si tu aseguradora paga el valor de reposición o el valor depreciado. Revisa el texto de la póliza.
- Tiene seis filas. La app guarda toda tu casa, con fotos, una foto del recibo y una foto del número de serie por objeto.
- La app muestra un subtotal por habitación en el PDF para la aseguradora y los mismos totales en la pantalla de inicio y en el widget.
- La moneda de la app sigue la configuración regional de tu móvil. Esta página muestra números sin moneda.

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/es/home-inventory-total-calculator/
