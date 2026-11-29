# Espacio libre tras limpiar el móvil: calculadora

> Calcula cuánto espacio libre tendrá tu móvil tras limpiar. Suma duplicados, archivos antiguos y APK, como un analizador de almacenamiento.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/es/storage-space-after-cleanup-calculator/
- App: Analizador de almacenamiento, https://apps.schimpf.es/ad-free-storage-analyzer/es/index.md
## Cómo se calcula el resultado

Storage Analyzer cuenta como liberable solo lo que se puede borrar sin perder nada único:

- Todas las copias duplicadas salvo la más reciente
- Los archivos antiguos, sin cambios desde hace más de 90 días
- Los archivos instaladores APK

Los archivos grandes no se cuentan, porque un vídeo grande no es basura. La calculadora suma las tres cantidades que indicas y las resta del espacio usado.

El porcentaje usado se redondea hacia abajo a un número entero, igual que la barra de uso de la app. Los tamaños son decimales: 1 GB son 1000 MB.

## Ejemplo resuelto

Un móvil tiene 128 GB en total y 109 GB usados.

- Usado ahora: 109 ÷ 128 = 85,2 %, que se muestra como 85 %
- Duplicados 3,5 GB + archivos antiguos 8 GB + APK 1,5 GB = 13 GB liberables
- Usado tras la limpieza: 109 − 13 = 96 GB, es decir, 75 %
- Espacio libre: 128 − 96 = 32 GB, frente a 19 GB

Una cantidad puede contarse dos veces si un archivo antiguo es además un APK. La app cuenta cada archivo una sola vez, así que la cifra real puede ser algo menor que la suma que escribes.

## Lo que la calculadora no hace

La app lee los tamaños reales de tu móvil después de un análisis, así que no tienes que estimarlos. También muestra:

- Un mapa de carpetas (treemap) con los tamaños
- Archivos grandes desde 10 MB, ordenados por tamaño
- El almacenamiento de cada aplicación, incluida la caché

Los archivos borrados pasan 7 días en la papelera. Siguen ocupando espacio hasta que vacías la papelera o terminan los 7 días, así que el espacio libre solo crece después.

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/es/storage-space-after-cleanup-calculator/
