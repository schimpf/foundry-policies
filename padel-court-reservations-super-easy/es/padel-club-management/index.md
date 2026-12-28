# Gestión de pistas de pádel: turnos, precios y ocupación

> Calcula cuántos turnos tiene una pista de pádel al día, fija precios punta y saca la ocupación y los ingresos estimados con ejemplos.

- Web: https://werkalio.com/padel-court-reservations-super-easy/es/padel-club-management/
- App: Reservas pistas de pádel Fácil, https://werkalio.com/padel-court-reservations-super-easy/es/index.md
Buena parte de la gestión de un club de pádel depende de cuántos turnos puedes ofrecer, cuánto cuesta cada uno y cuántos se reservan. Puedes calcularlo en papel. Los ejemplos siguientes usan las mismas reglas que Padel Court Reservations Super Easy.

## Turnos por pista y día

Los turnos van seguidos desde la hora de apertura. Solo cuentan los turnos completos.

turnos = minutos de apertura ÷ duración del turno, redondeado hacia abajo

| Horario | Turnos de 60 minutos | Turnos de 90 minutos |
|---|---|---|
| De 8:00 a 23:00 | 15 | 10 |
| De 8:00 a 22:00 | 14 | 9 (30 minutos sin usar) |
| De 9:00 a 22:00 | 13 | 8 (60 minutos sin usar) |
| De 10:00 a 22:00 | 12 | 8 |

Revisa los minutos sin usar antes de fijar el horario. Con turnos de 90 minutos de 9:00 a 22:00, el último termina a las 21:00. Si abres a las 8:30 o cierras a las 22:30, cada pista gana un noveno turno.

## Precios de hora punta y valle

Una franja de precio tiene días, hora de inicio, hora de fin y precio. Cada turno toma el precio de la hora a la que empieza. Cuando dos franjas cubren el mismo turno, gana la más estrecha, así que una franja de «lunes a viernes desde las 18:00» manda sobre otra de «todos los días, todo el día».

Toma una pista abierta de 8:00 a 23:00 con turnos de 90 minutos, 16 € de precio base y 24 € de lunes a viernes desde las 18:00. Los turnos empiezan a las 8:00, 9:30, 11:00, 12:30, 14:00, 15:30, 17:00, 18:30, 20:00 y 21:30.

- El turno de las 17:00 cuesta 16 €, aunque dura hasta las 18:30, porque empieza antes de las 18:00.
- Tres turnos (18:30, 20:00, 21:30) cuestan 24 €.
- Un día laborable completo suma 7 × 16 € + 3 × 24 € = 184 € por pista.
- Un sábado o domingo completo suma 10 × 16 € = 160 € por pista.

Si quieres cobrar el precio punta en el partido de las 17:00, haz que la franja empiece a las 17:00.

## Ocupación

ocupación = minutos reservados ÷ minutos reservables de tus pistas activas

Cuatro pistas con diez turnos de 90 minutos cada una tienen 40 turnos, es decir, 3600 minutos reservables al día. Si hay 26 turnos reservados, son 2340 minutos, y 2340 ÷ 3600 = 65 %.

Los minutos sin usar al final del día no cuentan como reservables, así que una pista completa marca el 100 %. Una pista desactivada no cuenta. Una reserva web que el jugador todavía está confirmando cuenta como reservada hasta que vence su retención de 10 minutos.

## Ingresos estimados

ingresos estimados = suma de los precios de lista de las reservas confirmadas

Es una estimación. La app no cobra pagos, así que no sabe quién pagó, quién tuvo descuento o quién no se presentó. Para tus cuentas, usa la caja o los extractos del banco.

## Qué muestra la app

La pantalla de inicio tiene la próxima reserva, los partidos de hoy, la ocupación y los ingresos estimados. La pantalla de estadísticas añade cifras de un periodo, como las cancelaciones, las horas punta y cuántas reservas llegaron desde la página web o las apuntaste tú.

Usa las horas punta para decidir dónde poner la franja cara. Si las horas desde las 18:00 se llenan y las mañanas quedan libres, puedes probar una franja de mañana más barata. Compara los mismos días de la semana antes y después del cambio.

## Reservas semanales

Los grupos fijos y las clases se pueden apuntar como una serie semanal de 4, 8 o 12 semanas. Antes de guardar, la app indica de cada fecha si está libre, si coincide con otra reserva o un bloqueo, o si queda fuera del horario. Puedes saltarte fechas sueltas. Solo se reservan las fechas libres.

## Exportaciones y copia de seguridad

Puedes exportar reservas y jugadores a CSV para una hoja de cálculo, o a PDF. El archivo de reservas lleva fecha, inicio, fin, pista, nombre, correo, teléfono, estado, origen, precio y notas. Los archivos CSV se pueden volver a importar, y una copia de seguridad completa se puede restaurar.

Páginas relacionadas: [cómo funcionan las reservas de pistas de pádel online](../padel-court-booking-system/) y [normas para la reserva de pistas de pádel](../padel-court-reservation-rules/).
