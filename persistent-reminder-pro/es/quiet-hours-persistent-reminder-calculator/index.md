# Horas de silencio y recordatorio persistente: calculadora

> Calcula cuándo suena por primera vez un recordatorio persistente si las horas de silencio lo cubren y qué avisos esperan al final de la ventana.

- Web: https://apps.schimpf.es/persistent-reminder-pro/es/quiet-hours-persistent-reminder-calculator/
- App: Recordatorio Persistente App, https://apps.schimpf.es/persistent-reminder-pro/es/index.md
Las horas de silencio detienen los avisos durante una ventana nocturna. Un recordatorio insistente que cae en la ventana espera y vuelve a sonar cuando esta termina. La calculadora muestra cuándo ocurre, según la hora del recordatorio, el intervalo y el modo de escalada.

## Cómo se calcula

Las reglas coinciden con las de la app:

- La ventana va desde la hora de inicio hasta la hora de fin, sin incluir esta última. Puede cruzar la medianoche, como de 22:00 a 07:00.
- Si el inicio y el fin son iguales, o las horas de silencio están desactivadas, no se retiene nada.
- Un aviso que sonaría dentro de la ventana pasa al final de la ventana.
- Después de ese aviso, el siguiente intervalo sale de la escalera de escalada. El contador sigue, así que un recordatorio Suave no empieza de nuevo.
- Un recordatorio con la marca para ignorar las horas de silencio no tiene en cuenta la ventana.

## Ejemplo

Las horas de silencio son de 22:00 a 07:00. Un recordatorio Suave con intervalo de 10 minutos está programado para las 21:50.

| Aviso | Hora |
|---|---|
| 1 | 21:50 |
| 2 | 07:00 (al día siguiente, retenido desde las 22:00) |
| 3 | 07:10 |
| 4 | 07:20 |
| 5 | 07:25 |
| 6 | 07:30 |

El aviso 1 suena a su hora. El siguiente tocaría a las 22:00, dentro de la ventana, así que espera 9 horas. Los intervalos siguientes siguen la escalera Suave: 10, 10 y luego 5 minutos.

Un recordatorio programado a las 23:30 con la misma ventana suena por primera vez a las 07:00, 7 h 30 min después de la hora fijada.

## Qué no incluye la calculadora

- Supone que ignoras todos los avisos. Hecho, Posponer o Detener paran la repetición.
- Usa una sola zona horaria y no contempla el cambio de hora. La app guarda la zona horaria de cada recordatorio y se mantiene correcta con el cambio de hora.
- No sabe si tu móvil retrasa la alarma. En la app marcas solo los recordatorios que ignoran las horas de silencio, y un aviso perdido se registra con su motivo.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/es/quiet-hours-persistent-reminder-calculator/
