# Alertas de fallos y tasa de ANR: límites de Play

> Los límites de Play para la tasa de fallos (1,09 %) y la tasa de ANR (0,47 %), cómo leerlos y cómo crear alertas de fallos para tus apps.

- Web: https://apps.schimpf.es/android-developer-manager/es/crash-and-anr-rate-alerts-play-limits/
- App: Dev: Estadísticas Play Console, https://apps.schimpf.es/android-developer-manager/es/index.md
## Los límites que usa Google Play

Google Play mide la estabilidad de cada app en Android vitals. Dos cifras deciden si una app entra en "mal comportamiento", lo que puede reducir su visibilidad en Google Play:

| Métrica | Límite general | Límite por modelo de teléfono |
|---|---|---|
| Tasa de fallos percibidos por el usuario | 1,09 por ciento | 8 por ciento |
| Tasa de ANR percibida por el usuario | 0,47 por ciento | 8 por ciento |

Fuente: documentación de Android Developers, "Android vitals: bad behavior thresholds". Google puede cambiar estas cifras, así que consulta esa página para ver los valores actuales.

## Qué significan las tasas

- La tasa de fallos es el porcentaje de usuarios activos diarios que tuvieron al menos un fallo que pudieron notar mientras usaban la app.
- La tasa de ANR es el porcentaje de usuarios activos diarios que vieron al menos una vez el aviso "La aplicación no responde" (ANR), que aparece cuando la app bloquea el hilo principal demasiado tiempo.

Las dos tasas cuentan usuarios. Un usuario con cinco fallos en un día cuenta una vez.

## Ejemplo resuelto

Una app tiene 20.000 usuarios activos diarios.

| Métrica | Usuarios afectados | Tasa | Frente al límite |
|---|---|---|---|
| Fallos | 250 | 250 / 20.000 = 1,25 por ciento | por encima de 1,09 |
| ANR | 80 | 80 / 20.000 = 0,40 por ciento | por debajo de 0,47 |

El límite en usuarios es 218 para fallos (1,09 por ciento de 20.000, redondeado hacia abajo) y 94 para ANR (0,47 por ciento). Esta app supera el límite de fallos en 32 usuarios y se queda 14 usuarios por debajo en ANR.

```
fallos  1,25 |##########################| por encima (límite 1,09)
anr     0,40 |#########################   | por debajo (límite 0,47)
```

## Cómo funcionan las alertas en la app

Developer Manager lee las tasas de fallos y de ANR percibidas por el usuario de la Play Reporting API y compara cada app con tus umbrales.

- Una alerta salta cuando la tasa es superior al umbral. Una tasa igual al umbral no salta.
- Por defecto se usan los límites de Play: 1,09 por ciento para fallos y 0,47 por ciento para ANR.
- Puedes fijar tu propio umbral entre 0,1 y 10 por ciento, por ejemplo 0,8 por ciento para enterarte de un problema antes del límite de Play.
- Una alerta salta una vez por fecha de informe, y de nuevo solo después del tiempo de espera (de 1 a 72 horas, 12 por defecto).
- Cuando una tasa supera el límite, la app la marca en la lista de apps y en el detalle de la app.

Las alertas de fallos y de tasa de ANR de una sincronización llegan en un solo resumen junto con las alertas de ventas, para que una versión defectuosa no llene tus notificaciones.

## Qué hacer después de una alerta

1. Abre el detalle de la app para ver qué tasa supera el límite.
2. Abre Android vitals en Play Console y mira los clústeres, que agrupan trazas de pila parecidas.
3. Compara la fecha con tu última versión.
4. Arregla primero el clúster más grande. Un solo clúster suele afectar a la mayoría de los usuarios.
5. Revisa la tasa después del siguiente informe. Los datos de Play llegan con retraso, y un arreglo puede tardar unos días en verse.

## Elegir tu propio umbral

El límite de Play es el punto en el que Google actúa, así que una alerta con ese valor llega tarde. Con la app del ejemplo, un umbral de 0,8 por ciento para fallos habría saltado con 160 usuarios afectados, bastante antes de los 218 usuarios del límite. Un umbral más bajo da más alertas en apps con pocos usuarios, donde unos pocos fallos mueven mucho la tasa. En una app pequeña, mantén los valores por defecto y mira la tendencia en el detalle de la app.

## Por qué los datos no son instantáneos

Play vitals no es en directo. La tasa de un día está completa solo cuando Google la ha procesado, y la app sincroniza cada hora. Un valor que falta aparece como un guion cuando Play no tiene datos, por ejemplo en una app con muy pocos usuarios.

## También alertas de ventas

Las instalaciones y los ingresos tienen sus propias alertas. Mira [cómo se calculan las alertas de ventas](../sales-spike-alerts-percent-formula/) y [los ingresos netos tras comisiones](../app-revenue-tracker-net-revenue/).

## Alertas de fallos y tasa de ANR en tu móvil

Developer Manager te da estadísticas Play Console de cada app que publicas, con alertas de fallos, alertas de tasa de ANR y un resumen de la cartera en una sola lista. Fija tus umbrales en Ajustes y la app compara con ellos cada informe nuevo.
