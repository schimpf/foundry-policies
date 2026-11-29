# Buscar archivos antiguos en Android: qué ocupa espacio

> Busca archivos antiguos en Android que ocupan espacio: sin cambios en más de 90 días, con grupos para Descargas, WhatsApp y APK.

- Web: https://apps.schimpf.es/ad-free-storage-analyzer/es/find-old-files-on-android/
- App: Analizador de almacenamiento, https://apps.schimpf.es/ad-free-storage-analyzer/es/index.md
Los archivos antiguos se acumulan en unos pocos sitios previsibles. Descargas que abriste una vez, capturas de pantalla que ya no necesitas, archivos de chats e instaladores de apps que ya están instaladas. Si el móvil avisa de que el almacenamiento está lleno y quieres saber qué ocupa espacio, revisa esto primero. Esta página explica dónde mirar, qué significa "antiguo" y cómo borrarlos con seguridad. Para las copias exactas, consulta [buscar archivos duplicados en Android](../find-duplicate-files-on-android/).

## Qué significa "antiguo"

Un archivo es antiguo cuando no ha cambiado durante un tiempo fijo. Android guarda una fecha de última modificación para cada archivo. Storage Analyzer considera antiguo un archivo cuando esa fecha queda a más de 90 días.

La regla en números: 90 días × 24 horas × 60 minutos × 60 segundos × 1000 milisegundos = 7.776.000.000 ms. Un archivo es antiguo si ahora menos la última modificación es mayor que esa cifra.

### Ejemplo resuelto

Hoy es 1 de noviembre. Comprueba tres archivos:

| Archivo | Última modificación | Hace (días) | ¿Antiguo? |
|---|---|---|---|
| `invoice.pdf` | 15 de julio | 109 | Sí |
| `setup.apk` | 10 de septiembre | 52 | No |
| `meme.jpg` | 3 de agosto | 90 | No, exactamente 90 no es más de 90 |

"Última modificación" no es "último acceso". Un archivo que abres a menudo sigue siendo antiguo si nunca lo cambias.

## Dónde se esconden los archivos antiguos: qué ocupa espacio

### Descargas

Los navegadores y las apps guardan aquí por defecto. Es la primera carpeta que debes revisar.

### Capturas de pantalla

Las capturas se hacen para un momento y rara vez se vuelven a usar. Suelen estar en una carpeta llamada Screenshots.

### Archivos de WhatsApp

Las fotos, los vídeos y las notas de voz de los chats se guardan en las carpetas de WhatsApp. En un año pueden crecer mucho.

### Instaladores APK

Un APK es el archivo instalador de una app. Cuando la app ya está instalada, el archivo normalmente no hace falta.

## Paso a paso: limpiar a mano

1. Abre un gestor de archivos y entra en Descargas.
2. Ordena por fecha, del más antiguo al más reciente.
3. Revisa los archivos de más de 90 días. Borra lo que no necesites.
4. Repite con la carpeta Screenshots, las carpetas de WhatsApp y cualquier carpeta con archivos APK.
5. Antes de borrar un documento que quizá necesites, cópialo a un lugar seguro.

## Buscar archivos antiguos con Storage Analyzer

Storage Analyzer es un analizador de almacenamiento para tu móvil y la tarjeta SD. Cuando tocas Scan, la app agrupa los archivos antiguos por ti:

- **Descargas:** archivos antiguos de la carpeta principal Download o Downloads.
- **Capturas de pantalla:** archivos antiguos de cualquier carpeta llamada Screenshots.
- **Archivos de WhatsApp:** archivos antiguos de las carpetas de WhatsApp, incluido WhatsApp Business.
- **Instaladores APK:** instaladores antiguos (APK, APKS, XAPK y APKM), salvo que estén en Descargas, Screenshots o carpetas de WhatsApp, donde pasan a ese grupo.
- **Otros archivos antiguos:** todo lo demás que sea antiguo.

"Otros archivos antiguos" deja fuera tus carpetas de fotos, vídeos y música: DCIM, Pictures, Movies, Music, Recordings, Podcasts y Audiobooks. Una foto antigua de vacaciones no es basura. Si quieres revisarlas, usa la lista para buscar archivos grandes, ordenada por tamaño.

La pantalla de inicio muestra un tamaño que se puede liberar. Suma los archivos antiguos, los instaladores APK y todas las copias duplicadas salvo la más reciente. Los archivos grandes no cuentan, porque un archivo grande no es basura por sí solo.

## Borrar sin riesgo

- Los archivos borrados van a la papelera de la app. Usa deshacer al momento o restaura desde la papelera en un plazo de 7 días.
- Pasados los 7 días, los archivos se eliminan para siempre. La comprobación se hace al iniciar la app y una vez al día.
- Los archivos se mueven sin copiarse, así que borrar es rápido.
- Las carpetas nunca se borran, solo los archivos.
- Al desinstalar la app también se vacía su papelera, así que restaura antes lo que quieras conservar.

## Los análisis son manuales

La app solo analiza cuando tocas Scan. Nunca analiza en segundo plano. En modo completo usa el acceso a todos los archivos para revisar cada carpeta del almacenamiento interno y de la tarjeta SD. En modo limitado solo mira las fotos, los vídeos y la música que Android comparte con las apps, así que la lista de archivos antiguos es más corta.

## Lista rápida

- Antiguo significa más de 90 días desde la última modificación.
- Revisa primero Descargas, capturas de pantalla, archivos de WhatsApp y archivos APK.
- Deja las fotos personales y la música fuera de la basura.
- Borra primero a la papelera y vacíala más tarde.
