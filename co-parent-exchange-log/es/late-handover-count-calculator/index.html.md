# Contador de retrasos en la entrega y minutos de retraso

> Introduce las horas de tu registro de entregas y cuenta los retrasos, las entregas a tiempo, las ausencias, los apuntes anulados y los minutos.

- Web: https://apps.schimpf.es/co-parent-exchange-log/es/late-handover-count-calculator/
- App: Exchange Log: Custodia, https://apps.schimpf.es/co-parent-exchange-log/es/index.md
## Cómo se hace el recuento

Introduce una entrega por línea: la hora prevista, la hora a la que ocurrió la entrega y, cuando corresponda, la palabra noshow o void. Cada línea se lee como el registro de custodia de Exchange Log lee un apunte.

- Los minutos de retraso son los minutos completos desde la hora prevista hasta la hora de la entrega, redondeados hacia abajo. Los segundos se descartan.
- Los minutos nunca bajan de 0. Una entrega anticipada cuenta como a tiempo.
- Una entrega es tardía cuando llega al menos 1 minuto completo después de la hora prevista.
- Una ausencia (noshow) sigue siendo una ausencia. Sus minutos no se suman al total.
- Un apunte anulado (void) se cuenta aparte. Nunca es tardío ni ausencia.
- Las dos horas son del mismo día. Una entrega que cruza la medianoche no se admite.

El total y la media usan solo las entregas tardías.

## Ejemplo resuelto

Las líneas de ejemplo son seis entregas de marzo.

| Prevista | Entrega | Marca | Se cuenta como |
| --- | --- | --- | --- |
| 17:30 | 17:42 | | Tarde, 12 minutos |
| 09:00 | 09:00:59 | | A tiempo (se descartan 59 segundos) |
| 08:15 | 09:40 | | Tarde, 85 minutos |
| 17:30 | 18:15 | noshow | Ausencia |
| 09:00 | 09:20 | void | Anulado, no se cuenta |
| 17:30 | 17:25 | | A tiempo (anticipada) |

Cinco apuntes cuentan. Dos son tardíos, con 12 + 85 = 97 minutos en total, una media de 48,5 y un máximo de 85. Un apunte es una ausencia y otro está anulado.

## Lo que la calculadora no incluye

La calculadora solo lee las horas que escribes. En la app, cada entrega tardía es un apunte del registro de entregas con la fecha, el lugar, los hijos, el estado del niño y una nota sobre lo que pasó. Las ediciones de un apunte se guardan como revisiones, y la hora original queda fija.

El informe PDF cuenta retrasos, ausencias y apuntes anulados del periodo que elijas. El CSV tiene las columnas expected_at, status y minutes_late para una hoja de cálculo.

[Retrasos en la recogida: cómo contar los minutos](../late-pickup-log-minutes-late/) explica la regla para una sola entrega.

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/es/late-handover-count-calculator/
