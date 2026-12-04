# Horas de silencio: calculadora para recordatorios TDAH

> Comprueba si un recordatorio de rutina TDAH cae en las horas de silencio y a qué hora pasa. Sirve para tramos nocturnos como 22:00 a 07:00.

- Web: https://apps.schimpf.es/no-streak-adhd-task-restart/es/reminder-quiet-hours-calculator/
- App: No-Streak: rutinas TDAH, https://apps.schimpf.es/no-streak-adhd-task-restart/es/index.md
## Cómo se calcula la respuesta

Las horas de silencio son un tramo del día sin recordatorios. Tú fijas un inicio y un final. La app compara cada hora de recordatorio con ese tramo.

- Si el inicio y el final son iguales, las horas de silencio están desactivadas.
- Si el inicio es anterior al final (por ejemplo de 13:00 a 15:00), un recordatorio queda dentro cuando está en el inicio o después, y antes del final.
- Si el inicio es posterior al final (por ejemplo de 22:00 a 07:00), el tramo cruza la medianoche. Un recordatorio queda dentro cuando está en el inicio o después, o antes del final.

Un recordatorio justo a la hora del final queda fuera del tramo y no se mueve.

Un recordatorio dentro del tramo pasa al momento en que este termina. Si está antes del final (después de medianoche), es el mismo día. Si está en el inicio o después, el final es al día siguiente.

## Ejemplo resuelto

Las horas de silencio son de 22:00 a 07:00, el valor por defecto de la app.

| Recordatorio | ¿Dentro? | Resultado |
|---|---|---|
| 21:59 | No | 21:59 |
| 23:30 | Sí | 07:00 del día siguiente |
| 03:00 | Sí | 07:00 del mismo día |
| 07:00 | No | 07:00 |

Una rutina con la hora de recordatorio 23:30 se retrasa 7 horas y 30 minutos. Una hora de recordatorio fuera del tramo, como las 21:59, evita el retraso.

## Lo que la calculadora deja fuera

- La app aplica esta comprobación a todos los recordatorios, incluido el que vuelve tras Reiniciar. Un reinicio que cae a las 23:00 pasa a las 07:00 del día siguiente.
- El reinicio en sí (en 1 hora, en 2 horas, esta tarde o mañana) se calcula primero. Consulta la calculadora de la hora de reinicio.
- El tramo se fija una vez en Ajustes y vale para todas las rutinas.
- La app no manda avisos de atraso después para compensar un recordatorio retrasado, porque no tiene un estado de atrasada.

An interactive calculator is on the web page: https://apps.schimpf.es/no-streak-adhd-task-restart/es/reminder-quiet-hours-calculator/
