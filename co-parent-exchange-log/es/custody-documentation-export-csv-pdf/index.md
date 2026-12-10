# Documentar custodia: exportar el registro en CSV y PDF

> Exporta tu registro de custodia en CSV o PDF: qué significa cada columna y qué muestra y qué no muestra la línea de integridad SHA-256.

- Web: https://apps.schimpf.es/co-parent-exchange-log/es/custody-documentation-export-csv-pdf/
- App: Exchange Log: Custodia, https://apps.schimpf.es/co-parent-exchange-log/es/index.md
## Qué puedes entregar

Exchange Log exporta tu documentación de custodia en un solo archivo de los últimos 30 días, de los últimos 90 días o de un periodo que elijas. Las opciones de 30 y 90 días incluyen hoy: "Últimos 30 días" cubre hoy y los 29 días anteriores.

- CSV: una fila por revisión de cada apunte.
- Informe PDF de custodia: todos los apuntes del periodo, el número de retrasos y ausencias, y una línea de integridad con un hash de los registros.

La exportación CSV forma parte de la app sin compra. Los informes PDF llegan con la compra única en Google Play.

## Columnas del CSV

La cabecera del CSV es fija, para que una hoja de cálculo la lea siempre igual:

| Columna | Significado |
| --- | --- |
| entry_id, revision | Qué apunte y qué versión de él |
| saved_at | Cuándo se guardó esa revisión |
| occurred_at | Cuándo ocurrió la entrega |
| type | DROP_OFF (entrega) o PICK_UP (recogida) |
| place, children | Dónde y qué hijos |
| expected_at, status, minutes_late | Los datos de la regla de retraso y su resultado: ON_TIME, LATE o NO_SHOW |
| condition, note | Tu texto |
| photo_sha256 | Hash de una foto adjunta, si la hay |
| latitude, longitude | Solo si activaste la marca de ubicación |
| voided | true si el apunte fue anulado |
| revision_hash | El hash de cadena de esta revisión |

Las horas se escriben en ISO 8601 con el desfase UTC, por ejemplo 2026-03-06T17:42:00+01:00. El archivo sigue las reglas de comillas de RFC 4180 (IETF, 2005). Una celda de texto que empieza por =, +, - o @ lleva un apóstrofo delante para que la hoja de cálculo no la ejecute como fórmula.

Las columnas van separadas por comas. El Excel en español suele esperar punto y coma y muestra todo en una sola columna. En ese caso importa el archivo con Datos > Desde texto/CSV.

Después de las filas, el archivo termina con líneas de comentario: el periodo, la hora de creación, el último eslabón de la cadena (Chain head) y el SHA-256 del texto del CSV.

## Cómo funciona la línea de integridad

Cada revisión recibe un hash:

hash = SHA-256 del hash anterior, los datos del apunte, la hora de guardado y el id del apunte, unidos con el carácter |

La primera revisión parte de 64 ceros. Cada revisión posterior incluye el hash anterior, de todos los apuntes, así que los registros forman una sola cadena. SHA-256 está definido en FIPS PUB 180-4, Secure Hash Standard (NIST, 2015).

Si cambia una revisión guardada, su hash deja de coincidir y se rompen todos los eslabones siguientes. "Verificar registros" en Ajustes recorre la cadena e indica el primer problema que encuentra: un eslabón roto, un hash que no coincide, un hueco en los números de revisión, un apunte que difiere de su última revisión o una foto modificada.

El CSV y el PDF imprimen el mismo hash del texto del CSV. Si entregas los dos archivos de un mismo periodo, quien los lea puede cotejarlos.

## Lo que la cadena no demuestra

La cadena de hashes muestra que los registros son coherentes dentro de la app. Alguien con control total de tu teléfono aún podría reconstruir una cadena. Trata la exportación como un registro cuidadoso y fechado de tus propias notas. Si un juzgado lo admite o no lo decide el juzgado, y tu abogado o abogada puede decirte qué formato necesita tu caso.

## Pasos para exportar

1. Abre Export en Exchange Log.
2. Elige los últimos 30 días, los últimos 90 días o un periodo propio.
3. Elige CSV, o PDF si tienes la compra.
4. Comparte el archivo desde el menú de compartir de Android con la persona que lo necesita.
5. Guarda una copia. Con el hash puedes comprobar más tarde que la copia sigue igual.

Si un apunte es incorrecto, anúlalo antes de exportar, porque los apuntes no se pueden quitar. Un apunte anulado sigue visible, está marcado como anulado y se cuenta aparte de los retrasos y las ausencias. [Registro de custodia: qué anotar en cada entrega](../custody-log-what-to-write/) explica cómo redactar los apuntes, y [retrasos en la recogida: cómo contar los minutos](../late-pickup-log-minutes-late/) explica la columna de minutos.
