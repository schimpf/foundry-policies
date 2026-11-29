# Calculadora de antigüedad de archivos: archivos antiguos

> Comprueba si un archivo cuenta como antiguo. Indica la fecha de modificación y mira los días, como un analizador que busca archivos antiguos.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/es/old-file-age-calculator/
- App: Analizador de almacenamiento, https://apps.schimpf.es/ad-free-storage-analyzer/es/index.md
## Cómo se calcula el resultado

Android guarda una fecha de última modificación para cada archivo. Storage Analyzer considera antiguo un archivo cuando han pasado más de 90 días desde esa fecha.

En números: 90 días × 24 horas × 60 minutos × 60 segundos × 1000 milisegundos = 7.776.000.000 ms. Un archivo que tiene exactamente 90 días todavía no es antiguo. Cuenta desde el día 91.

La calculadora toma los días completos entre las dos fechas que indicas. También muestra el primer día en que el archivo cuenta como antiguo.

## Ejemplo resuelto

Un archivo se modificó por última vez el 1 de marzo de 2026 y hoy es 1 de junio de 2026.

- Después del día 1, marzo tiene 30 días, abril 30 y mayo 31, así que el 1 de junio queda 92 días después.
- 92 es más de 90, así que el archivo es antiguo.
- Pasó a ser antiguo un día antes del 1 de junio, el 31 de mayo de 2026 (día 91).

Un archivo modificado el 15 de abril de 2026 tiene 47 días el 1 de junio y no cuenta.

## Lo que la calculadora no hace

La regla de la antigüedad es solo el primer paso. La app también ordena los archivos antiguos en grupos en la pantalla de archivos antiguos:

- Descargas
- Capturas de pantalla
- Archivos de WhatsApp
- APK
- Otros archivos antiguos

Las fotos, los vídeos y la música antiguos de carpetas como DCIM, Pictures, Movies y Music quedan fuera de Otros archivos antiguos, porque una foto antigua de vacaciones no es basura. La app además necesita un análisis para leer las fechas reales, y mueve los archivos borrados a la papelera durante 7 días.

Copiar o editar un archivo cambia su fecha, así que un archivo antiguo puede parecer nuevo. Para las copias exactas, consulta [buscar archivos duplicados en Android](../find-duplicate-files-on-android/).

An interactive calculator is on the web page: https://apps.schimpf.es/ad-free-storage-analyzer/es/old-file-age-calculator/
