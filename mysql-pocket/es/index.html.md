# MySQL Pocket: Cliente MySQL

> Cliente MySQL con widgets SQL y conexión SSH MySQL para consultar tus datos

- app para Android, Gerrit Schimpf
- Web: https://apps.schimpf.es/mysql-pocket/es/
- Pronto en Google Play
- Privacidad: https://apps.schimpf.es/mysql-pocket/privacy/
- Tools
- Contacto: apps@schimpf.es
- EN: https://apps.schimpf.es/mysql-pocket/index.md
- DE: https://apps.schimpf.es/mysql-pocket/de/index.md

## Acerca de la app

MySQL Pocket es un cliente MySQL para móviles, tablets y plegables Android. Sirve para conectar MySQL desde el móvil y también funciona como cliente MariaDB, así que puedes leer una tabla, lanzar una consulta o comprobar una cifra sin abrir el portátil.

## Funciones

### Conexión al servidor

- Conexión directa o conexión SSH MySQL, a elegir en cada conexión
- Acceso SSH con contraseña o con clave ed25519 o RSA (con frase de paso), más saltos por servidores intermedios
- TLS 1.2 y 1.3, con fijación de certificado para servidores con certificado propio. Si una prueba falla, la app muestra la huella del certificado y el botón "Trust this certificate"
- Los mensajes de error indican la causa y la solución, por ejemplo "Host not allowed" o clave SSH cambiada
- Como cliente MariaDB usa el mismo editor, el mismo explorador de esquema y los mismos widgets. Las contraseñas y las claves se cifran con el Android Keystore

### Editor sql y explorador de esquema

- Editor con resaltado de sintaxis y una fila de teclas para comillas, paréntesis y punto y coma
- Tabla de resultados con tipos de columna, marcas NULL y una hoja con la fila completa
- Elige una base de datos y explora sus tablas, vistas, procedimientos y funciones, de 100 filas en 100
- Consultas guardadas, historial de las últimas 200 ejecuciones y exportación de resultados a CSV
- Modo solo lectura por conexión y confirmación antes de un UPDATE o DELETE sin WHERE

### Paneles de datos e informes

- Crea paneles de datos a partir de tus consultas guardadas, por ejemplo paneles MySQL con ventas por día
- Cada gráfico es un número, una tabla, una línea, barras o un sector circular
- Los parámetros del panel, como el rango de fechas o el país, cambian todos los gráficos a la vez
- Cada gráfico tiene un resumen en texto para lectores de pantalla y una vista de tabla

### Widgets sql para la pantalla de inicio

- Un widget MySQL muestra un número, una tabla pequeña o una minigráfica de una consulta guardada
- Tú eliges la consulta, el tipo de vista y el intervalo de actualización (15 minutos o más), y puedes limitarlo a Wi-Fi
- Si una actualización falla, el widget conserva el último valor y lo marca como desactualizado
- Los widgets SQL también funcionan con una conexión SSH MySQL, y un widget base de datos sirve igual para MariaDB
- Las alertas por umbral envían una notificación cuando un valor del widget cruza el límite que fijaste (Pro)

### Móvil, tablet y plegable

- Diseño pensado primero para el móvil, con dos paneles en tablets y plegables abiertos
- Tema claro y oscuro según el ajuste del sistema
- Etiquetas para lectores de pantalla y zonas táctiles grandes

### Tus datos se quedan en el dispositivo

- Este cliente MySQL no pide cuenta ni usa servidor propio
- Bloqueo biométrico opcional para la app y para conexiones concretas
- Los widgets y la actualización en segundo plano leen las credenciales sin pedirlas, así que los valores del widget siguen visibles con la app bloqueada
- Exportación e importación cifradas de conexiones y paneles con una frase de paso que eliges tú
- La copia de seguridad de Android está desactivada para la app

### Versión básica y pro

- La versión básica incluye 2 conexiones, 1 widget, 3 informes, el editor SQL completo, túnel SSH, TLS y exportación
- Pro es una compra dentro de la app en Google Play
- Pro quita los límites de conexiones, widgets e informes y añade las alertas por umbral

## Capturas

- [connections-list](https://apps.schimpf.es/mysql-pocket/screen-1.png)
- [ssh-tunnel](https://apps.schimpf.es/mysql-pocket/screen-2.png)
- [tls-readonly](https://apps.schimpf.es/mysql-pocket/screen-3.png)
- [settings](https://apps.schimpf.es/mysql-pocket/screen-4.png)

## Guías

- [Widget MySQL para la pantalla de inicio de Android](https://apps.schimpf.es/mysql-pocket/es/mysql-home-screen-widget-android/index.md): Widgets SQL en Android: muestra el resultado de una consulta MySQL como número, tabla o minigráfica en la pantalla de inicio. Pasos, intervalo y alertas.
- [Conexión SSH MySQL en Android: guía de configuración](https://apps.schimpf.es/mysql-pocket/es/mysql-ssh-tunnel-android/index.md): Conecta MySQL o MariaDB por SSH desde el móvil Android: campos del host, claves, saltos, TLS y los errores más habituales con su solución.

## Preguntas frecuentes

### ¿Qué bases de datos admite el cliente MySQL?

MySQL y MariaDB, con conexión directa o por un túnel SSH y TLS 1.2 o 1.3. No admite Postgres, SQL Server ni SQLite.

### ¿Dónde se guardan mis datos y contraseñas?

Solo en tu dispositivo. La app no tiene cuenta ni servidor propio, y las contraseñas y claves SSH se cifran con el Android Keystore. La copia de seguridad de Android está desactivada para la app.

### ¿Puedo cambiar datos o el esquema desde el móvil?

El editor SQL ejecuta cualquier sentencia que escribas, y un modo solo lectura por conexión bloquea las escrituras. La app pide confirmación antes de un UPDATE o DELETE sin WHERE. No permite editar el esquema, solo explorar tablas, vistas, procedimientos y funciones.

### ¿Qué requiere una compra?

La versión básica incluye 2 conexiones, 1 widget, 3 informes, el editor SQL completo, túnel SSH, TLS y exportación. Pro es una compra única dentro de la app en Google Play que quita esos límites y añade las alertas por umbral.

### ¿Con qué versiones de Android funciona?

Con Android 10 (API 29) y posteriores, en móviles, tablets y plegables.

### ¿Cada cuánto se actualiza un widget de la pantalla de inicio?

Como mínimo cada 15 minutos, o cada 30 minutos, 1 hora o 6 horas. Los widgets solo ejecutan consultas SELECT, y si una actualización falla se conserva el último valor marcado como desactualizado.
