# Fórmula de la cuota de la hipoteca: euríbor y ejemplo

> Fórmula de la cuota mensual de una hipoteca con ejemplo de 200.000 euros al 2,60 % a 30 años. Hipoteca fija o variable y efecto del euríbor.

- Web: https://apps.schimpf.es/morgage-calc/es/mortgage-monthly-payment-formula/
- App: Hipoteca Euríbor: Simulador, https://apps.schimpf.es/morgage-calc/es/index.md
En una hipoteca fija la cuota es la misma todos los meses. Sale de una fórmula, la de amortización francesa (o de anualidad), que usa cualquier simulador de hipoteca en España. Esta página explica la fórmula, resuelve un ejemplo a mano y muestra a dónde va el dinero.

## La fórmula

Cuota = C × i / (1 − (1 + i)^−n)

- C es el capital del préstamo.
- i es el tipo mensual: el tipo anual (TIN) dividido entre 12.
- n es el número de cuotas mensuales: años × 12.

Si el tipo es 0 %, la fórmula no sirve (divide entre cero). La cuota es entonces C / n.

## Ejemplo resuelto

Préstamo de 200.000 euros, TIN del 2,60 %, 30 años.

1. Tipo mensual: i = 0,026 / 12 = 0,0021667
2. Número de cuotas: n = 30 × 12 = 360
3. (1 + i)^−360 = aproximadamente 0,4588
4. 1 − 0,4588 = 0,5412
5. Cuota = 200.000 × 0,0021667 / 0,5412 = aproximadamente 800,68 euros al mes

Durante todo el préstamo:

- Total pagado: 360 × 800,68 = aproximadamente 288.245 euros
- Intereses totales: aproximadamente 88.245 euros

## A dónde va cada cuota

Cada mes el banco cobra intereses sobre lo que aún debes. El resto de la cuota reduce la deuda.

1. Intereses = capital pendiente × i
2. Capital amortizado = cuota − intereses
3. Nuevo capital pendiente = capital pendiente anterior − capital amortizado

Mes 1 del ejemplo:

- Intereses: 200.000 × 0,0021667 = 433,33 euros
- Capital amortizado: 800,68 − 433,33 = aproximadamente 367,35 euros
- Nuevo capital pendiente: aproximadamente 199.632,65 euros

Como el capital pendiente baja, los intereses también bajan y de cada cuota posterior va más a capital. La cuota no cambia.

| Mes | Parte de intereses | Parte de capital |
|---|---|---|
| 1 | aproximadamente 54 % | aproximadamente 46 % |
| Último | menos del 1 % | más del 99 % |

## Qué cambia más la cuota

- Plazo. Un plazo más largo baja la cuota pero sube los intereses totales. Con el mismo 2,60 %, 20 años en lugar de 30 suben la cuota a unos 1.070 euros y bajan los intereses totales a unos 56.700 euros.
- Tipo. En el ejemplo, pasar del 2,60 % al 3,60 % sube la cuota de unos 801 a unos 909 euros, cerca de un 14 % más.
- Importe. La cuota es proporcional al préstamo. Si el préstamo se reduce a la mitad, la cuota también.

## Hipoteca fija o variable y euríbor

La fórmula supone que el tipo no cambia. En una hipoteca variable el tipo es el euríbor más un diferencial y se revisa en cada fecha de revisión (normalmente cada 12 meses). En cada revisión el banco recalcula la cuota con la misma fórmula, con estos datos:

- C = el capital pendiente
- i = el nuevo tipo dividido entre 12
- n = los meses que faltan

Así, una cuota variable es el mismo cálculo repetido con datos nuevos. La cuota de hoy solo vale hasta la próxima revisión. Una hipoteca fija mantiene una cuota todo el plazo, una hipoteca con euríbor cambia en cada revisión y una hipoteca mixta hace las dos cosas, una detrás de otra.

## Lo que la fórmula no incluye

- TIN y TAE. La fórmula usa el TIN, el tipo nominal. La TAE también cuenta comisiones y productos obligatorios como seguros, así que suele ser mayor que el TIN.
- Gastos de compra de vivienda. Impuestos, notaría, registro y la entrada se pagan aparte del préstamo y no están en la cuota.
- Redondeo. Los bancos redondean cada cuota al céntimo. El cuadro de amortización de tu banco puede diferir unos céntimos de un cálculo a mano.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/morgage-calc/es/mortgage-monthly-payment-formula/

## Simulador de hipoteca con euríbor en la app

Hipoteca, un simulador de hipoteca para España, aplica esta fórmula a tu propia oferta. Introduce el precio, los ahorros, el plazo y el tipo de interés y verás la cuota mensual, el TIN y la TAE, el reparto entre capital e intereses y el dinero que necesitas el primer día. La tabla anual y el gráfico del capital pendiente muestran cómo baja la deuda, y puedes exportar el cuadro de amortización en PDF o CSV. En hipotecas variables y mixtas, la app también prueba qué pasa con la cuota si sube el euríbor.

Los resultados son estimaciones y no sustituyen una oferta de tu banco.
