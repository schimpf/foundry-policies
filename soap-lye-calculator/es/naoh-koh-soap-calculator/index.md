# Calculadora NaOH y KOH para jabón: sosa y potasa

> Cuánta sosa (NaOH) o potasa (KOH) necesita una receta de jabón, cómo cambian la pureza del KOH y la lejía dual, con un ejemplo resuelto.

- Web: https://werkalio.com/soap-lye-calculator/es/naoh-koh-soap-calculator/
- App: Calculadora de sosa cáustica, https://werkalio.com/soap-lye-calculator/es/index.md
El hidróxido de sodio (NaOH, sosa cáustica) y el hidróxido de potasio (KOH, potasa cáustica) convierten los aceites en jabón, pero necesitan pesos distintos. Esta página explica cómo pasar una receta de uno a otro, qué efecto tiene la pureza del KOH en la cifra y cómo una receta con lejía dual reparte la cantidad.

## Por qué los pesos son distintos

Cada aceite tiene dos índices de saponificación (valores SAP): los gramos de NaOH y los gramos de KOH que reaccionan por completo con 1 gramo de aceite. El valor del KOH es mayor porque una unidad de KOH pesa más que una de NaOH. Las masas molares son de unos 56,11 g/mol para el KOH y 40,00 g/mol para el NaOH, lo que da una proporción de 1,403. La app usa esa proporción cuando añades un aceite propio y rellenas solo uno de los dos valores. Los valores habituales de los aceites la siguen de cerca. El aceite de oliva tiene 0,135 para NaOH y 0,190 para KOH.

El NaOH se usa para el jabón en pastilla. El KOH se usa para el jabón blando y líquido.

## Las fórmulas

Para un tipo de sosa:

1. Suma el peso de cada aceite × su valor SAP, con la columna de NaOH o la de KOH.
2. Multiplica por (1 menos el porcentaje de sobreengrasado ÷ 100).
3. Para KOH, divide entre la pureza en forma de fracción. El KOH con 90 % de pureza necesita la cantidad dividida entre 0,9.

En una receta con lejía dual, eliges el porcentaje de NaOH. La cantidad de NaOH es la cifra completa de NaOH × el factor de sobreengrasado × el porcentaje de NaOH. La cantidad de KOH es la cifra completa de KOH × el factor de sobreengrasado × (1 menos el porcentaje de NaOH) ÷ la pureza.

## Pureza del KOH

El KOH en escamas se vende con algo de agua y carbonato, por eso la etiqueta indica una pureza. La app empieza en el 90 % y admite cualquier valor mayor que 0 y de hasta 100. Usa la cifra de la etiqueta o de la ficha de datos de seguridad de tu proveedor. Una pureza equivocada cambia el peso de la sosa de forma directa: con un 90 % de pureza necesitas un 11 % más de escamas que con un 100 %.

La app trata el NaOH como puro al 100 %, igual que la mayoría de las calculadoras de jabón. Si tu NaOH tiene menos pureza, consulta los datos del proveedor.

## Ejemplo resuelto

La receta tiene 700 g de aceite de oliva y 300 g de aceite de coco (76°), un sobreengrasado del 5 % y agua al 33 % de los aceites (330 g).

Sosa completa sin sobreengrasado:

- NaOH: 700 × 0,135 + 300 × 0,183 = 149,4 g
- KOH: 700 × 0,190 + 300 × 0,257 = 210,1 g

| Tipo de sosa | Cálculo | Sosa | Agua | Concentración |
| --- | --- | --- | --- | --- |
| Solo NaOH | 149,4 × 0,95 | 141,9 g | 330 g | 30,1 % |
| Solo KOH, 90 % de pureza | 210,1 × 0,95 ÷ 0,9 | 221,8 g | 330 g | 40,2 % |
| 80 % NaOH, 20 % KOH | 113,5 g de NaOH + 44,4 g de KOH | 157,9 g | 330 g | 32,4 % |

La misma cantidad de agua da una solución más fuerte con KOH, porque el peso de la sosa es mayor. Por eso muchos jaboneros eligen el agua según la concentración. En la app puedes cambiar entre agua como porcentaje de los aceites y agua como concentración de la sosa. Con concentración, agua = sosa × (100 − concentración) ÷ concentración.

## Rangos que revisa la app

La app muestra un aviso cuando la concentración de la sosa es menor del 20 % o mayor del 50 %, y cuando el agua es menor del 25 % o mayor del 50 % de los aceites. El ejemplo con solo KOH, con un 40,2 %, está dentro del rango.

Si un aceite no tiene valor SAP para la sosa que elegiste, la app se detiene y nombra el aceite. Los aceites propios aceptan valores de NaOH de 0,05 a 0,30 y de KOH de 0,07 a 0,42, así que un error al teclear como 1,35 en lugar de 0,135 se detecta antes de guardar.

## Seguridad

El NaOH y el KOH son corrosivos para la piel y los ojos (consulta las entradas Sodium hydroxide y Potassium hydroxide en la NIOSH Pocket Guide to Chemical Hazards). Usa guantes y gafas, echa la sosa en el agua y prueba una tanda pequeña cuando cambies de tipo de sosa. Los valores SAP cambian según el proveedor, así que compara los resultados con los datos del tuyo.

Los fundamentos del cálculo están en la página [calculadora de sosa cáustica](../soap-lye-calculator/), que incluye una calculadora. El papel del factor de sobreengrasado se explica en [calculadora de sobreengrasado](../superfat-calculator-soap/).

## Úsala en la app

Soap Lye Calculator para Android tiene un selector de tipo de sosa con NaOH, KOH y lejía dual, un campo para la pureza del KOH y otro para el porcentaje de NaOH. Incluye valores SAP de NaOH y KOH para 55 aceites y mantecas, funciona sin cobertura y guarda tus recetas en el móvil.
