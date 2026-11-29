# Calculadora: ¿cuántas horas faltan para mi alarma?

> Calcula cuántas horas duermes hasta la próxima alarma, con días de repetición y omitir la siguiente. Útil si eres dormilón y tienes varias alarmas.

- Web: https://apps.schimpf.es/alarm-clock/es/hours-until-alarm-rings-calculator/
- App: Alarma para dormilones, https://apps.schimpf.es/alarm-clock/es/index.md
Indica la hora a la que te acuestas, la hora de la alarma y los días de repetición. La calculadora muestra la espera hasta la alarma que suena a continuación, así ves cuánto duermes antes de que suene una alarma para dormilones.

## Cómo se calcula el resultado

Alarm Clock busca la primera vez que suena la alarma, estrictamente después del momento actual:

1. Empieza por hoy y revisa cada día, hasta 14 días por delante.
2. Salta los días que no están entre los de repetición. Sin días de repetición, la alarma suena una vez, el primer día cuya hora todavía no ha pasado.
3. Descarta cualquier hora que no sea posterior a ahora. Una alarma de las 06:30 que se evalúa justo a las 06:30 suena al día siguiente.
4. Si «Omitir la siguiente» está activado en una alarma repetitiva, se salta la primera hora que queda.

La espera es el tiempo entre esos dos momentos.

## Ejemplo resuelto

Domingo a las 23:00 te acuestas, alarma a las 06:30, repetición de lunes a viernes:

1. El domingo a las 06:30 ya pasó y el domingo no es día de repetición.
2. El lunes a las 06:30 es la siguiente vez que suena.
3. La espera es de 7 h 30 min (450 minutos).

Con «Omitir la siguiente» activado, se salta el lunes y la alarma suena el martes a las 06:30, es decir, dentro de 31 h 30 min.

## Lo que la calculadora no incluye

- Cambios de horario de verano. La app gestiona sola el cambio de marzo u octubre: en un salto hacia delante la hora se adelanta lo que dura el salto, y en un solape gana la hora más temprana. Esta página cuenta minutos de reloj sin más.
- Cambios de zona horaria. La app vuelve a planificar sus alarmas tras un cambio de hora o de zona horaria y tras un reinicio.
- Quedarse dormido. El resultado es la espera desde la hora que introduces, no las horas que duermes de verdad.

Alarm Clock usa la llamada de reloj despertador del sistema, así que la alarma suena en el minuto exacto y aparece con cuenta atrás en el banner de la próxima alarma y en el widget de la pantalla de inicio. Para el momento en que suena, también ofrece misiones de alarma con matemáticas y de alarma con código QR.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/es/hours-until-alarm-rings-calculator/
