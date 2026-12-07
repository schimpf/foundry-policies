# Inventario para seguro del hogar: habitación por habitación

> Cómo hacer un inventario para seguro por habitaciones: qué anotar de cada objeto, qué fotos hacer y cómo guardar el archivo a salvo.

- Web: https://apps.schimpf.es/home-inventory-claims/es/home-inventory-for-insurance/
- App: Kept: Inventario para seguro, https://apps.schimpf.es/home-inventory-claims/es/index.md
Un inventario para seguro es una lista de lo que tienes, con pruebas. Después de un incendio, una inundación o un robo no te acordarás de cada objeto. Un inventario por habitaciones, con fotos y valores, te da algo que entregar a tu aseguradora.

Esta guía muestra los pasos en el orden en que los usa Kept, la app Home Inventory Claims. La interfaz de la app está por ahora en inglés.

## Qué anotar de cada objeto

Anota estos campos de cada objeto. Los tres primeros son los más importantes.

| Campo | Qué escribir | Para qué sirve |
|---|---|---|
| Nombre | "Televisor Samsung de 55 pulgadas" en vez de "televisor" | Tu aseguradora puede valorar un modelo concreto |
| Fotos | Una o dos del objeto entero | Muestra que existía y en qué estado estaba |
| Valor de reposición | Lo que cuesta uno nuevo hoy | La cifra de la que parten la mayoría de las reclamaciones |
| Cantidad | 4 para cuatro sillas de comedor | Una línea en vez de cuatro |
| Precio y fecha de compra | Lo que pagaste y cuándo | Respalda tu valor |
| Foto del recibo | El recibo o el correo del pedido | Prueba de compra |
| Número de serie | Como texto y como foto de la etiqueta | Identifica la unidad exacta |
| Nota de depreciación | "Comprado en 2021, funciona bien" | Muestra la antigüedad y el estado |

Kept guarda todo esto en un solo formulario por objeto. También tiene un campo de código de barras. El escaneo con la cámara rellena el código en tu móvil y no se consulta nada en internet.

## Paso 1: Anota tus habitaciones

Empieza por las habitaciones que tienes. Kept empieza con salón, cocina, dormitorio y baño. El resto lo añades tú: pasillo, garaje, trastero, despacho, terraza. Puedes renombrar o borrar cualquier habitación.

Pon los espacios de almacenaje como habitaciones propias si guardan mucho. Un garaje con herramientas, bicicletas y un congelador es más fácil de terminar como una habitación que como parte de "otros".

## Paso 2: Recorre una habitación cada vez

Elige una habitación y trabaja en un orden fijo, por ejemplo en el sentido de las agujas del reloj desde la puerta. Después haz lo mismo con la siguiente.

1. Abre cada cajón, armario y estante. Los objetos que olvidas suelen estar dentro.
2. Fotografía cada objeto de valor donde está.
3. Añade el objeto: nombre, cantidad, valor de reposición.
4. De todo lo que quieras poder demostrar, fotografía el recibo y la etiqueta del número de serie.
5. Marca la habitación como terminada.

Kept tiene un recorrido guiado que te lleva por las habitaciones en este orden. Cada habitación muestra cuántos objetos tiene, su valor total y si ya la has terminado. La pantalla de inicio suma el valor de reposición de toda la casa.

## Paso 3: Graba un vídeo de la habitación

Un vídeo corto de cada habitación muestra cómo estaban colocadas las cosas y recoge objetos que no apuntaste. Kept graba hasta 60 segundos por habitación en 720p, guarda el vídeo cifrado y lo reproduce dentro de la app.

Camina despacio, abre puertas y cajones y di en voz alta lo que ves. Sin Premium, Kept admite un vídeo por casa, así que úsalo en la habitación con más objetos. Premium no tiene límite de vídeos.

## Paso 4: Conoce los límites

Sin Premium, Kept admite 50 objetos. Los objetos que ya añadiste se quedan si pasas de esa cifra. Premium quita los límites de 50 objetos y un vídeo y añade las exportaciones del paso siguiente.

Si tienes más de 50 cosas, empieza por los objetos de más valor: electrónica, joyas, instrumentos, herramientas, electrodomésticos. Agrupa los de poco valor con una cantidad, por ejemplo "Toallas de baño, cantidad 12".

## Paso 5: Crea el informe para tu aseguradora

Kept no presenta reclamaciones ni se pone en contacto con tu aseguradora. Crea dos archivos que envías tú.

- **Informe PDF:** un documento con miniatura, cantidad, valor, número de serie y estado del recibo de cada objeto, un subtotal por habitación y un total general.
- **ZIP cifrado:** una hoja de cálculo (inventory.csv) con una fila por objeto, más todas las fotos, protegido con AES-256 y una contraseña que eliges tú. Los vídeos de las habitaciones son opcionales. La contraseña debe tener al menos 10 caracteres.

Kept te pide confirmar que una contraseña perdida del ZIP no se puede recuperar. Apúntala en un sitio que no sea el móvil.

Comparte el archivo con el menú de compartir de Android. Cópialo también en otro sitio que no sea el móvil, como un ordenador o el correo de un familiar. Kept puede recordártelo una semana después de una exportación.

## Paso 6: Mantenlo al día

Actualiza los valores una vez al año y añade las compras nuevas en el plazo de un mes. La [lista para casos de desastre](../home-inventory-checklist/) de Kept lo convierte en tareas que marcas. Para ver cómo suma Kept tus totales, lee [valor de reposición y precio de compra](../replacement-value-vs-purchase-price/).

Pregunta a tu aseguradora qué documentos acepta y cómo define el valor que paga. Las pólizas son distintas y manda el texto de la póliza.

## Mantén el inventario privado

Tu inventario muestra dónde están las cosas de valor. Kept no necesita cuenta, no tiene nube ni permiso de internet. La base de datos, las fotos y los vídeos están cifrados con claves guardadas en el Android Keystore. Puedes activar un bloqueo de la app que pide huella, cara o bloqueo de pantalla.
