# Calculadora de grano: alimentar al pueblo en Der Monarch

> ¿Cuánto grano repartir en Der Monarch? Introduce población, impuestos y justicia y mira nacimientos, muertes, hambre y migración del año.

- Web: https://apps.schimpf.es/der-monarch/es/feed-your-people-game-grain-calculator/
- App: Monarch: Estrategia económica, https://apps.schimpf.es/der-monarch/es/index.md
## Cómo se calcula la respuesta

Der Monarch es un juego de estrategia económica por turnos en el que la alimentación decide cuántos de tus habitantes se quedan. La necesidad es de 7 fanegas por persona, contando siervos, comerciantes, clero y nobles. La calculadora divide el grano repartido entre esa necesidad para obtener una proporción y aplica la misma previsión anual que el juego muestra en la pantalla de alimentación (Volk ernähren).

- Nacimientos: siervos × 3 % × la proporción, con la proporción limitada a 1,2
- Muertes: población × 1,5 %
- Muertos de hambre: solo con proporción menor que 1, población × (1 − proporción) × 25 %
- Migración: (proporción limitada a 1,5 − 1) × población × 8 %, más (30 − presión fiscal) × población × 0,15 %, más el ánimo de la justicia × población

La presión fiscal es (aduanas + impuesto sobre la renta) / 2. El ánimo de la justicia es +0,01 con Milde, 0 con Gerecht, −0,01 con Streng y −0,03 con Grausam. Un resultado de migración positivo significa inmigrantes y uno negativo significa que la gente se marcha.

## Ejemplo de cálculo

Toma la posición inicial: 1.820 siervos, 196 comerciantes, 88 clérigos y 36 nobles, que son 2.140 habitantes y una necesidad de 14.980 fanegas. Las aduanas están al 20 %, el impuesto sobre la renta al 25 % y la justicia es Gerecht. Al 100 % hay 55 nacimientos, 32 muertes y una migración de +24, así que la población crece en 47.

Sube ahora las aduanas al 40 % y el impuesto sobre la renta al 50 %. La presión fiscal pasa a 45 y la parte fiscal de la migración se convierte en −48. Los nacimientos y las muertes siguen igual, así que al 100 % la población baja en 25. Aunque estén bien alimentados, los habitantes se marchan si los impuestos son altos.

## Qué deja fuera la calculadora

El juego liquida la alimentación al final del año, después de las ratas y la cosecha. Limita el grano repartido a lo que tienes tras las ratas más la cosecha nueva, y las ratas se llevan hasta el 5 % en Milde, el 10 % en Normal y el 16 % en Hart. Los barcos pueden traer colonos, que se suman al cambio neto, y la guerra puede quitar grano. La app también sortea el tiempo y los precios cada año y juega el año entero en nueve pasos para uno a cuatro soberanos en un dispositivo. Todo el texto de la app está en alemán.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/es/feed-your-people-game-grain-calculator/
