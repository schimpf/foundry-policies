# Calculadora de sosa cáustica: sosa y agua para tu jabón

> Calcula cuánta sosa y agua necesita una receta de jabón en frío según tus aceites, el índice de saponificación y el sobreengrasado. Con ejemplo.

- Web: https://werkalio.com/soap-lye-calculator/es/soap-lye-calculator/
- App: Calculadora de sosa cáustica, https://werkalio.com/soap-lye-calculator/es/index.md
Una receta de jabón en frío necesita tres cantidades calculadas antes de mezclar nada: el peso de la sosa, el peso del agua y los aceites con los que reacciona. Esta página muestra las fórmulas que usa una calculadora de sosa cáustica, un ejemplo resuelto y una pequeña calculadora que puedes usar aquí mismo.

## La calculadora

An interactive calculator is on the web page: https://werkalio.com/soap-lye-calculator/es/soap-lye-calculator/

La lista de aceites de esta calculadora es una selección corta. La app tiene 55 aceites y mantecas. Los valores están en gramos, y la sosa es hidróxido de sodio (NaOH) salvo que elijas hidróxido de potasio (KOH) o una mezcla de ambos.

## Cómo funciona una calculadora de sosa cáustica

Cada aceite tiene un índice de saponificación, o valor SAP. Es el peso de sosa que reacciona por completo con 1 gramo de ese aceite. El aceite de oliva necesita 0,135 g de NaOH por gramo, y el aceite de coco (76°) necesita 0,183 g.

Los pasos son los mismos en cualquier calculadora de recetas de jabón:

1. Multiplica el peso de cada aceite por su valor SAP.
2. Suma los resultados. Es la sosa que gastaría hasta la última gota de aceite.
3. Multiplica por (1 menos el sobreengrasado). Un sobreengrasado del 5 % significa que usas el 95 % de esa sosa, de modo que el 5 % del aceite queda sin reaccionar en la pastilla.
4. Calcula el agua a partir de la cantidad de agua que elijas.

Para el agua hay dos opciones habituales.

- Agua como porcentaje de los aceites: agua = peso de los aceites × porcentaje ÷ 100. Con un 33 % de agua y 1000 g de aceites, usas 330 g de agua.
- Concentración de la sosa: agua = sosa × (100 − concentración) ÷ concentración. Con una concentración del 30 %, 100 g de sosa necesitan 233,3 g de agua.

La concentración de la sosa es sosa ÷ (sosa + agua) × 100. La app la muestra en cada receta, elijas el método que elijas.

## Ejemplo resuelto

La receta tiene 700 g de aceite de oliva y 300 g de aceite de coco (76°), un sobreengrasado del 5 %, NaOH y agua al 33 % de los aceites.

| Paso | Cálculo | Resultado |
| --- | --- | --- |
| Aceite de oliva | 700 × 0,135 | 94,5 g |
| Aceite de coco | 300 × 0,183 | 54,9 g |
| Sosa sin sobreengrasado | 94,5 + 54,9 | 149,4 g |
| Sosa con un 5 % de sobreengrasado | 149,4 × 0,95 | 141,9 g |
| Agua | 1000 × 33 ÷ 100 | 330 g |
| Concentración de la sosa | 141,9 ÷ (141,9 + 330) | 30,1 % |
| Peso de la tanda | 1000 + 141,9 + 330 | 1471,9 g |

## Porcentajes de aceite en lugar de pesos

Si tu receta indica porcentajes, introduce el peso total de los aceites y la parte de cada uno. El peso de cada aceite es el total × su porcentaje ÷ 100. Los porcentajes deben sumar 100. La app acepta una diferencia de hasta 0,05 y muestra un aviso por encima.

## Comprobaciones de la app

La app te avisa antes de que un número equivocado llegue a la olla.

- Un sobreengrasado menor del 0 % muestra un error, porque el jabón tendría más sosa de la que los aceites pueden usar.
- Un sobreengrasado superior al 30 % muestra un aviso.
- Una concentración de la sosa fuera del 20 % al 50 % muestra un aviso.
- Un agua fuera del 25 % al 50 % de los aceites muestra un aviso.
- Un peso total de aceites superior a 20 000 g o igual a 0 g se rechaza por inverosímil.
- Un aceite sin valor SAP para la sosa elegida detiene el cálculo y nombra el aceite.

## Calidad de la mezcla de aceites

Cada aceite de la app tiene valores de dureza, limpieza, espuma, cremosidad e INS. La app los promedia según el peso. Para el ejemplo anterior el resultado es dureza 35,6, limpieza 20,1, espuma 20,1, cremosidad 15,5 e INS 153,7.

La app los compara con los rangos que publica SoapCalc (soapcalc.net): dureza de 29 a 54, limpieza de 12 a 22, espuma de 14 a 46, cremosidad de 16 a 48 e INS de 136 a 170. En el ejemplo, la cremosidad de 15,5 queda justo por debajo de su rango. Estos números describen los aceites y no predicen cómo se sentirá una pastilla concreta.

## Seguridad y precisión

El hidróxido de sodio es corrosivo para la piel y los ojos (consulta la entrada Sodium hydroxide en la NIOSH Pocket Guide to Chemical Hazards). Usa guantes y gafas, echa la sosa en el agua y nunca al revés, y haz una tanda de prueba pequeña antes de aumentar la cantidad.

Los valores SAP cambian según el proveedor y entre lotes del mismo aceite. Si tu proveedor imprime un valor SAP en la etiqueta o en la ficha técnica, úsalo. La app te deja añadir tus propios aceites con los valores de tu proveedor.

Para la diferencia entre NaOH y KOH, mira [calculadora NaOH y KOH para jabón](../naoh-koh-soap-calculator/). Para el paso del sobreengrasado en detalle, mira [calculadora de sobreengrasado](../superfat-calculator-soap/).

## Úsala en la app

Soap Lye Calculator para Android hace este cálculo en cada receta que guardas. Mantiene juntos los aceites, el sobreengrasado, el agua y el tipo de sosa, convierte entre gramos, onzas y libras, y funciona sin cobertura en el taller. No tiene cuenta, y tus recetas se quedan en tu móvil.
