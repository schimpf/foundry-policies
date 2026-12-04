# PDF con texto buscable: escanear documentos en Android

> Crea un PDF con texto buscable en Android: escanea documentos y añade una capa de texto con OCR en un lector y escáner PDF privado.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/es/make-scanned-pdf-searchable/
- App: Lector y escáner PDF, https://apps.schimpf.es/offline-pdf-reader-and-scanner/es/index.md
Escaneas documentos a PDF, abres el archivo, buscas una palabra y aparece "Sin coincidencias". La página muestra la palabra, pero el archivo solo guarda una foto de ella. Un escáner de documentos privado en el móvil puede añadir el texto que falta sin subir nada.

## Por qué un PDF escaneado no tiene texto buscable

Una página PDF puede contener dos tipos de contenido:

- Los objetos de texto son caracteres reales con fuente y posición. Buscar, copiar y resaltar funcionan sobre ellos.
- Las imágenes son una foto de la página. Ves palabras en la pantalla, pero el archivo no tiene ningún carácter.

Un escaneo con la cámara produce solo una imagen. Un PDF exportado desde Word o desde una web suele tener texto real. Por eso la búsqueda falla en los escaneos y funciona en documentos hechos en el ordenador.

## Cómo comprobar si tu PDF tiene capa de texto

1. Abre el PDF en un lector.
2. Busca una palabra que veas en la página.
3. Intenta seleccionar una línea con una pulsación larga.

Si la búsqueda no encuentra nada y no puedes seleccionar texto, la página es solo una imagen.

## Qué hace el OCR

OCR significa reconocimiento óptico de caracteres. El programa examina la imagen, encuentra líneas de texto y deduce qué caracteres son. Después escribe esos caracteres en el PDF como una capa invisible sobre la imagen.

- La página se ve exactamente igual.
- Buscar, copiar y resaltar funcionan ahora en la página.
- La imagen original se queda en el archivo.

La precisión depende del escaneo. Las páginas nítidas, planas y bien iluminadas con texto impreso dan los mejores resultados. Las fotos borrosas, las sombras, la letra manuscrita y las fuentes poco comunes dan más errores.

## Escáner de documentos con OCR: un lector y escáner PDF privado

Esta app ejecuta el reconocimiento de texto en tu móvil con el modelo latino incluido de Google ML Kit. No se sube nada y la app no tiene permiso de internet. El reconocimiento de texto es una función Pro (compra única).

### Opción 1: escanear documentos y obtener un PDF con texto buscable

1. Abre **Ajustes** y comprueba que **Hacer buscables los escaneos** está activado. Con Pro desbloqueado viene activado por defecto.
2. Pulsa **Escanear documento** en la pantalla de inicio.
3. Escanea las páginas y pulsa **Guardar escaneo**.
4. El reconocimiento de texto empieza al guardar. El progreso aparece en la fila del escaneo en la biblioteca.

El resultado reemplaza el escaneo, así que tienes un archivo por escaneo.

### Opción 2: hacer buscable un PDF que ya tienes

1. Abre en el lector el PDF que solo tiene imágenes.
2. Busca una palabra. La app avisa de que no hay capa de texto y pregunta si quieres hacerlo buscable.
3. Confirma. La app inicia el reconocimiento de texto.

Con un PDF importado, la app guarda el resultado como una copia en la biblioteca con el nombre "(buscable)". El archivo original no cambia.

### Opción 3: después de añadir páginas

Si añades páginas a un escaneo guardado en el editor de páginas, las páginas nuevas también pasan por el reconocimiento de texto. Guardar reemplaza el escaneo.

## Qué ocurre durante el reconocimiento

- Cada página se renderiza a 2480 píxeles de ancho. En una página A4 son unos 300 ppp, una resolución habitual para OCR.
- El modelo de alfabeto latino lee cada página y devuelve líneas de texto con sus posiciones.
- La app escribe todas las líneas en el PDF como texto invisible y luego reemplaza el archivo una sola vez.
- Se ejecuta como trabajo normal en segundo plano. Puedes salir de la app mientras termina.
- Si tarda más de 30 minutos o falla, el escaneo se marca como fallido. El archivo se queda como estaba.

Los documentos largos tardan más, porque cada página se procesa una por una.

## Límites que conviene conocer

- Solo funciona el alfabeto latino. Funcionan el español, el inglés, el alemán y otros idiomas escritos con letras latinas. No se admiten cirílico, griego, árabe, chino, japonés ni coreano.
- El reconocimiento de texto necesita Pro. Leer, escanear sin más y buscar texto en PDF que ya tienen texto no necesitan Pro.
- Escanear y Pro necesitan los servicios de Google Play. Leer PDF funciona sin ellos.
- El OCR puede leer un 5 como un 6. Compara importes, fechas y números de documento con la página.

## Después del reconocimiento: buscar y resaltar

Cuando una página tiene capa de texto puedes:

1. Pulsar el icono de búsqueda en el lector y escribir una palabra.
2. Usar los botones de siguiente y anterior para saltar entre coincidencias.
3. Mantener pulsado y arrastrar sobre el texto para resaltarlo (resaltar texto en PDF). Los resaltados son anotaciones PDF estándar, así que otros lectores también los muestran. La app los guarda como una copia en tu biblioteca y nunca cambia el original.

## Preguntas

### ¿El OCR hace el archivo más grande?

Un poco. La capa de texto es pequeña comparada con las imágenes de las páginas.

### ¿Puedo buscar antes del OCR?

No. Sin capa de texto no hay nada que buscar. Ejecuta primero el reconocimiento.

### ¿Se envía mi escaneo a un servidor?

No. El reconocimiento se ejecuta en el móvil y la app no tiene permiso de internet.

## Pruébalo

Offline PDF reader and scanner es un escáner de documentos y lector y escáner PDF privado. Escanea una página, espera a que termine el reconocimiento y busca una palabra en ella.
