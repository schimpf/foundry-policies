# La alarma no suena en Android: causas y soluciones

> ¿La alarma de Android no suena o llega tarde? Revisa volumen, alarmas exactas y ahorro de batería. Con consejos para dormilones.

- Web: https://apps.schimpf.es/alarm-clock/es/alarm-not-going-off-android/
- App: Alarma para dormilones, https://apps.schimpf.es/alarm-clock/es/index.md
Una alarma que no suena suele estar bloqueada por un ajuste. Si además duermes profundo, es fácil no oír una alarma baja. Esta página enumera las causas más comunes en Android y cómo comprobar cada una.

## Lista rápida

1. La alarma está activada y los días correctos están marcados.
2. La hora es correcta (las 6:30 no son las 18:30).
3. El volumen de la alarma está alto (no el de multimedia).
4. Las notificaciones de la app de alarma están permitidas.
5. El permiso de alarmas exactas está concedido, si tu versión de Android lo pide.
6. La optimización de batería no restringe la app.
7. Los límites en segundo plano de tu fabricante no detienen la app.
8. Probaste una alarma programada para dentro de un minuto.

## Causa 1: el volumen de la alarma está bajo (así consigues una alarma fuerte)

Android guarda volúmenes distintos para multimedia, tono de llamada y alarmas. Bajar el volumen multimedia no cambia el de la alarma. Abre el panel de volumen, despliégalo y revisa el control de la alarma. Alarm Clock suena por el canal de alarma, así que suena también en modo silencio. Además sube el volumen poco a poco durante un tiempo que tú eliges, de 0 a 120 segundos (por defecto 30). Con una subida larga, los primeros segundos son bajos a propósito. Pon 0 para empezar al volumen máximo.

## Causa 2: permiso de alarmas exactas

Android 12 y 12L (API 31 y 32) pueden impedir que una app programe alarmas exactas hasta que lo permitas. Desde Android 13 se concede solo a las apps de alarma. Consulta *Schedule alarms* en la documentación para desarrolladores de Android. Si usas Android 12 o 12L, abre los accesos especiales de la app y permite «Alarmas y recordatorios».

## Causa 3: las notificaciones están desactivadas

Si las notificaciones están bloqueadas, puede que la pantalla de la alarma no aparezca. Abre los ajustes de notificaciones de la app y actívalas. Desde Android 13, la app además tiene que pedir el permiso de notificaciones.

## Causa 4: avisos a pantalla completa

Desde Android 14, una app necesita el permiso de notificaciones a pantalla completa para mostrar la pantalla de la alarma sobre el bloqueo. Las apps de alarma cumplen los requisitos. Revisa el permiso en los ajustes de la app si la pantalla sigue oscura cuando suena la alarma.

## Causa 5: optimización de batería

Android ahorra energía limitando las apps que trabajan en segundo plano. Si excluyes tu app de alarma de la optimización de batería, baja el riesgo de que el sistema la retrase o la detenga. Abre los ajustes de batería de la app y elige la opción sin restricciones.

## Causa 6: ahorro de batería del fabricante

Algunos fabricantes añaden sus propios límites sobre Android. Los habituales son Xiaomi, Redmi, Poco, Samsung, Huawei, Honor, OnePlus, Oppo, Vivo y Realme. Pueden cerrar las apps que deslizas fuera de recientes o ponerlas a dormir. La web comunitaria *Don't kill my app* (dontkillmyapp.com) recoge lo que hace cada fabricante. La guía de configuración de Alarm Clock incluye pasos para estas marcas.

## Causa 7: reinicios y cambios de hora

Una alarma debe programarse de nuevo tras un reinicio, un cambio de hora y un cambio de zona horaria. Alarm Clock lo hace solo. Si usas otra app, ábrela una vez después de una actualización o un reinicio y comprueba que la próxima alarma sigue apareciendo.

## Probar la alarma

No esperes a mañana para averiguarlo. Programa una alarma de prueba para dentro de un minuto y bloquea la pantalla. Si suena y la pantalla se enciende, los ajustes funcionan.

## Una alarma para dormilones: cómo ayuda Alarm Clock

- Un asistente de configuración en el primer uso repasa los ajustes de alarmas exactas, notificaciones, pantalla completa y batería, y muestra pasos específicos de cada marca.
- Una alarma de prueba suena un minuto después.
- Puedes volver a abrir el asistente desde Settings (Ajustes) cuando quieras. La app está en inglés y alemán.
- La alarma se programa con la API de reloj despertador del sistema, que Android trata como una alarma visible para el usuario.
- Si mueves o borras tu propio archivo de sonido, suena un tono incluido en lugar del silencio.
- Si abandonas una misión para despertar, la alarma vuelve a sonar al cabo de un minuto, y también después de un reinicio si estaba sonando.
- Una misión para despertar mantiene la alarma sonando hasta que te levantas. Elige una alarma con matemáticas, agitar el móvil, una alarma con código QR (código QR o de barras) o pasos. Mira [problemas de matemáticas para la alarma](../math-alarm-problems-examples/).

Alarm Clock no tiene permiso de internet, ni cuenta, ni análisis. Es de código abierto bajo la GNU GPL v3 o posterior. Abre la app, termina el asistente una vez y ejecuta la alarma de prueba.
