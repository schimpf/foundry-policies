# Calculadora de palés: cajas por palé, capas y peso

> Calcula cuántas cajas caben en un palé con una altura máxima de carga: cajas por capa, capas, peso del palé y cubicaje.

- Web: https://werkalio.com/pallet-freight-estimator/es/cases-per-pallet-calculator/
- App: Calculadora de palés, https://werkalio.com/pallet-freight-estimator/es/index.md
## Cómo se calcula la cantidad

La calculadora usa la misma regla de capas que la app:

1. Cajas por capa: prueba la caja en las dos orientaciones sobre la base del palé. En cada orientación toma cuántas cajas enteras caben a lo largo por cuántas caben a lo ancho. Se queda con el mejor resultado y nunca baja de una caja por capa.
2. Capas: la base del palé ocupa 6 in (15,2 cm) de la altura máxima. El resto se divide entre la altura de la caja y se redondea hacia abajo a capas completas.
3. Cajas en total = cajas por capa x capas.

El peso es cajas x peso de la caja más la tara del palé. El cubicaje usa la altura real de la pila (capas x altura de la caja más 6 in de base) y la densidad es peso / cubicaje.

La calculadora de esta página trabaja con pulgadas y libras (1 in = 2,54 cm, 1 lb = 0,4536 kg). La app también calcula en cm y kg.

## Ejemplo resuelto

Un palé de 48 x 40 in (122 x 102 cm) con una altura máxima de carga de 72 in (183 cm) y cajas de 20 x 16 x 12 in (51 x 41 x 30 cm) que pesan 30 lb (13,6 kg). La tara es de 40 lb (18,1 kg).

- Una orientación: caben 2 cajas en 48 in y 2 en 40 in, es decir, 4 por capa.
- Girada: caben 3 cajas en 48 in (lado de 16 in) y 2 en 40 in (lado de 20 in), es decir, 6 por capa.
- El mejor ajuste es de 6 por capa.
- Capas: (72 - 6) / 12 = 5,5, es decir, 5 capas completas.
- Total: 6 x 5 = 30 cajas.

La carga mide 5 x 12 + 6 = 66 in de alto y pesa 30 x 30 + 40 = 940 lb (426 kg). El cubicaje es 48 x 40 x 66 / 1728 = 73,3 pies cúbicos (2,08 m³) y la densidad 12,8 lb por pie cúbico (205 kg/m³), clase 85.

Ejemplo con europalé: 120 x 80 cm, tara de 25 kg, altura máxima de carga de 180 cm, cajas de 50 x 35 x 30 cm que pesan 12 kg.

- Una orientación: 2 x 2 = 4 por capa. Girada: 3 x 1 = 3 por capa. Se queda en 4 por capa.
- Capas: la base ocupa 15,2 cm, (180 - 15,2) / 30 = 5,49, es decir, 5 capas completas.
- Total: 4 x 5 = 20 cajas.
- Peso: 20 x 12 + 25 = 265 kg. Altura: 5 x 30 + 15,2 = 165,2 cm.
- Cubicaje: 1,59 m³ (56,0 pies cúbicos). Densidad: 167 kg/m³ o 10,4 lb por pie cúbico, clase 100.

## Lo que la calculadora deja fuera

Esta página llena un palé con un solo tamaño de caja hasta el límite de altura. La app funciona al revés y cubre más:

- Tú indicas el número de cajas de cada SKU, mezclas varios SKU en un palé y la altura sale de la pila más alta.
- Guarda tus SKU, con unidades por caja y si se pueden apilar, y tus modelos de palé.
- Avisa cuando la carga supera la altura máxima del modelo.
- Muestra clase de flete, pies lineales y plazas de palé mientras cambias las cantidades.

Las cajas no se giran sobre otras caras y no se prueba ningún patrón entrelazado. Un palé real puede admitir más o menos cajas, y un saliente o un film flojo cambian la altura que mide el transportista. En la página de la [calculadora de cubicaje de palet](../pallet-cube-calculator/) se explica cómo la altura decide el cubicaje.

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/es/cases-per-pallet-calculator/
