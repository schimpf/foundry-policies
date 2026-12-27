# Exchange Log: Custodia

> Registro de custodia y registro de entregas para padres separados con hora fija

- app para Android, Gerrit Schimpf
- Web: https://werkalio.com/co-parent-exchange-log/es/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.coparentexchangelog&hl=es
- Privacidad: https://werkalio.com/co-parent-exchange-log/privacy/
- Parenting
- Contacto: apps@schimpf.es
- EN: https://werkalio.com/co-parent-exchange-log/index.md
- DE: https://werkalio.com/co-parent-exchange-log/de/index.md

## Acerca de la app

Exchange Log es un registro de custodia para uno de los padres. Después de cada recogida o entrega guardas la fecha, la hora, el lugar, los hijos y una nota. La hora guardada queda fija, así que el apunte se lee igual meses después.

Todo se queda en tu teléfono. No hay cuenta, ni nube, ni analítica, y la versión de publicación no tiene permiso de internet.

## Funciones

### Registro de entregas en un toque

- Anota una entrega o una recogida con fecha, hora, lugar, hijos, estado del niño y una nota.
- Marca una entrega como tardía, con la hora prevista y los minutos de retraso, o como no presentado.
- Filtra la lista por retrasos para tener a mano los retrasos en la recogida.
- Un widget en la pantalla de inicio muestra la última entrega.

### Historial de cambios que se conserva

- La hora guardada no se puede cambiar. Una edición añade una revisión y el original permanece.
- Un apunte anulado sigue en el registro, marcado como anulado. Los apuntes nunca se borran.
- Cada revisión se encadena con SHA-256. En Ajustes, "Verificar registros" comprueba la cadena.
- La cadena demuestra que los registros son coherentes dentro de la app. No descarta cambios hechos por alguien con control total del teléfono.

### Pruebas de custodia para juicio o mediación

- Exporta tu registro de custodia en CSV de los últimos 30 días, de los últimos 90 o de un periodo que elijas.
- El informe PDF de custodia lista cada apunte, cuenta retrasos y ausencias y termina con una línea de integridad y un hash.
- Úsalo como diario de custodia para tus propias notas, útil con el régimen de visitas. No es asesoría legal.

### Privada por diseño

- Nombres, lugares, notas y fotos se cifran con una clave del Android Keystore.
- El bloqueo de la app se abre con huella o con el bloqueo de pantalla y se activa de nuevo tras 30 segundos en segundo plano.
- La vista previa en aplicaciones recientes se oculta desde Android 13.
- La marca de ubicación es opcional y pide permiso una sola vez.

### Qué incluye la compra

- Sin compra: apuntes, lista, historial de cambios, exportación CSV y bloqueo de la app.
- Una compra en Google Play añade informes PDF, fotos en cada entrega y un archivo de copia cifrado.
- La copia se protege con tu contraseña, que la app no guarda. Puedes restaurarla en un registro vacío de un teléfono nuevo.
- "Restaurar compra" en Ajustes vuelve a comprobar tus compras de Google Play.

### Móvil y tablet

- Sigue el tema claro u oscuro del sistema.
- En tablet la lista y el apunte se ven lado a lado.
- Etiquetas para TalkBack y zonas táctiles de al menos 48 dp.

## Capturas

- [Screenshot 1](https://werkalio.com/co-parent-exchange-log/screen-1.png)
- [Screenshot 2](https://werkalio.com/co-parent-exchange-log/screen-2.png)
- [Screenshot 3](https://werkalio.com/co-parent-exchange-log/screen-3.png)
- [Screenshot 4](https://werkalio.com/co-parent-exchange-log/screen-4.png)
- [Screenshot 5](https://werkalio.com/co-parent-exchange-log/screen-5.png)
- [Screenshot 6](https://werkalio.com/co-parent-exchange-log/screen-6.png)

## Calculadoras

- [¿Ha cambiado mi registro de custodia exportado en CSV desde que lo creé?](https://werkalio.com/co-parent-exchange-log/es/custody-log-hash-checker/index.md): Registro de custodia: verificador de hash CSV (SHA-256)
- [¿Cuántas entregas tardías y cuántos minutos de retraso hay en mi registro de custodia?](https://werkalio.com/co-parent-exchange-log/es/late-handover-count-calculator/index.md): Contador de retrasos en la entrega y minutos de retraso

## Guías

- [Documentar custodia: exportar el registro en CSV y PDF](https://werkalio.com/co-parent-exchange-log/es/custody-documentation-export-csv-pdf/index.md): Exporta tu registro de custodia en CSV o PDF: qué significa cada columna y qué muestra y qué no muestra la línea de integridad SHA-256.
- [Registro de custodia: qué anotar en cada entrega](https://werkalio.com/co-parent-exchange-log/es/custody-log-what-to-write/index.md): Cómo llevar un registro de entregas: los campos de cada recogida y entrega, un apunte de ejemplo y reglas para redactar con claridad.
- [Retrasos en la recogida: cómo contar los minutos](https://werkalio.com/co-parent-exchange-log/es/late-pickup-log-minutes-late/index.md): Cómo anotar retrasos en la recogida en un registro de custodia: la regla de los minutos, ejemplos y una calculadora de hora prevista y real.

## Preguntas frecuentes

### ¿La app necesita una cuenta o conexión a internet?

No. No hay cuenta ni nube, y el registro funciona sin conexión. Solo la necesitan la compra en Google Play y su comprobación, y el aviso de que algo fue difícil de usar, que solo se envía si tú quieres.

### ¿Dónde se guarda mi registro de custodia?

Solo en tu teléfono. Nombres, lugares, notas y fotos se cifran con una clave del Android Keystore. Tus apuntes no se envían, salvo que compartas una exportación o guardes tú mismo un archivo de copia.

### ¿Qué es gratis y qué requiere una compra?

Los apuntes, la lista, el historial de cambios, la exportación CSV y el bloqueo de la app son gratis. Una compra en Google Play añade informes PDF, fotos en cada entrega y un archivo de copia cifrado. Es una compra única, sin suscripción.

### ¿Puedo cambiar o borrar un apunte más tarde?

La hora guardada queda fija. Una edición añade una revisión y conserva el original, y un apunte anulado sigue en el registro marcado como anulado. Los apuntes nunca se borran.

### ¿Aceptará un juzgado la exportación?

Lo decide el juzgado, y la app no da asesoría legal. Cada revisión se encadena con SHA-256 y el PDF termina con una línea de integridad, que muestra que los registros son coherentes dentro de la app pero no descarta cambios hechos por alguien con control total del teléfono.

### ¿Con qué versiones de Android funciona?

Con Android 8.0 o posterior, en móvil y en tablet. La vista previa en aplicaciones recientes se oculta desde Android 13.
