# Recordatorio persistente que no suena en Android: 5 pasos

> Cinco ajustes deciden si un recordatorio suena a tiempo en Android y cómo arreglar cada uno: alarmas exactas, batería e inicio automático.

- Web: https://apps.schimpf.es/persistent-reminder-pro/es/persistent-reminder-not-going-off-android/
- App: Recordatorio Persistente App, https://apps.schimpf.es/persistent-reminder-pro/es/index.md
Un recordatorio persistente solo sirve si el aviso te llega. En Android, cinco ajustes del móvil lo deciden. Esta página los lista en el orden en que los revisa la app, con la solución para cada uno.

## Las cinco comprobaciones

| Comprobación | Qué revisa | Solución |
|---|---|---|
| Notificaciones | La app puede publicar notificaciones | Permitir las notificaciones de la app |
| Alarmas exactas | La app puede programar alarmas a una hora exacta | Permitir alarmas y recordatorios para la app |
| Batería | La app está excluida de la optimización de batería | Poner el uso de batería en sin restricciones o permitir el uso en segundo plano |
| Inicio automático | El fabricante del móvil deja que la app arranque en segundo plano | Activar el inicio automático de la app |
| Sonido del recordatorio | Los canales de notificación normal y fuerte están activados | Activar los dos canales en los ajustes de notificaciones de la app |

La pantalla Fiabilidad de la app muestra cada comprobación como correcta, con problema o desconocida, y cuenta cuántas están correctas de 5. Cada fila tiene un enlace para arreglarlo que abre la pantalla del sistema correspondiente.

## 1. Notificaciones

Si las notificaciones están desactivadas, nada puede avisarte. En Android 13 y posteriores, la app pide el permiso la primera vez. Si lo rechazaste, abre los ajustes de notificaciones de la app y actívalas.

## 2. Alarmas exactas

Una alarma exacta suena en el minuto que fijaste. Sin ese permiso, Android puede retrasar el aviso varios minutos para ahorrar energía. En Android 12 y posteriores, la app pide el permiso en tiempo de ejecución y, si falta, recurre a alarmas inexactas. El enlace para arreglarlo abre la pantalla de permiso de alarmas de la app.

## 3. Optimización de batería

Cuando el móvil entra en reposo profundo (Doze), las apps optimizadas ven pausado su trabajo en segundo plano. Si excluyes la app, la repetición mantiene su horario. El enlace para arreglarlo abre la lista de optimización de batería.

## 4. Inicio automático en algunos móviles

Algunos fabricantes detienen las apps en segundo plano si no permites el inicio automático. La app trata estas marcas como casos de comprobación manual: Xiaomi, Redmi, Poco, Huawei, Honor, Oppo, Realme, Vivo, OnePlus, Asus, Letv y Meizu.

Android no permite leer este ajuste, así que la pantalla Fiabilidad lo muestra como desconocido en esos móviles. Abre el enlace para arreglarlo, busca la app en la lista de inicio automático y actívala. Para marcas sin enlace directo, la app abre la página de detalles de la app en el sistema.

## 5. Sonido del recordatorio

La app usa dos canales de notificación, uno para avisos normales y otro para avisos fuertes. Si silenciaste alguno en los ajustes del sistema, los avisos llegan sin sonido. Los dos deben estar activados para que se oiga el paso fuerte de la escalada.

## El registro de avisos perdidos

Cuando un aviso suena tarde, la app guarda el motivo. Estos son los motivos que puede indicar:

- Dispositivo en reposo profundo (Doze)
- Optimización de batería
- Falta el permiso de notificaciones
- Permiso de alarmas exactas denegado
- Canal de notificaciones desactivado
- Reinicio del móvil
- Desconocido

Abre el registro tras un aviso tardío y arregla la comprobación a la que apunta.

## Después de reiniciar

Un reinicio borra las alarmas programadas. La app programa todos los recordatorios de nuevo cuando arranca el móvil, así que reiniciar no detiene la repetición.

## Una prueba

1. Abre la pantalla Fiabilidad y arregla todas las filas que no estén correctas.
2. Crea un recordatorio para dentro de 2 minutos, por ejemplo escribiendo "prueba en 2 min". Consulta las [frases para crear recordatorios](../nag-reminder-quick-add-phrases/).
3. Bloquea el móvil y espera.
4. Comprueba que el aviso llega a tiempo y pulsa Hecho en la pantalla de bloqueo.

Si el aviso llega tarde, lee el registro de avisos perdidos. Para ver cómo se acelera la repetición mientras esperas, consulta la [tabla de intervalos de escalada](../escalating-reminder-gap-chart/).
