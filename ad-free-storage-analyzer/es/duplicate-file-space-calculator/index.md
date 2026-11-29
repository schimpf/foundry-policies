# Calculadora de espacio de archivos duplicados Android

> Calcula cuánto espacio libera borrar archivos duplicados. Indica el tamaño, las copias y los archivos, como un analizador que busca archivos duplicados.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/es/duplicate-file-space-calculator/
- App: Analizador de almacenamiento, https://apps.schimpf.es/ad-free-storage-analyzer/es/index.md
## Cómo se calcula el resultado

De cada grupo de duplicados exactos se conserva una copia. Las demás se pueden borrar, así que un grupo libera el tamaño del archivo por (copias menos 1). La calculadora multiplica ese resultado por el número de grupos.

Los tamaños son decimales, como en los ajustes de almacenamiento de Android: 1 MB son 1.000.000 bytes y 1 GB son 1000 MB.

Los archivos de menos de 1 MB (1.000.000 bytes) no se cuentan. Storage Analyzer los omite porque ocupan poco espacio, y la calculadora sigue la misma regla.

## Ejemplo resuelto

Guardaste el mismo vídeo de 48,2 MB en 3 sitios, y hay 12 vídeos así en el móvil.

- Copias que borrar por vídeo: 3 − 1 = 2
- Espacio por vídeo: 2 × 48,2 MB = 96,4 MB
- Los 12 vídeos: 12 × 96,4 MB = 1156,8 MB, que se muestra como 1,2 GB

Son 24 archivos que puedes borrar, y cada vídeo sigue una vez en el móvil.

## Lo que la calculadora no hace

La calculadora se fía de los números que escribes. No puede saber si dos archivos son realmente idénticos. La app lo comprueba en tu móvil:

- Agrupa los archivos por tamaño y después compara una suma SHA-256 de todo el archivo.
- Muestra primero los grupos con más espacio por ganar.
- Preselecciona la copia más reciente para conservarla y siempre deja al menos una copia.
- Omite los archivos que no puede leer en lugar de contarlos como copias.

Los archivos borrados pasan 7 días en la papelera de la app, así que puedes restaurarlos. Para los archivos que no abres desde hace meses, consulta [buscar archivos antiguos en Android](../find-old-files-on-android/).

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/es/duplicate-file-space-calculator/
