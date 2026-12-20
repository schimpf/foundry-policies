# Densidad de carga a clase de flete NMFC para palés LTL

> Convierte el peso y el tamaño de un palé en densidad de carga y clase de flete NMFC, y mira cuánto peso o altura lo pasa a la clase siguiente.

- Web: https://werkalio.com/pallet-freight-estimator/es/density-to-freight-class-calculator/
- App: Calculadora de palés, https://werkalio.com/pallet-freight-estimator/es/index.md
## Cómo se obtiene la clase

Los transportistas LTL clasifican la mayor parte de la carga general por densidad: el peso del envío dividido entre el espacio que ocupa. Las clases vienen de la NMFC, el sistema de clasificación de los transportistas de EE. UU.

1. Cubicaje en pies cúbicos = largo (in) x ancho (in) x alto (in) / 1728. El alto es el punto más alto de la carga, con la base del palé incluida. En metros cúbicos, 1 pie cúbico = 0,0283 m³.
2. Densidad de carga en libras por pie cúbico (pcf) = peso total en libras / cubicaje. 1 pcf son 16,02 kg/m³.
3. La densidad se asigna a una de 18 clases, de 50 a 500. Cada clase empieza en un límite inferior de densidad: 50 desde 50 pcf, 55 desde 35, 60 desde 30, 65 desde 22,5, 70 desde 15, 77,5 desde 13,5, 85 desde 12, 92,5 desde 10,5, 100 desde 9, 110 desde 8, 125 desde 7, 150 desde 6, 175 desde 5, 200 desde 4, 250 desde 3, 300 desde 2, 400 desde 1 y 500 por debajo.

Un palé más denso recibe un número de clase más bajo, lo que suele significar una tarifa más baja.

## Ejemplo resuelto

Un palé de 48 x 40 in (122 x 102 cm) pesa 760 lb (345 kg) con el palé incluido y mide 54 in (137 cm) de alto.

- Cubicaje = 48 x 40 x 54 / 1728 = 60 pies cúbicos (1,70 m³)
- Densidad = 760 / 60 = 12,67 pcf (203 kg/m³)
- 12,67 está entre 12 y 13,5, así que la clase es 85

La clase 85 con este tamaño cubre de 720 lb (327 kg) hasta 810 lb (367 kg). Con 810 lb la densidad llega a 13,5 y la clase baja a 77,5. Por debajo de 720 lb sube a 92,5. La calculadora muestra estos límites para tus propios números.

## Lo que la calculadora deja fuera

Esta página toma el peso y la altura tal como los mediste. La app los calcula por ti:

- Suma el peso de cada SKU del palé más la tara del palé.
- Calcula cuántas cajas caben en cada capa, prueba las dos orientaciones y toma la pila más alta más 6 in de base.
- Te deja fijar una altura de pila y nunca usa una más baja que la altura calculada.
- Trabaja en sistema imperial o métrico (cm, kg) y mantiene el resultado al momento mientras cambias el número de cajas.

En la página de la [calculadora de clase de flete](../freight-class-calculator/) empiezas desde las medidas de la caja, y en la de la [calculadora de cubicaje de palet](../pallet-cube-calculator/) verás cómo se forma la altura.

## Límites de una clase por densidad

La clase de aquí sale solo de la densidad. Algunas mercancías tienen una clase NMFC propia del artículo que prevalece sobre la densidad, y la app no las cubre. Además, el transportista puede volver a medir y a pesar, así que toma el resultado como una estimación y confirma la clase con tu transportista.

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/es/density-to-freight-class-calculator/
