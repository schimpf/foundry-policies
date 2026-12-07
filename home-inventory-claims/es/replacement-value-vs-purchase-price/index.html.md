# Valor de reposición o precio de compra: calculadora

> Cómo suma un inventario del hogar los valores: valor de reposición, precio de compra, cantidad y totales por habitación, con ejemplo y calculadora.

- Web: https://apps.schimpf.es/home-inventory-claims/es/replacement-value-vs-purchase-price/
- App: Kept: Inventario para seguro, https://apps.schimpf.es/home-inventory-claims/es/index.md
Al hacer un inventario para reclamaciones, cada objeto puede tener dos cifras: el precio de compra (lo que pagaste) y el valor de reposición (lo que cuesta hoy uno nuevo equivalente). Esta página muestra qué cifra usa Kept, la app Home Inventory Claims, en sus totales y cómo las suma.

## Los dos valores

- **Precio de compra:** lo que pagaste, según el recibo. No cambia.
- **Valor de reposición:** lo que cuesta ahora comprar un objeto nuevo comparable. Sube o baja con el mercado.

Un portátil comprado por 1200 hace dos años puede costar 900 nuevo hoy. Una silla vintage comprada por 50 puede costar 300 reponerla. Ninguna de las dos cifras es la correcta en todos los casos. Lo que paga tu aseguradora depende del texto de tu póliza, así que comprueba si paga el valor de reposición o el valor depreciado del objeto.

Kept permite guardar los dos valores, más una nota de depreciación como "Comprado en 2021, desgaste leve". La nota es texto simple. Kept no calcula la depreciación.

## La fórmula que usa Kept

Para cada objeto:

**valor de la línea = (valor de reposición, o precio de compra si no hay valor de reposición, o 0) x cantidad**

Después:

- **total de la habitación** = suma de los valores de línea de todos los objetos de la habitación
- **total general** = suma de los totales de todas las habitaciones

Detalles:

1. Si un objeto tiene valor de reposición, Kept lo usa e ignora el precio de compra en el total.
2. Si no tiene valor de reposición pero sí precio de compra, Kept usa el precio de compra.
3. Si no tiene ninguno de los dos, el valor de la línea es 0.
4. El valor que escribes es el precio de una unidad. Kept lo multiplica por la cantidad.

El informe PDF y la pantalla de inicio usan las mismas cifras. La hoja de cálculo del ZIP cifrado tiene el precio de compra, el valor de reposición y el valor de la línea en columnas separadas.

## Ejemplo resuelto

Un salón y una cocina.

| Habitación | Objeto | Cant. | Precio de compra | Valor de reposición | Usado | Valor de la línea |
|---|---|---|---|---|---|---|
| Salón | Televisor | 1 | 800 | 700 | 700 | 700 |
| Salón | Sillas de comedor | 4 | 85 | ninguno | 85 | 340 |
| Salón | Portátil | 1 | 1200 | 900 | 900 | 900 |
| Cocina | Batidora | 1 | 60 | ninguno | 60 | 60 |

Totales por habitación:

- Salón: 700 + 340 + 900 = 1940
- Cocina: 60
- Total general: 1940 + 60 = 2000

El televisor muestra la primera regla: Kept cuenta 700 e ignora los 800. Las sillas muestran la segunda y la cuarta regla: 85 es el precio de compra de una silla, y Kept multiplica por 4.

## Calculadora

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/es/replacement-value-vs-purchase-price/

## Cómo introducir los valores en la app

- Escribe el precio de una unidad y fija la cantidad aparte. No escribas 340 por cuatro sillas y pongas además cantidad 4.
- Puedes escribir los importes como "2,799.00", "2.799,00" o "12,5". Kept interpreta el separador como lo querías decir. No se aceptan importes negativos.
- El dinero usa la moneda y el formato de tu móvil.
- Rellena el valor de reposición cuando puedas. Sin él, un precio de compra antiguo puede quedarse corto frente a lo que pagarías hoy.

Sin Premium, Kept admite 50 objetos y los totales cubren esos. Premium quita el límite y añade el informe PDF con un subtotal por habitación. Para el proceso completo, mira [inventario para seguro](../home-inventory-for-insurance/). Para la actualización anual de valores, mira la [lista de tareas](../home-inventory-checklist/).
