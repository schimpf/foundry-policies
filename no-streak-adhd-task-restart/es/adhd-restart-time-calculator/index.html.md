# Recordatorios TDAH tras un olvido: hora de reinicio

> Cuándo vuelve un recordatorio TDAH al reiniciar una rutina. Las cuatro opciones de reinicio, la regla de las 18:00, horas de silencio y ejemplos.

- Web: https://apps.schimpf.es/no-streak-adhd-task-restart/es/adhd-restart-time-calculator/
- App: No-Streak: rutinas TDAH, https://apps.schimpf.es/no-streak-adhd-task-restart/es/index.md
## La regla en una línea

Cuando tocas Reiniciar, el recordatorio TDAH de la rutina vuelve a una hora que depende de un solo ajuste, el reinicio. El calendario normal no cambia. Esta página da la fórmula de cada opción, con ejemplos que puedes comprobar a mano. El método completo está en [cómo reiniciar una rutina olvidada](../restart-missed-routine/).

Estas son las reglas que usa No-Streak: ADHD Task Restart.

## Términos

- **Ahora** es el momento en que tocas Reiniciar.
- **Hora del recordatorio** es la hora del día que fijaste para la rutina, por ejemplo las 08:00.
- **Horas de silencio** son un tramo del día sin recordatorios. Por defecto van de 22:00 a 07:00.

## Las cuatro fórmulas

| Reinicio | Hora del reinicio |
|---|---|
| En 1 hora | ahora + 1 hora |
| En 2 horas | ahora + 2 horas |
| Esta tarde | la más tardía entre las 18:00 de hoy y ahora + 1 hora |
| Mañana | hora del recordatorio del día siguiente |

El reinicio por defecto de una rutina nueva es En 2 horas.

### Por qué Esta tarde tiene una regla de "la más tardía"

Si tocas Reiniciar a las 09:00, el recordatorio llega a las 18:00. Si tocas a las 17:40, las 18:00 quedan a solo 20 minutos, así que el recordatorio llega a las 18:40 (17:40 más 1 hora). Si tocas a las 20:00, las 18:00 ya pasaron y el recordatorio llega a las 21:00. Con este reinicio, la nueva hora nunca queda a menos de 1 hora.

## Ajuste por las horas de silencio

Después de calcular la hora del reinicio, la app la compara con las horas de silencio.

1. Si la hora queda fuera de las horas de silencio, se mantiene.
2. Si queda dentro, pasa al momento en que terminan las horas de silencio.
3. Si la hora es anterior al final (por ejemplo las 03:00), el final es ese mismo día. Si no (por ejemplo las 23:00), el final es al día siguiente.

Con las horas de silencio por defecto, de 22:00 a 07:00, las 23:00 pasan a las 07:00 del día siguiente. Las 03:00 pasan a las 07:00 del mismo día. Si el inicio y el final son iguales, las horas de silencio están desactivadas.

## Ejemplos resueltos

Todos los ejemplos usan las horas de silencio por defecto, de 22:00 a 07:00.

| Hora del toque | Hora del recordatorio | Reinicio | Resultado |
|---|---|---|---|
| 10:15 | 08:00 | En 2 horas | 12:15 hoy |
| 10:15 | 08:00 | En 1 hora | 11:15 hoy |
| 10:15 | 08:00 | Esta tarde | 18:00 hoy |
| 17:30 | 08:00 | Esta tarde | 18:30 hoy |
| 21:00 | 08:00 | En 2 horas | 07:00 mañana (las 23:00 caen en las horas de silencio) |
| 14:00 | 08:00 | Mañana | 08:00 mañana |
| 14:00 | 07:30 | Mañana | 07:30 mañana |

### Un ejemplo completo

Una rutina semanal, "Regar las plantas", tiene la hora de recordatorio 09:00 y el reinicio "Mañana". Te la saltas el sábado y tocas Reiniciar a las 14:00.

1. El reinicio es Mañana, así que la hora del reinicio es el domingo a las 09:00.
2. Las 09:00 quedan fuera de las horas de silencio, así que se mantienen.
3. El recordatorio vuelve el domingo a las 09:00.
4. El calendario semanal no se toca. El siguiente sábado previsto sigue en pie.

## Cuándo una rutina está lista para reiniciar

Una rutina vence a la hora de su recordatorio. Durante los siguientes 30 minutos aparece como Listo ahora. Después aparece como Listo para reiniciar. Ninguno de los dos estados es rojo ni se cuenta, y no existe un estado de atrasada. La pantalla de inicio muestra el elemento más temprano que vence antes de que acabe hoy, así que una rutina saltada sube al principio y se queda ahí hasta que hagas algo con ella.

## Qué hace Hecho

Al tocar Hecho en una rutina, pasa a su siguiente día regular después de la más tardía entre ahora y su vencimiento actual. Para una rutina diaria a las 08:00 completada a las 12:15, la siguiente vez son las 08:00 del día siguiente. Para una tarea única, Hecho la termina y se borra a los 7 días.

## Úsalo en la app

No-Streak: ADHD Task Restart aplica estas fórmulas por ti. Elige un reinicio para cada rutina y toca Reiniciar en la app, el widget o la notificación. La app no tiene rachas, ni puntos, ni contador de lo que se te pasó, y guarda tus tareas solo en tu teléfono. Hay una calculadora que funciona en la página [reiniciar una rutina olvidada](../restart-missed-routine/).
