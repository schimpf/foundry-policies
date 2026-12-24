# Calculadora de amortización anticipada de hipoteca

> Calcula cuántos intereses ahorras y cuántos meses recortas al amortizar parte de tu hipoteca o préstamo. Con ejemplo, simulador y fuentes legales.

- Web: https://werkalio.com/loan-payoff-calculator/es/calculadora-amortizacion-anticipada/
- App: Calculadora de Amortización, https://werkalio.com/loan-payoff-calculator/es/index.md
## Qué te dice una calculadora de amortización anticipada

Una calculadora de amortización toma el capital pendiente, el tipo de interés y la cuota, añade un pago extra y compara el resultado con tu plan actual. Tres cifras importan: el ahorro de intereses, los meses recortados y la nueva fecha final. El simulador de abajo las calcula para una hipoteca, un préstamo del coche o cualquier préstamo con cuota fija.

An interactive calculator is on the web page: https://werkalio.com/loan-payoff-calculator/es/calculadora-amortizacion-anticipada/

Introduce la cuota que pagas hoy. Después puedes añadir un pago extra mensual, una amortización parcial única o ambos. Con la casilla marcada se calculan pagos de la mitad de la cuota cada 14 días. Si dejas vacíos los campos extra, solo verás tu plan actual.

## Cómo se calcula

El simulador sigue el cuadro de amortización habitual con cuotas mensuales:

1. Los intereses del mes son el capital pendiente por el tipo anual dividido entre 12, redondeados al céntimo.
2. La cuota cubre primero esos intereses. Lo que sobra reduce el capital pendiente.
3. El pago extra va entero a capital, así que los intereses del mes siguiente son menores.
4. La última cuota se recorta a lo que todavía se debe.

Si conoces el plazo y no la cuota, esta es capital x r / (1 - (1 + r)^-n), donde r es el tipo anual dividido entre 12 y n son los meses. El resultado se redondea hacia arriba al siguiente céntimo. Con un tipo del 0 %, la cuota es el capital dividido entre n, redondeado hacia arriba.

La cuota debe superar los intereses del primer mes. Si no, el capital nunca baja y no existe fecha final.

## Ejemplo: hipoteca de 200.000 € al 6 % a 30 años

La cuota mensual es de 1.199,11 € (solo capital e intereses). En 360 cuotas los intereses suman unos 231.680 €.

Ahora añade 200 € al mes:

| Plan | Cuotas | Intereses totales | Fecha final |
|---|---|---|---|
| Plan actual | 360 | unos 231.680 € | a los 30 años |
| 200 € extra al mes | 252 | unos 151.900 € | a los 21 años aproximadamente |

Los 200 € son cerca del 17 % de la cuota normal. Ahorran unos 79.800 € de intereses y recortan 108 meses, es decir, 9 años. El simulador de arriba da la cifra exacta al céntimo. El efecto viene de los primeros años. En el primer mes, 1.000 € de la cuota son intereses y solo 199,11 € amortizan capital. Los 200 € extra casi duplican esa amortización.

## Reducir plazo con la misma cuota

El simulador mantiene la cuota y acorta el plazo. Es la opción que más intereses ahorra, porque el capital baja más rápido durante más meses. Al amortizar parcialmente, muchos bancos también ofrecen reducir la cuota y mantener el plazo. Esa variante no está en el simulador. Pregunta a tu banco qué opción aplica por defecto.

## Pagos cada 14 días

Con pagos cada 14 días pagas la mitad de la cuota mensual. Un año tiene 26 pagos así, que equivalen a 13 cuotas mensuales en lugar de 12. Es como añadir una cuota al año, repartida durante el año.

El simulador aplica a cada periodo de 14 días el tipo anual dividido entre 26. Muchos bancos solo cargan una vez al mes, o cobran por cambiar el ritmo de pago. En ese caso el ahorro es menor, y un pago extra mensual refleja mejor tu situación.

## Amortización parcial única

Un pago único entra en el número de cuota que elijas, donde 1 es la próxima. Cuanto antes se pague, más intereses se evitan, porque esa parte del capital deja de generar intereses el resto del plazo. Prueba 10.000 € en la cuota 1 y en la cuota 60 con el mismo préstamo y compara el ahorro.

## Qué dice la ley sobre comisiones

Consulta siempre el texto vigente y tu contrato.

- Hipotecas: el artículo 23 de la Ley 5/2019, de 15 de marzo, reguladora de los contratos de crédito inmobiliario, limita la comisión por amortización anticipada. En préstamos a tipo variable es del 0,25 % del capital amortizado durante los tres primeros años, o del 0,15 % durante los cinco primeros si el contrato lo prevé. En préstamos a tipo fijo, la comisión máxima es del 2 % durante los diez primeros años y del 1,5 % después, sin superar la pérdida financiera del banco.
- Préstamos al consumo: el artículo 30 de la Ley 16/2011, de contratos de crédito al consumo, permite una compensación de hasta el 1 % del importe reembolsado si queda más de un año de contrato, y del 0,5 % si queda un año o menos.

Las dos leyes se publican en el Boletín Oficial del Estado (boe.es).

## Qué no incluye el simulador

El cuadro supone un tipo constante durante todo el préstamo. Si tu hipoteca es variable o mixta, introduce el capital y el tipo actuales y repite el cálculo tras cada revisión. No incluye seguros vinculados, gastos ni comisiones. El plazo máximo que acepta es de 50 años.

## En tu móvil

La app para Android Calculadora de Amortización hace el mismo cálculo y guarda tus datos. Puedes:

- guardar préstamos en el móvil y comparar tu plan actual con un escenario de pago extra, lado a lado
- leer el cuadro de amortización mes a mes, agrupado por años, para tu plan o para el escenario
- fijar un préstamo en el widget de la pantalla de inicio para ver su fecha final
- compartir una tarjeta con el tiempo recortado, con los importes en dinero desactivados hasta que los actives

La app no pide cuenta y tus préstamos se quedan en el dispositivo. Incluye dos préstamos guardados. Más de dos préstamos, hasta 3 escenarios por préstamo lado a lado y la exportación del cuadro en PDF o CSV forman parte de la compra única Pro.
