# Etiquetas NFC para inventario: NTAG213, 215 o 216

> Qué etiquetas NFC comprar para tu inventario: memoria de NTAG213, NTAG215 y NTAG216 y cuánto espacio necesita una etiqueta de despensa.

- Web: https://apps.schimpf.es/nfc-pantry-restock-tags/es/nfc-tag-types-for-inventory/
- App: Pantry: Inventario NFC, https://apps.schimpf.es/nfc-pantry-restock-tags/es/index.md
Cualquier etiqueta NFC que compres para un inventario debe tener espacio para los datos que escribes. La app NFC Pantry Restock Tags escribe muy poco, así que basta el tipo más pequeño y habitual. Esta página compara los tres tipos NTAG y muestra el tamaño de los datos que escribe la app.

## Memoria de los NTAG

Fuente: NXP Semiconductors, hoja de datos "NTAG213/215/216 NFC Forum Type 2 Tag compliant IC". Comprueba la revisión vigente al comprar.

| Tipo | Memoria de usuario | Cabe el registro de la despensa |
|---|---|---|
| NTAG213 | 144 bytes | Sí |
| NTAG215 | 504 bytes | Sí |
| NTAG216 | 888 bytes | Sí |

Los tres son etiquetas NFC Forum Type 2, y los móviles Android con NFC las leen y las escriben.

## Cuántos datos escribe la app

La app escribe un registro NDEF de tipo externo `schimpf.es:pantry`. La carga útil es el ID aleatorio de 16 bytes del producto.

| Parte | Bytes |
|---|---|
| Cabecera del registro, longitud del tipo, longitud de la carga | 3 |
| Nombre del tipo `schimpf.es:pantry` | 17 |
| Carga útil (ID del producto) | 16 |
| Registro completo | 36 |

El formato de la etiqueta añade unos bytes más para su envoltorio, así que el mensaje entero queda por debajo de 45 bytes. El NTAG213 tiene unas tres veces ese espacio.

## Cuál comprar

- **NTAG213:** el tamaño más pequeño que admite la app. Úsalo para estanterías, botes y cajas.
- **NTAG215 o NTAG216:** funcionan igual en la app. Te sirven cuando es más fácil encontrar un pack de ese tipo en el tamaño o el acabado que quieres.
- Las etiquetas bloqueadas o demasiado pequeñas no se pueden escribir. La app te avisa y puedes usar otra etiqueta.

## Reutilizar una etiqueta

Una etiqueta con datos de otra app pide tu confirmación antes de que la app la sobrescriba. Una etiqueta en blanco no necesita confirmación. Si borras un producto, su etiqueta no se borra, pero un toque en ella no registra nada y muestra un mensaje de etiqueta desconocida.

## Prueba antes de pegar

1. Escribe la etiqueta y acércala una vez al móvil.
2. Comprueba que la cantidad del producto cambia según el paso que fijaste.
3. Despégala, pégala en la estantería y toca de nuevo.

Lleva un minuto por etiqueta y detecta etiquetas defectuosas y malos sitios sobre metal antes de que estén en la pared.

## Etiquetas para despensa o tienda

- **Estanterías metálicas y latas:** el metal bloquea la señal NFC. Compra etiquetas marcadas como "on-metal" o pon un separador bajo una etiqueta normal.
- **Frío y humedad:** elige etiquetas plastificadas o de resina epoxi para congelador y nevera.
- **Tamaño:** las etiquetas redondas de 25 a 30 mm son fáciles de localizar con el móvil. Colócalas donde llegues con una mano.
- **Botes de cristal:** pega la etiqueta en la tapa o en el lateral donde se apoya la parte trasera del móvil.

## Dónde acercar el móvil

La antena NFC está en la parte trasera de la mayoría de los móviles, a menudo cerca de la cámara o en el centro. Acerca ese punto a la etiqueta durante aproximadamente un segundo. Si la cantidad no cambia, mueve el móvil despacio hasta que cambie.

## Siguientes pasos

Con las etiquetas en la estantería, escribe una por producto y repón al tocar. Los pasos están en [cómo configurar un inventario NFC](../nfc-inventory-tracker-setup/). Para decidir cuándo cuenta un producto como bajo, consulta [stock mínimo y cantidad de reposición](../low-stock-level-restock-formula/).
