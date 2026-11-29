# Calculadora CSI de piscina: índice de saturación

> Calculadora CSI de piscina con la fórmula completa y un ejemplo. Apunta el resultado en tu registro de análisis de agua y mira qué corregir si falla.

- Web: https://apps.schimpf.es/offline-pool-chemistry-log/es/pool-csi-calculator/
- App: Registro de análisis de agua, https://apps.schimpf.es/offline-pool-chemistry-log/es/index.md
El índice de saturación de calcita (CSI) indica si el agua de tu piscina tiende a disolver el revoco y el metal o a dejar cal. Un CSI cercano a cero significa agua equilibrada. En esta página tienes una calculadora, la fórmula y un ejemplo.

## Calculadora CSI

An interactive calculator is on the web page: https://apps.schimpf.es/offline-pool-chemistry-log/es/pool-csi-calculator/

## Cómo leer el resultado

- **Por debajo de -0,3:** corrosiva. El agua puede atacar el revoco, dañar las juntas y deteriorar las piezas metálicas.
- **De -0,3 a +0,3:** equilibrada. Es el margen que Pool Chem Log usa como objetivo.
- **Por encima de +0,3:** incrustante. El calcio puede depositarse en azulejos, superficies, en la célula de sal y en el calentador.

El margen de -0,3 a +0,3 es un objetivo práctico. Las piscinas de revoco son las que más ganan al mantenerse dentro.

## Qué entra en el CSI

El CSI usa estos resultados de análisis:

- pH
- Alcalinidad total (TA) en ppm
- Dureza cálcica (CH) en ppm
- Ácido cianúrico (CYA) en ppm
- Boratos en ppm (opcional)
- Sal en ppm
- Temperatura del agua

ppm es lo mismo que mg/l. Si tu kit da la dureza cálcica en grados franceses (°f), 1 °f son 10 ppm.

El agua caliente deja cal con más facilidad, por eso importa la temperatura. La sal tiene un efecto pequeño a través de la fuerza iónica. Si no conoces tu nivel de sal, la calculadora asume 1.000 ppm, un valor típico del agua de llenado más los subproductos del cloro. Si dejas CYA o boratos en blanco, cuentan como 0.

## La fórmula

Es la fórmula que usan Trouble Free Pool (TFP) y Pool Math, atribuida al químico conocido como "chem geek".

CSI = pH - 6,9395 + log10(CH) + log10(alcalinidad de carbonatos) - 2,56 x sqrt(I) / (1 + 1,65 x sqrt(I)) - 1412,5 / T

Donde:

- **Alcalinidad de carbonatos** = TA - 0,38772 x CYA / (1 + 10^(6,83 - pH)) - 4,63 x boratos / (1 + 10^(9,11 - pH)). En un kit de análisis, el CYA y los boratos cuentan como TA, pero no ayudan al equilibrio de carbonatos, así que se restan.
- **I (fuerza iónica)** = (1,5 x CH + TA) / 50045 + sal / 58440.
- **T** es la temperatura del agua en kelvin: grados C + 273,15.

Si CH es 0 o la alcalinidad de carbonatos sale en 0 o menos, no se puede calcular el CSI.

## Ejemplo

Una piscina de obra con revoco da estos resultados:

- pH 7,5
- TA 70 ppm
- CH 350 ppm
- CYA 40 ppm
- Boratos 0
- Sal 1.000 ppm (supuesta)
- Agua a 26 °C, es decir, 299,15 K

Paso a paso:

1. Alcalinidad de carbonatos: 10^(6,83 - 7,5) = 0,2138, así que la parte del CYA = 0,38772 x 40 / 1,2138 = 12,78. Alcalinidad de carbonatos = 70 - 12,78 = 57,22.
2. Fuerza iónica: (1,5 x 350 + 70) / 50045 + 1000 / 58440 = 0,01189 + 0,01711 = 0,02900. Su raíz cuadrada es 0,1703.
3. Término iónico: 2,56 x 0,1703 / (1 + 1,65 x 0,1703) = 0,4360 / 1,2810 = 0,3403.
4. Término de temperatura: 1412,5 / 299,15 = 4,7217.
5. Logaritmos: log10(350) = 2,5441 y log10(57,22) = 1,7576.
6. Suma: 7,5 - 6,9395 + 2,5441 + 1,7576 - 0,3403 - 4,7217 = -0,20.

El CSI es de aproximadamente -0,20. Está dentro del margen equilibrado, algo hacia el lado blando.

## Qué corregir si el CSI no es correcto

Si el CSI es demasiado bajo (corrosiva), sube uno de estos valores:

- **Dureza cálcica:** la palanca más fuerte en piscinas de revoco. El cloruro de calcio la sube, pero despacio, así que añádelo por etapas.
- **pH:** subir el pH 0,1 sube el CSI unos 0,1.
- **Alcalinidad total:** el bicarbonato sódico la sube.

Si el CSI es demasiado alto (incrustante), baja el pH con ácido o baja la TA. Para bajar el calcio hay que renovar agua, porque ningún producto lo elimina.

Los objetivos de calcio en Pool Chem Log dependen de la superficie:

| Superficie | Margen de CH (ppm) |
|---|---|
| Revoco o grava | 250 a 650 |
| Vinilo o fibra de vidrio | 50 a 350 |
| Acrílico | 150 a 250 (margen habitual) |

Los márgenes de revoco, grava, vinilo y fibra de vidrio siguen las pautas de TFP. El margen del acrílico es un margen habitual del sector.

## Boratos y sal

Los boratos son opcionales. Algunos propietarios mantienen de 30 a 50 ppm como tampón de pH. Si los usas, inclúyelos en el cálculo, porque los boratos suben la lectura de TA sin ayudar al equilibrio. Las piscinas de agua salada deben introducir su nivel real de sal.

## Límites

El CSI es un modelo y depende de análisis precisos, sobre todo de TA, CH y pH. Un pequeño error de análisis puede mover el CSI 0,1 o más. Repite el análisis antes de hacer un cambio grande, no mezcles nunca productos químicos, usa protección y sigue la etiqueta del producto.

## Sigue el CSI en tu registro de análisis de agua

Pool Chem Log es un registro de análisis de agua para Android que funciona sin conexión. Calcula el CSI con cada análisis que introduces, con boratos y sal incluidos, y usa la temperatura del último análisis. También muestra tus objetivos según la superficie, calcula dosis de calcio, alcalinidad y pH, y guarda un historial de todos tus análisis. La fórmula de la app es la misma que la de esta página. La app está en inglés.
