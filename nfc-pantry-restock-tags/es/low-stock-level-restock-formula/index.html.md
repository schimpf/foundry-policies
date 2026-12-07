# Stock mínimo y cantidad de reposición: fórmula

> Cómo fijar el stock mínimo y calcular cuánto comprar. Fórmula, ejemplos y una calculadora para la lista de reposición de tu despensa.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/es/low-stock-level-restock-formula/
- App: Pantry: Inventario NFC, https://apps.schimpf.es/nfc-pantry-restock-tags/es/index.md
El stock mínimo es la cantidad a la que quieres recibir un aviso. La cantidad de reposición es lo que compras cuando llega ese aviso. Esta página da las fórmulas que usa la app NFC Pantry Restock Tags para ambas cosas, con ejemplos resueltos y una calculadora.

## Stock mínimo: la regla

Un producto está bajo cuando se cumplen dos cosas:

1. Has fijado un stock mínimo mayor que 0.
2. La cantidad actual es igual o menor que ese mínimo.

En fórmula: **bajo = mínimo > 0 y cantidad <= mínimo**.

Un mínimo de 0 desactiva el aviso para ese producto. La cantidad puede ser cualquier número entero de 0 a 9.999.999, y el mínimo también.

## Cantidad de reposición: la fórmula

La cantidad sugerida devuelve el producto al doble de su stock mínimo:

**cantidad a comprar = 2 x mínimo - cantidad**, nunca menos de 1.

El factor 2 deja tras la reposición un margen de un mínimo completo por encima del punto de aviso.

### Ejemplos resueltos

| Producto | Mínimo | En stock | Cálculo | Comprar |
|---|---|---|---|---|
| Aceite de oliva (botellas) | 2 | 2 | 2 x 2 - 2 | 2 |
| Arroz (paquetes) | 3 | 1 | 2 x 3 - 1 | 5 |
| Café (paquetes) | 4 | 0 | 2 x 4 - 0 | 8 |
| Cinta adhesiva (rollos) | 1 | 1 | 2 x 1 - 1 | 1 |
| Harina (paquetes) | 2 | 3 | no está bajo, 2 x 2 - 3 = 1 | 1 |

La última fila muestra el suelo de 1. La app solo pone un producto en la lista de reposición cuando está bajo, así que este caso aparece solo si pides la cantidad a mano.

## Calculadora

An interactive calculator is on the web page: https://apps.schimpf.es/nfc-pantry-restock-tags/es/low-stock-level-restock-formula/

## Cuándo salta la alerta

La app envía una alerta cuando un cambio lleva un producto de por encima del mínimo al mínimo o por debajo. Ejemplo: mínimo 2, cantidad 3. Un toque de uso baja la cantidad a 2 y recibes una alerta. Un segundo toque de uso la baja a 1 y no envía nada, porque el producto ya estaba bajo. Si repones hasta 5 y más tarde baja de nuevo a 2, se envía una alerta nueva.

Si la pantalla de bloqueo oculta el contenido privado, la alerta no muestra el nombre del producto hasta que desbloqueas el móvil.

## La barra de stock

Cada fila de producto muestra una barra. La barra está llena al doble del mínimo y vacía en 0:

**relleno = cantidad / (2 x mínimo)**, limitado entre 0 y 1.

Para un mínimo de 4:

| Cantidad | Relleno | Estado |
|---|---|---|
| 8 o más | 100 % | no está bajo |
| 6 | 75 % | no está bajo |
| 4 | 50 % | bajo, en el mínimo |
| 2 | 25 % | bajo |
| 0 | 0 % | bajo, vacío |

Junto a la barra hay una etiqueta de texto, así que no necesitas fijarte en el color. Un producto con mínimo 0 muestra siempre la barra llena, porque no tiene punto de aviso.

## Dos ejemplos más

- **Estantería de tienda:** fundas de móvil, mínimo 5, 3 en stock. 2 x 5 - 3 = 7, así que la lista sugiere 7. Cuando compras 7 y registras la reposición, la cantidad es 10 y la barra está llena.
- **Cantidades grandes:** papel de impresora, mínimo 500, quedan 120 hojas. 2 x 500 - 120 = 880. Puedes cambiar la cantidad sugerida en la lista, hasta 9.999 por entrada.

## Elegir un mínimo

- Cuenta cuántas unidades gastas entre dos compras y fija el mínimo en ese número o un poco por encima.
- Para productos que tardan días en llegar, suma las unidades que gastas durante la espera.
- Empieza con el valor por defecto de 2 y ajústalo por producto cuando veas con qué rapidez baja el stock.

## Registra las cantidades con etiquetas NFC

Contar a mano sirve, pero un toque es más rápido. Con NFC Pantry Restock Tags pegas una etiqueta en la estantería, acercas el móvil y la cantidad cambia en 1 o en la cantidad que fijes. La app comprueba el mínimo en cada cambio y arma la lista de reposición por ti. Los pasos están en [cómo configurar un inventario NFC](../nfc-inventory-tracker-setup/), y qué etiquetas comprar, en [etiquetas NFC para inventario](../nfc-tag-types-for-inventory/).
