# Probabilidad en el tarot: calculadora de cartas

> Calcula la probabilidad de que una carta, un palo o los arcanos mayores salgan en tu tirada de tarot, desde 1 carta hasta la cruz celta.

- Web: https://apps.schimpf.es/tarot-spread-journal/es/tarot-card-probability-calculator/
- App: Diario de Tarot: Tiradas, https://apps.schimpf.es/tarot-spread-journal/es/index.md
Una baraja de tarot tiene 78 cartas. Cuando sacas una tirada, cada carta sale una sola vez, así que ninguna puede repetirse. La calculadora usa esa regla para dar la probabilidad de que al menos una carta de un grupo caiga en tu tirada.

## Cómo se calcula

La calculadora halla primero la probabilidad de que no salga ninguna del grupo y la resta de 1.

- N es el número de cartas que sacas.
- K es el número de cartas del grupo (1 para una sola carta, 22 para los arcanos mayores, 14 para un palo, 16 para las figuras).
- Probabilidad de ninguna = (78 - K) / 78 × (77 - K) / 77 × ... con N factores en total.
- Probabilidad de al menos una = 1 - probabilidad de ninguna.

El número esperado es N × K / 78. Una tirada de 10 cartas contiene de media 2,8 arcanos mayores.

## Grupos de la baraja

| Grupo | Cartas |
|-------|--------|
| Una carta concreta | 1 |
| Arcanos mayores | 22 |
| Un palo (Bastos, Copas, Espadas o Pentáculos) | 14 |
| Figuras (Sota, Caballero, Reina, Rey en cuatro palos) | 16 |
| Arcanos menores | 56 |
| Del as al 10 en todos los palos | 40 |

## Ejemplo

Haces una cruz celta, que tiene 10 posiciones, y preguntas qué probabilidad hay de que salga al menos un arcano mayor.

- N = 10 y K = 22.
- Probabilidad de ningún arcano mayor = 56/78 × 55/77 × 54/76 × ... × 47/69 = 2,8 %.
- Probabilidad de al menos uno = 100 % - 2,8 % = 97,2 %.
- Arcanos mayores esperados = 10 × 22 / 78 = 2,8.

Una cruz celta sin un solo arcano mayor es poco común. Ocurre una vez cada 35 lecturas, más o menos.

Para una carta concreta, como El Sol, la probabilidad en 10 cartas es de 10 / 78 = 12,8 %. En una tirada de tres cartas es de 3 / 78 = 3,8 %.

## Lo que la calculadora deja fuera

La calculadora supone una mezcla justa. Una baraja física barajada pocas veces puede mantener grupos de cartas juntos, así que las tiradas reales pueden diferir.

Tampoco te dice qué significa una carta en una posición ni si salió invertida. La app Tarot Spread Journal saca las cartas sin repetir de las 78 cartas Rider-Waite-Smith, gira cada una con un 50 % de probabilidad si dejas activadas las cartas invertidas y muestra el significado de Waite junto a cada carta. Guarda cada lectura con su pregunta y sus notas, así que durante unos meses puedes comprobar cuántas veces salió de verdad esa carta que crees favorita.

An interactive calculator is on the web page: https://apps.schimpf.es/tarot-spread-journal/es/tarot-card-probability-calculator/
