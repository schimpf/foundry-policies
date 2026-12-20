# Calculadora LTL de pies lineales y plazas de palé

> Estima los pies lineales y las plazas de palé que ocupan tus palés en un remolque LTL según el tamaño, la altura de carga y si se apilan.

- Web: https://werkalio.com/pallet-freight-estimator/es/ltl-linear-feet-calculator/
- App: Calculadora de palés, https://werkalio.com/pallet-freight-estimator/es/index.md
## Por qué los transportistas piden pies lineales

Algunos transportistas LTL cobran o limitan un envío según el espacio de suelo que ocupa en el remolque, y no solo según el peso y la clase. Es habitual en cargas largas o voluminosas y en presupuestos por volumen. Importan dos números, los pies lineales y las plazas de palé.

Los pies lineales no equivalen a los metros de carga (LDM). La app no calcula LDM.

## Cómo se calculan los números

La calculadora sigue las reglas de la app:

- Pies lineales = largo (in) x ancho (in) / (96 x 12). El 96 corresponde a un remolque de 96 in (8 ft) de ancho, así que el resultado es el largo de suelo del remolque que ocupa la base del palé. Multiplica por el número de palés para el total.
- Las plazas de palé son 0,5 por palé cuando todas las cajas son apilables y la altura total es de 48 in o menos. En cualquier otro caso un palé cuenta como 1 plaza.

El valor métrico son los pies lineales por 0,3048 metros por pie. 96 in son 2,44 m y 48 in son 122 cm.

## Ejemplo resuelto

Cuatro palés de 48 x 40 in (122 x 102 cm), cada uno de 44 in (112 cm) de alto con cajas apilables:

- Un palé: 48 x 40 / 1152 = 1,67 pies lineales (0,51 m)
- Cuatro palés: 1,67 x 4 = 6,7 pies lineales (2,0 m)
- Cada palé es apilable y 44 in es menos de 48 in, así que cada uno cuenta como 0,5 plazas, 2 plazas en total

Con una altura de carga de 54 in (137 cm), los mismos cuatro palés cuentan como 4 plazas, porque superan los 48 in.

Un europalé de 120 x 80 cm mide 47,2 x 31,5 in y ocupa 1,29 pies lineales (0,39 m).

## Lo que la calculadora deja fuera

Son números de planificación. Las reglas del propio transportista deciden la cifra facturada: cómo trata el apilado, el doble apilado, los cargos mínimos y el saliente del palé. Confírmalas cuando pidas un presupuesto.

La app cubre el resto del palé:

- Monta el palé con tus SKU guardados y toma de cada SKU si es apilable, de modo que un solo SKU no apilable hace que todo el palé cuente como 1 plaza.
- Calcula la altura a partir del número de cajas y avisa cuando la carga supera la altura máxima del modelo.
- Muestra peso, cubicaje, densidad y clase de flete junto a los pies lineales y las plazas de palé.

Para saber cómo se obtienen la altura y el cubicaje, consulta la [calculadora de cubicaje de palet](../pallet-cube-calculator/). Para ver la clase del mismo palé, usa la [calculadora de clase de flete](../freight-class-calculator/).

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/es/ltl-linear-feet-calculator/
