# Calculadora de sobreengrasado: sosa para cada porcentaje

> Cómo cambia el sobreengrasado la sosa de una receta de jabón: fórmula, tabla del 0 % al 30 % para una receta y los avisos de la app.

- Web: https://werkalio.com/soap-lye-calculator/es/superfat-calculator-soap/
- App: Calculadora de sosa cáustica, https://werkalio.com/soap-lye-calculator/es/index.md
El sobreengrasado es la parte de los aceites que la sosa no gasta. Se fija al calcular la receta, usando menos sosa de la que los aceites podrían consumir. Esta página muestra la fórmula y cómo cambia el peso de la sosa en una receta de ejemplo.

## La fórmula

1. Calcula la sosa que reaccionaría con todos los aceites: suma el peso de cada aceite × su valor SAP.
2. Multiplica por (1 menos sobreengrasado ÷ 100).

Con un sobreengrasado del 5 % el factor es 0,95. Con el 0 % el factor es 1, así que la sosa coincide exactamente con los aceites. El agua no interviene en este cálculo. Cambia la concentración, pero no el peso de la sosa.

Los valores SAP están en gramos de sosa por gramo de aceite y varían según el proveedor. El sobreengrasado es tan exacto como esos valores. Un 5 % sobre el papel puede ser algo más o algo menos en la pastilla.

## Una receta con distintos sobreengrasados

La receta tiene 700 g de aceite de oliva y 300 g de aceite de coco (76°) y usa NaOH. La sosa completa es 700 × 0,135 + 300 × 0,183 = 149,4 g.

| Sobreengrasado | Factor | NaOH |
| --- | --- | --- |
| 0 % | 1,00 | 149,4 g |
| 3 % | 0,97 | 144,9 g |
| 5 % | 0,95 | 141,9 g |
| 8 % | 0,92 | 137,4 g |
| 10 % | 0,90 | 134,5 g |
| 20 % | 0,80 | 119,5 g |
| 30 % | 0,70 | 104,6 g |

Cada punto más de sobreengrasado quita unos 1,5 g de sosa en esta receta. Pasar del 5 % al 8 % cambia la sosa en 4,5 g, algo fácil de errar con una báscula de cocina que marca gramos enteros. Pesa la sosa en una báscula que marque 0,1 g.

## Qué comprueba la app

La app empieza una receta nueva en el 5 % y aplica estas reglas.

- Por debajo del 0 % la app muestra un error. Un sobreengrasado negativo significa más sosa de la que los aceites pueden consumir, y el jabón seguiría siendo cáustico.
- Con el 100 % o más se rechaza la entrada.
- Por encima del 30 % la app muestra un aviso, porque una gran parte del aceite queda sin reaccionar en la pastilla.
- Cualquier valor entre el 0 % y el 30 % se acepta, y decides tú.

El sobreengrasado también vale para las recetas con lejía dual. La reducción se aplica a la parte de NaOH y a la de KOH.

## Cómo leer el resultado

Después de fijar el sobreengrasado, revisa los demás números de la pantalla de resultados. La concentración de la sosa muestra sosa ÷ (sosa + agua), y la app avisa cuando queda fuera del 20 % al 50 %. Para el ejemplo con un 5 % de sobreengrasado y un 33 % de agua, la concentración es del 30,1 %. Con un 30 % de sobreengrasado la sosa baja a 104,6 g, y los mismos 330 g de agua dan un 24,1 %. Un cambio en el sobreengrasado mueve la concentración aunque el agua siga igual, así que mira los dos números cuando compares versiones de una receta.

Los valores de calidad de los aceites (dureza, limpieza, espuma, cremosidad, INS) no dependen del sobreengrasado. Son promedios ponderados de los aceites que elegiste.

## Fijar el sobreengrasado en cada receta

El sobreengrasado es un ajuste de cada receta, así que dos recetas guardadas pueden usar valores distintos. Cuando escalas una receta a otro tamaño de tanda, el peso de cada aceite se multiplica por el mismo factor, y la sosa sale de los nuevos pesos con el mismo porcentaje de sobreengrasado. Una tanda de 1000 g escalada a 1500 g multiplica cada cantidad por 1,5.

## Seguridad y precisión

La sosa es cáustica (consulta la entrada Sodium hydroxide en la NIOSH Pocket Guide to Chemical Hazards). Usa guantes y gafas, echa la sosa en el agua y haz una tanda de prueba pequeña después de cambiar el sobreengrasado o cualquier aceite. Si el proveedor da valores SAP de un aceite, úsalos en lugar de los incluidos.

Para el cálculo completo de sosa y agua con una calculadora, mira la [calculadora de sosa cáustica](../soap-lye-calculator/). Para la diferencia entre NaOH y KOH, mira [calculadora NaOH y KOH para jabón](../naoh-koh-soap-calculator/).

## Úsala en la app

Soap Lye Calculator para Android tiene un campo de sobreengrasado en cada receta. Cámbialo y la sosa, el agua, el peso de la tanda y la concentración se actualizan a la vez. Funciona sin conexión, incluye valores SAP de NaOH y KOH para 55 aceites y mantecas, y te deja añadir tus propios aceites.
