# Widget MySQL para la pantalla de inicio de Android

> Widgets SQL en Android: muestra el resultado de una consulta MySQL como número, tabla o minigráfica en la pantalla de inicio. Pasos, intervalo y alertas.

- Web: https://apps.schimpf.es/mysql-pocket/es/mysql-home-screen-widget-android/
- App: MySQL Pocket: Cliente MySQL, https://apps.schimpf.es/mysql-pocket/es/index.md
Un widget MySQL muestra el resultado de una consulta guardada en la pantalla de inicio de Android, para que veas un recuento o un total sin abrir ninguna app. Esta guía explica cómo funcionan los widgets SQL en MySQL Pocket, cómo configurar uno y qué límites tiene. También sirve para MariaDB.

## Qué muestra un widget

Un widget ejecuta una consulta guardada en una conexión. Tú eliges cómo muestra el resultado:

| Vista | Muestra | Sirve para |
|---|---|---|
| Number | Un valor grande | Pedidos de hoy, incidencias abiertas, usuarios conectados |
| Small table | Unas pocas filas con etiqueta y valor | Productos más vendidos, recuento por estado |
| Sparkline | El último valor y una línea pequeña | Una tendencia, como altas por día |

En la vista de número, el widget usa la primera fila del resultado. Puedes indicar la **Value column**. Con **Auto**, el widget toma la primera columna numérica. Una **Label** opcional sustituye el nombre de la consulta en el widget.

## Escribe una consulta que encaje en un widget

Los widgets solo ejecutan consultas `SELECT`. Una consulta con `UPDATE`, `DELETE` o `INSERT` se rechaza con "Widgets only run SELECT queries." La actualización en segundo plano nunca escribe en tu base de datos.

Las buenas consultas de widget devuelven pocas filas. La app guarda como máximo 50 filas de un resultado para el widget.

Ejemplos:

- Número: `SELECT COUNT(*) AS orders_today FROM orders WHERE created_at >= CURDATE();`
- Tabla pequeña: `SELECT status, COUNT(*) AS total FROM orders GROUP BY status;`
- Minigráfica: `SELECT DATE(created_at) AS day, COUNT(*) AS signups FROM users GROUP BY DATE(created_at) ORDER BY day;`

## Configura un widget

1. Añade una conexión y ejecuta tu consulta en la pestaña Query.
2. Toca el botón del marcador para guardar la consulta.
3. Mantén pulsada la pantalla de inicio de Android, abre la lista de widgets y elige el widget de MySQL Pocket.
4. En la pantalla de configuración, elige la consulta guardada.
5. Elige Number, Small table o Sparkline. La vista previa muestra datos reales de tu servidor.
6. Elige la Value column y, si quieres, una Label.
7. Elige el intervalo de actualización.
8. Toca **Add widget**.

Si la lista de consultas guardadas está vacía, la pantalla te pide guardar primero una consulta.

## Intervalo de actualización

La app ofrece 15 minutos, 30 minutos, 1 hora y 6 horas. WorkManager de Android ejecuta la actualización, y su periodo mínimo para trabajos repetidos es de 15 minutos (documentación de Android para desarrolladores, "Define work requests"). Android puede retrasar una actualización cuando la batería está baja o el móvil está en reposo.

Activa **Only on Wi-Fi** para omitir las actualizaciones con datos móviles. El widget espera entonces a una red sin límite de datos.

## Cuando falla una actualización

Si el servidor no responde, el widget conserva el último valor y lo marca como desactualizado (stale). Muestra un título de error corto, como "Connection timed out". La app no reintenta antes del intervalo de actualización, para ahorrar batería. El widget también avisa con "The saved query was deleted." cuando borras la consulta que usa.

## Widgets tras un túnel SSH

Un widget usa la misma conexión que la app, incluidos la conexión SSH MySQL y los saltos por servidores intermedios. Los campos de la conexión están en [Conexión SSH MySQL en Android](../mysql-ssh-tunnel-android/).

## Credenciales y bloqueo de la app

Los widgets y la actualización en segundo plano leen las credenciales de la base de datos del Android Keystore sin pedirlas. Una conexión con bloqueo biométrico también actualiza sus widgets, así que los valores siguen visibles con la app bloqueada. Quien vea tu pantalla de inicio ve el valor del widget, así que elige las consultas con ese criterio. Para un widget de base de datos sensible, un usuario de solo lectura en el servidor limita a qué puede llegar la consulta.

## Alertas por umbral

Una alerta envía una notificación cuando el valor del widget cruza un límite que fijas. Las alertas forman parte de Pro. Una regla de alerta tiene:

- una columna que vigilar
- un operador: mayor que, al menos, menor que, como máximo, igual o distinto
- un número umbral
- un tiempo de espera (cooldown), para que la misma alerta no salte en cada actualización

La comprobación se hace tras cada actualización correcta, sobre la primera fila del resultado. Un mensaje tiene este aspecto: `Orders today: 120 > 100`. Si el valor no es un número, no salta ninguna alerta.

## Límites

| | Versión básica | Pro |
|---|---|---|
| Widgets | 1 | Ilimitados |
| Alertas por umbral | No | Sí |

Al llegar al límite, la pantalla de configuración muestra un aviso en lugar de añadir un segundo widget.
