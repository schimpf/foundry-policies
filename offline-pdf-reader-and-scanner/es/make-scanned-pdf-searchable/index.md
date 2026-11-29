# Buscar texto en PDF: escanear documentos con OCR

> Por qué un PDF escaneado no tiene texto y cómo este lector y escáner PDF privado crea un PDF con texto buscable en Android, sin conexión.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/es/make-scanned-pdf-searchable/
- App: Lector y escáner PDF, https://apps.schimpf.es/offline-pdf-reader-and-scanner/es/index.md
Escaneas documentos a PDF, abres el archivo, escribes una palabra en el buscador y sale «Sin coincidencias». La página muestra palabras, pero el archivo solo contiene una imagen de ellas. Esta página explica por qué pasa, cómo comprobarlo y cómo conseguir un PDF con texto buscable en Android con un escáner de documentos privado que no sube nada.

## Por qué un PDF escaneado no tiene texto buscable

Una página PDF puede tener dos tipos de contenido:

- Los objetos de texto son caracteres reales con una fuente y una posición. Buscar, copiar y resaltar funcionan con ellos.
- Las imágenes son una foto de la página. Ves palabras en la pantalla, pero el archivo no tiene ningún carácter.

Un escaneo con la cámara produce solo una imagen. Un PDF exportado desde Word o desde una página web suele tener texto real. Por eso la búsqueda falla en los escaneos y funciona en los documentos hechos en un ordenador.

## Cómo comprobar si tu PDF tiene capa de texto

1. Abre el PDF en un lector.
2. Busca una palabra que veas en la página.
3. Intenta seleccionar una línea con una pulsación larga.

Si la búsqueda no encuentra nada y no puedes seleccionar texto, la página es solo una imagen.

## Qué hace el OCR

OCR significa reconocimiento óptico de caracteres. El programa mira la imagen, encuentra líneas de texto y deduce qué caracteres son. Después escribe esos caracteres en el PDF como una capa invisible sobre la imagen.

- La página se ve exactamente igual.
- Buscar, copiar y resaltar ya funcionan en la página.
- La imagen original sigue en el archivo.

La precisión depende del escaneo. Las páginas nítidas, planas y bien iluminadas con texto impreso dan los mejores resultados. Las fotos borrosas, las sombras, la letra manuscrita y las fuentes poco comunes dan más errores.

## Escanear documentos a PDF con OCR: Offline PDF reader and scanner

Este escáner PDF hace el reconocimiento de texto en tu móvil con el modelo latino de Google ML Kit incluido en la app. No se sube nada y la app no tiene permiso de internet. El reconocimiento de texto es una función Pro (compra única).

### Opción 1: escanear y obtener un PDF con texto buscable

1. Abre **Ajustes** y comprueba que **Hacer buscables los escaneos** esté activado. Con Pro desbloqueado viene activado por defecto.
2. Toca **Escanear documento** en la pantalla de inicio.
3. Escanea las páginas y toca **Guardar escaneo**.
4. El reconocimiento de texto empieza al guardar. El progreso aparece en la fila del escaneo en la biblioteca.

El resultado reemplaza el escaneo, así que tienes un archivo por escaneo.

### Opción 2: hacer buscable un PDF que ya tienes

1. Abre en el lector el PDF que solo tiene imágenes.
2. Busca una palabra. La app avisa de que no hay capa de texto y pregunta si quieres hacerlo buscable.
3. Confirma. La app inicia el reconocimiento de texto.

En un PDF importado, la app guarda el resultado como una copia en la biblioteca con el nombre terminado en «(buscable)». El archivo original no cambia.

### Opción 3: después de añadir páginas

Cuando añades páginas a un escaneo guardado en el editor de páginas, las páginas nuevas también pasan por el reconocimiento de texto. Al guardar se reemplaza el escaneo.

## Qué ocurre durante el reconocimiento

- Cada página se renderiza con 2480 píxeles de ancho. En una página A4 son unos 300 ppp, una resolución habitual para OCR.
- El modelo de alfabeto latino lee cada página y devuelve líneas de texto con sus posiciones.
- La app escribe todas las líneas en el PDF como texto invisible y luego reemplaza el archivo una sola vez.
- Se ejecuta como trabajo normal en segundo plano. Puedes salir de la app mientras termina.
- Si tarda más de 30 minutos o falla, el escaneo se marca como fallido. El archivo se queda como estaba.

Los documentos largos tardan más, porque cada página se procesa una detrás de otra.

## Límites que debes conocer

- Solo funciona el alfabeto latino. El español, el inglés, el alemán y otros idiomas escritos con letras latinas funcionan. El cirílico, el griego, el árabe, el chino, el japonés y el coreano no se admiten.
- El reconocimiento de texto necesita Pro. Leer, escanear sin más y buscar en PDF que ya tienen texto no necesitan Pro.
- Escanear y Pro necesitan los servicios de Google Play. Leer PDF funciona sin ellos.
- El OCR puede leer un 5 como un 6. Compara importes, fechas y números como el IBAN o el NIF con la página.

## Después del reconocimiento: buscar y resaltar

Cuando una página tiene capa de texto puedes:

1. Tocar el icono de búsqueda en el lector y escribir una palabra.
2. Usar los botones de coincidencia siguiente y anterior para saltar entre resultados.
3. Mantener pulsado y arrastrar sobre el texto para resaltarlo. Los resaltados son anotaciones PDF estándar, así que otros lectores también los muestran. La app los guarda como copia en tu biblioteca y nunca cambia el original.

## Preguntas

### ¿El OCR hace el archivo más grande?

Un poco. La capa de texto es pequeña comparada con las imágenes de las páginas.

### ¿Puedo buscar antes del OCR?

No. Sin capa de texto no hay nada que buscar. Primero ejecuta el reconocimiento.

### ¿Se envía mi escaneo a un servidor?

No. El reconocimiento se hace en el móvil y la app no tiene permiso de internet.

## Pruébalo

Offline PDF reader and scanner es un lector y escáner PDF privado. Escanea una página, espera a que termine el reconocimiento y busca una palabra en ella.
