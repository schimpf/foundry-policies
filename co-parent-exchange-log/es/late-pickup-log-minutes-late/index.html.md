# Retrasos en la recogida: cómo contar los minutos

> Cómo anotar retrasos en la recogida en un registro de custodia: la regla de los minutos, ejemplos y una calculadora de hora prevista y real.

- Web: https://apps.schimpf.es/co-parent-exchange-log/es/late-pickup-log-minutes-late/
- App: Exchange Log: Custodia, https://apps.schimpf.es/co-parent-exchange-log/es/index.md
## La regla de los minutos de retraso

Un registro de retrasos en la recogida necesita un número que cualquiera pueda recalcular: los minutos completos entre la hora acordada y la hora en que ocurrió la entrega.

Exchange Log usa esta regla:

- Minutos de retraso = minutos completos desde la hora prevista hasta la hora de la entrega, redondeados hacia abajo.
- Nunca baja de 0. Una llegada anticipada cuenta como 0.
- Una entrega se marca como tardía cuando llega al menos 1 minuto completo después de la hora prevista.
- Los segundos se descartan. De 17:30 a 17:42:50 son 12 minutos.
- Una ausencia (el otro progenitor no se presenta) sigue siendo una ausencia, digan lo que digan las horas.

Las dos horas son de la misma fecha local, porque la hora prevista se fija como hora del día en el día de la entrega.

## Ejemplos resueltos

| Prevista | Entrega | Cálculo | Resultado |
| --- | --- | --- | --- |
| 17:30 | 17:42 | 12 minutos | Tarde, 12 minutos |
| 09:00 | 09:00 | 0 minutos | A tiempo |
| 09:00 | 09:00 y 59 segundos | 0 minutos completos | A tiempo |
| 18:00 | 17:50 | Antes de la hora prevista | A tiempo, 0 minutos |
| 08:15 | 09:40 | 85 minutos | Tarde, 85 minutos |

La segunda y la tercera fila muestran por qué la regla redondea hacia abajo. Una entrega 59 segundos después de la hora acordada no se anota como un minuto de retraso.

## Calculadora

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/es/late-pickup-log-minutes-late/

## Qué escribir en el apunte

Un apunte de retraso en un registro de entregas debe tener cuatro datos: la hora prevista, la hora real, los minutos de retraso y el lugar. Añade una línea sobre lo que pasó, por ejemplo si esperaste y si llamaste al otro progenitor.

Ejemplo:

> Entrega, 13/03/2026, prevista 08:15, real 09:40, 85 minutos de retraso. Esperé en la puerta del colegio desde las 08:10. Llamé una vez a las 08:35, sin respuesta.

Anota la llamada y la espera como hechos. Deja fuera las suposiciones sobre por qué ocurrió.

## Ausencias

Si el otro progenitor no se presenta, marca la entrega como no presentado y deja los minutos vacíos. Anota a qué hora llegaste, cuánto esperaste y cuándo te fuiste. Una ausencia se cuenta aparte de los retrasos en la exportación.

## Encontrar los retrasos más tarde

En Exchange Log puedes filtrar la lista para ver solo las entregas tardías. El informe PDF lista cada apunte y cuenta retrasos y ausencias. El CSV tiene una columna expected_at, una columna status y una columna minutes_late, así que puedes ordenar y contar en una hoja de cálculo. Los apuntes anulados se cuentan aparte y nunca como retraso ni como ausencia.

[Registro de custodia: qué anotar en cada entrega](../custody-log-what-to-write/) trata los demás campos de un apunte.
