# Calculadora de cosecha: estrategia económica por turnos

> Planifica tus campos en Der Monarch: cosecha mínima y máxima, límite de siervos y estado del suelo el año siguiente.

- Web: https://apps.schimpf.es/der-monarch/es/turn-based-economic-strategy-harvest-calculator/
- App: Monarch: Estrategia económica, https://apps.schimpf.es/der-monarch/es/index.md
## Cómo se calcula la respuesta

En Der Monarch repartes tu tierra entre patatas, grano y avena. El resto queda en barbecho. Cada cultivo recibe una tirada anual entre un rendimiento bajo y uno alto por Morgen, y el resultado se multiplica por la fuerza del suelo dividida entre 100.

| Cultivo | Rendimiento por Morgen | Desgaste del suelo |
|---|---|---|
| Patatas | 2,6 a 3,5 | 8 |
| Grano | 1,8 a 5,2 | 6 |
| Avena | 2,5 a 2,7 | 3 |

Cada siervo puede trabajar como máximo 6 Morgen. Si siembras más que siervos × 6, todos los cultivos se reducen en el mismo factor. La calculadora suma el rendimiento mínimo y el máximo de la tierra sembrada y compara ambos con la necesidad de 7 fanegas por persona.

El suelo cambia en % de barbecho × 0,6 menos la suma de la parte de cada cultivo × desgaste / 100, redondeado y mantenido entre 40 y 100.

## Ejemplo de cálculo

Tienes 12.000 Morgen, 1.500 siervos y 2.140 habitantes. El suelo está al 80 %. El plan es 40 % patatas, 35 % grano, 15 % avena y 10 % barbecho.

1. Quieres sembrar 10.800 Morgen, pero 1.500 siervos solo pueden trabajar 9.000. El factor es 0,833.
2. La tierra sembrada es de 4.000 Morgen de patatas, 3.500 de grano y 1.500 de avena.
3. Cosecha mínima: (4.000 × 2,6 + 3.500 × 1,8 + 1.500 × 2,5) × 0,8 = 16.360 fanegas.
4. Cosecha máxima: (4.000 × 3,5 + 3.500 × 5,2 + 1.500 × 2,7) × 0,8 = 29.000 fanegas.
5. La necesidad es 2.140 × 7 = 14.980, así que incluso el peor año alimenta a todos.
6. El desgaste es 5,75 y el barbecho aporta 6, así que el suelo se queda al 80 %.

## Qué deja fuera la calculadora

La app sortea el tiempo por ti cada año, y Milde, Normal y Hart inclinan las tiradas. Después las ratas se comen hasta el 5 %, el 10 % o el 16 % del grano que tienes. Una guerra reduce tu cosecha un 2 % por compañía enviada, y una invasión cuesta al defensor un 5 % más un 3 % por cada compañía atacante. La app también cubre alimentación, impuestos, comercio, construcción y rutas marítimas en un año de nueve pasos. Todo el texto de la app está en alemán.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/es/turn-based-economic-strategy-harvest-calculator/
