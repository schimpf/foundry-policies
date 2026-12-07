# Inventario NFC: configura la reposición al tocar

> Configura un inventario NFC para tu despensa o tienda: escribe etiquetas, repón al tocar y recibe alerta de stock bajo. Pasos y límites.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/es/nfc-inventory-tracker-setup/
- App: Pantry: Inventario NFC, https://apps.schimpf.es/nfc-pantry-restock-tags/es/index.md
Un inventario NFC te deja cambiar el stock acercando el móvil a una etiqueta. Esta guía explica cómo configurar uno para una despensa, un trastero o una tienda pequeña con NFC Pantry Restock Tags. Necesitas un móvil Android con NFC y unas cuantas etiquetas NFC.

## Qué necesitas

- Un móvil o una tableta Android con el NFC activado.
- Una etiqueta NFC por producto. Usa el tipo NTAG213 o mayor (consulta [etiquetas NFC para inventario](../nfc-tag-types-for-inventory/)).
- La app. No necesita cuenta y no tiene permiso de internet.

Si tu móvil no tiene NFC, puedes llevar la lista y cambiar las cantidades a mano.

## Paso 1: añade los productos

1. Abre la app y añade un producto con un nombre (hasta 60 caracteres), una unidad opcional como "botellas", la cantidad actual y un stock mínimo.
2. Repite con cada producto.

Sin Pro puedes guardar hasta 10 productos. Pro quita ese límite.

El stock mínimo decide cuándo recibes una alerta y qué entra en la lista de reposición. Cómo funciona se explica en [stock mínimo y cantidad de reposición](../low-stock-level-restock-formula/).

## Paso 2: escribe una etiqueta para cada producto

1. Abre el producto y elige la opción de escribir una etiqueta.
2. Acerca la parte trasera del móvil a una etiqueta en blanco.
3. Pégala en la estantería, el bote o la caja.

La etiqueta guarda un código aleatorio de 16 bytes y nada más. Nunca contiene el nombre del producto ni una cantidad, así que quien la lea con otro móvil no ve datos de stock. Todos los datos se quedan en la app.

Si una etiqueta ya contiene datos de otra persona, la app pregunta antes de sobrescribirla. Las etiquetas bloqueadas o demasiado pequeñas se rechazan con un mensaje.

## Paso 3: repón al tocar

1. Acerca la parte trasera del móvil a la etiqueta.
2. La cantidad sube al instante según tu paso.
3. Deshacer queda disponible 8 segundos.

El paso puede ser 1, 5, 10 o una cantidad propia hasta 9.999. La misma etiqueta cuenta una sola vez en 2 segundos, así que mantener el móvil mucho tiempo registra un solo cambio.

## Paso 4: registra el uso al tocar

Cuando saques algo, cambia el toque a Uso y la cantidad baja según el paso. En Ajustes eliges si un toque repone o gasta por defecto.

Un toque nunca crea ni borra un producto. Una etiqueta cuyo producto se borró muestra un mensaje de etiqueta desconocida y no cambia nada.

## Paso 5: recibe alertas de stock bajo

Cuando un producto baja a su stock mínimo, la app envía una alerta. Más toques mientras sigue bajo no envían más alertas. Desactiva las alertas en Ajustes si no las quieres.

## Paso 6: compra con la lista de reposición

- Cada producto bajo aparece en una lista con una cantidad sugerida: el doble del mínimo menos lo que tienes.
- Cambia cualquier cantidad antes de ir a comprar.
- Marca lo que has comprado y regístralo como repuesto de una vez.
- Comparte la lista como texto con la app que prefieras.

## Consulta el historial

Cada producto guarda un historial de cada reposición, uso y cambio manual con su hora. Muestra con qué rapidez se agota un producto y te ayuda a fijar un mínimo mejor.

## Exportación y copia de seguridad

La exportación a CSV para hojas de cálculo y la copia de seguridad cifrada con restauración necesitan Pro. El archivo de copia usa una contraseña que eliges tú, y la app no puede recuperarla si la pierdes.
