# Hipoteca fija o variable: simulador con euríbor

> Hipoteca fija o variable en España. Compara los intereses totales con el euríbor que elijas y calcula el euríbor de equilibrio de tu préstamo.

- Web: https://apps.schimpf.es/morgage-calc/es/fixed-or-variable-mortgage-calculator/
- App: Hipoteca Euríbor: Simulador, https://apps.schimpf.es/morgage-calc/es/index.md
## Cómo se calcula

El simulador construye dos cuadros de amortización para el mismo préstamo, mes a mes. La hipoteca fija cobra el TIN que introduces. La variable cobra euríbor más tu diferencial, y el euríbor se mantiene en el nivel que escribes durante todo el plazo. Cada mes los intereses son el capital pendiente por el tipo anual dividido entre 12, redondeados al céntimo. La cuota sigue el sistema francés (anualidad). La diferencia entre los dos intereses totales es el titular.

El euríbor de equilibrio es el nivel constante de euríbor en el que los dos préstamos cuestan los mismos intereses totales. El simulador lo busca entre -1 % y 15 %. Si el euríbor se queda por debajo, la hipoteca variable sale más barata. Si se queda por encima, sale más barata la fija. El euríbor rara vez se mantiene igual durante 30 años, así que compara el euríbor de equilibrio con el nivel medio que esperas.

## Ejemplo resuelto

Préstamo de 200.000 € a 30 años. Tipo fijo del 2,60 %. Variable a euríbor + 0,60 puntos.

| Euríbor | Tipo variable | Intereses totales, fija | Intereses totales, variable |
|---|---|---|---|
| 2,00 % | 2,60 % | unos 88.300 € | unos 88.300 € |
| 3,00 % | 3,60 % | unos 88.300 € | unos 127.300 € |

Con el 2,00 % los dos préstamos cobran el 2,60 %, así que el 2,00 % es el euríbor de equilibrio. Con un 3,00 % constante, la cuota mensual es de unos 800,72 € en la fija y de unos 909,28 € en la variable, y la fija sale unos 39.000 € más barata en 30 años.

## Qué no incluye el simulador

- Un euríbor que se mueve. Hipoteca calcula escenarios de euríbor (optimista, base y pesimista, alcanzados en 24 meses) y 1.000 futuros aleatorios con un modelo Vasicek. La app muestra percentiles de la cuota y el porcentaje de futuros por encima de la cuota de hoy.
- Hipotecas mixtas, como 5 años al 2,20 % y después euríbor + 0,70.
- Revisiones anuales en la fecha de revisión. Aquí el índice es constante, así que el tipo nunca cambia.
- Vinculaciones (nómina, seguro de hogar y de vida) que bajan el tipo, y si te compensan.
- La TAE, que incluye comisiones y vinculaciones.

Comprueba el diferencial, el periodo de revisión y las condiciones de amortización anticipada en la oferta de tu banco (FEIN). El resultado es una estimación.

An interactive calculator is on the web page: https://apps.schimpf.es/morgage-calc/es/fixed-or-variable-mortgage-calculator/
