# Buscar archivos duplicados en Android: analizador

> Busca archivos duplicados en Android con un analizador de almacenamiento. Cómo prueba SHA-256 que dos archivos son iguales, un ejemplo y qué copia dejar.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/es/find-duplicate-files-on-android/
- App: Analizador de almacenamiento, https://apps.schimpf.es/ad-free-storage-analyzer/es/index.md
Los archivos duplicados llenan el móvil sin que lo notes. El mismo vídeo guardado dos veces, una descarga repetida o una foto copiada en dos carpetas. Si te preguntas qué ocupa espacio en el móvil, los duplicados son una de las respuestas. Esta página explica cómo buscar archivos duplicados, cómo comprobar que son copias exactas y cómo eliminarlos sin perder nada. Para los archivos que no tocas desde hace meses, consulta [buscar archivos antiguos en Android](../find-old-files-on-android/).

## Qué cuenta como duplicado

Un duplicado exacto tiene el mismo contenido, byte a byte. Puede tener otro nombre, otra carpeta u otra fecha. Dos fotos que solo se parecen no son duplicados exactos, porque sus bytes son distintos.

Comparar por nombre no es fiable. Dos archivos llamados `IMG_0042.jpg` pueden ser fotos distintas, y un vídeo guardado como `clip.mp4` y `clip (1).mp4` es el mismo archivo con dos nombres.

## Paso a paso: buscar duplicados a mano

1. Abre un gestor de archivos y entra en la carpeta que sospechas, por ejemplo Descargas.
2. Ordena por tamaño, de mayor a menor.
3. Busca archivos con exactamente el mismo tamaño en bytes. El número exacto aparece en los detalles del archivo.
4. Abre los dos archivos y compáralos.
5. Borra la copia que no necesitas.

Esto funciona con pocos archivos. Con cientos se vuelve lento. Además, no demuestra que dos archivos del mismo tamaño sean idénticos, porque archivos distintos pueden tener el mismo tamaño.

## Cómo una suma de comprobación prueba que dos archivos son iguales

Una suma de comprobación (checksum) es una huella corta calculada con cada byte de un archivo. SHA-256 es una función hash estándar (NIST, *FIPS PUB 180-4: Secure Hash Standard*, 2015). Da un resultado de 64 caracteres, como `9f86d081…`.

- Los archivos idénticos dan siempre el mismo SHA-256.
- Si cambia un solo byte, el resultado es completamente distinto.
- Que dos archivos diferentes den el mismo resultado no es una preocupación práctica.

Leer cada byte de un archivo grande lleva tiempo, así que un buen analizador trabaja en dos pasos:

1. **Agrupar por tamaño.** Un archivo con un tamaño que no tiene ningún otro no puede ser un duplicado. Se omite.
2. **Calcular el hash solo de los grupos.** Los archivos con el mismo tamaño reciben un SHA-256 de todo el archivo. Mismo resultado significa copia exacta.

### Ejemplo resuelto

Tu móvil tiene estos archivos:

| Archivo | Tamaño |
|---|---|
| `trip.mp4` | 48.201.330 bytes |
| `trip (1).mp4` | 48.201.330 bytes |
| `lecture.mp4` | 48.201.330 bytes |
| `notes.pdf` | 2.310.004 bytes |

1. `notes.pdf` tiene un tamaño único, así que se omite.
2. Los tres vídeos comparten tamaño, así que cada uno recibe un SHA-256.
3. `trip.mp4` y `trip (1).mp4` dan el mismo resultado. `lecture.mp4` da otro.
4. Resultado: un grupo de duplicados con dos archivos. Borrar una copia libera 48.201.330 bytes, unos 48,2 MB.

## Qué copia conservar

Conserva la copia más reciente. Es la que más probablemente editaste o moviste a propósito, y las copias antiguas suelen ser restos. Si dos copias tienen la misma fecha, da igual cuál elijas, porque el contenido es el mismo.

Conserva siempre al menos una copia de cada grupo. Si borras todas, el archivo desaparece.

## Buscar archivos duplicados con Storage Analyzer

Storage Analyzer es un analizador de espacio que también lista tus archivos más grandes ordenados por tamaño y encuentra duplicados exactos cuando tocas Scan. Sigue los dos pasos de arriba:

- Solo se revisan los archivos de 1 MB (1.000.000 bytes) o más. Los archivos pequeños ocupan poco espacio.
- Los archivos con el mismo tamaño se comparan con SHA-256 sobre todo el archivo. Solo se muestran copias reales.
- Los grupos se ordenan por el espacio que ganarías, el mayor primero.
- La copia más reciente viene preseleccionada para conservarla. Puedes cambiar la elección en cada archivo.
- Siempre se conserva al menos una copia.
- Un archivo que la app no puede leer queda fuera de los resultados. No se cuenta como copia.

Los archivos borrados pasan a la papelera de la app. Puedes deshacer justo después de borrar o restaurarlos desde la papelera durante 7 días. Después se eliminan para siempre. Los archivos se mueven dentro del mismo volumen de almacenamiento sin copiarse, así que es rápido incluso con vídeos grandes. Al desinstalar la app se vacía su papelera, así que restaura antes lo que quieras conservar.

La app encuentra solo duplicados exactos. No empareja fotos parecidas.

## Lista rápida

- Mismo tamaño y después misma suma de comprobación significa mismo archivo.
- Conserva la copia más reciente.
- Revisa el grupo antes de borrar.
- Usa primero la papelera y vacíala más tarde.
