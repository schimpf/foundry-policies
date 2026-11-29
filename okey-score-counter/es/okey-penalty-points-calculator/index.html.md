# Calculadora de penalizaciones del okey clásico

> Contador de puntos okey para una ronda de Okey clásico. Escribe quién cierra, la penalización de los demás y los okeys erróneos para ver los puntos.

- Web: https://apps.schimpf.es/okey-score-counter/es/okey-penalty-points-calculator/
- App: Okey 101 Marcador, https://apps.schimpf.es/okey-score-counter/es/index.md
## Cómo se calcula la ronda

Va primero el total más bajo, así que cerrar es un número negativo. El calculador sigue las mismas reglas que la app Okey Score Counter.

1. Quien cierra recibe el valor de cerrar: -2 normalmente, -4 con la ficha okey, -4 desde la mano.
2. Cada uno de los demás jugadores recibe la penalización del perdedor, +2 por defecto.
3. Tras cerrar con okey, la penalización del perdedor se duplica, es decir +4.
4. Cada descarte erróneo de okey o comodín suma la penalización por okey erróneo, +2 por defecto, al jugador que lo hizo. Esto incluye a quien cierra.
5. Si nadie cerró, solo puntúan los descartes erróneos de okey.

Cada valor se mantiene entre -999 y 999. Un jugador puede tener de 0 a 9 descartes erróneos en una ronda.

## Ejemplo

El jugador 2 cierra con el okey. El jugador 1 hizo un descarte erróneo de okey. Se aplican los valores por defecto.

| Jugador | Cálculo | Puntos de la ronda |
|---|---|---|
| Jugador 1 | 4 (penalización duplicada) + 2 (descarte erróneo) | 6 |
| Jugador 2 | -4 (cierre con okey) | -4 |
| Jugador 3 | 4 | 4 |
| Jugador 4 | 4 | 4 |

El jugador 2 gana la ronda con -4. El jugador 1 paga 2 más que los otros jugadores.

## Lo que el calculador no hace

Esta página puntúa una ronda. No lleva un total acumulado de la partida y no admite el ajuste manual por jugador que ofrece la app para reglas de la casa.

Okey Score Counter suma cada ronda en un marcador okey para 2 a 4 jugadores, por separado o por parejas (eşli). Puedes editar o anular cualquier ronda anterior, cambiar las penalizaciones del okey de una partida y ver las estadísticas de cada jugador. La app es un anotador de puntos okey para Okey clásico y para Okey 101.

An interactive calculator is on the web page: https://apps.schimpf.es/okey-score-counter/es/okey-penalty-points-calculator/
