# Dimensionar tuberías agua: tabla de cobre y PEX en GPM

> Dimensionar tuberías de agua con cobre tipo L y PEX, de 1/2 a 4 pulgadas: GPM máximo a 5 y 8 fps, diámetros interiores y un ejemplo.

- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/copper-and-pex-pipe-size-chart-gpm/
- App: Dimensionar tuberías agua, https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/index.md
Una tubería de cobre tipo L de 3/4" transporta hasta 12,07 GPM (45,7 l/min) a 8 fps y 7,54 GPM (28,5 l/min) a 5 fps. El máximo depende del límite de velocidad que aceptes y del diámetro interior real del tubo. Esta página es una tabla para dimensionar tuberías de agua: caudal máximo por diámetro para cobre tipo L y PEX. Muestra cómo salen los números y calcula el diámetro a partir de un caudal dado.

Equivalencias: 1 GPM = 3,785 l/min, 1 fps = 0,3048 m/s, 1 in = 25,4 mm.

## Por qué la velocidad fija el diámetro

Casi siempre se elige el tubo más pequeño que mantiene la velocidad por debajo de un límite. El agua rápida hace ruido y desgasta el tubo, sobre todo en las líneas de agua caliente. Hay dos límites habituales:

- 8 fps (2,44 m/s) para agua fría.
- 5 fps (1,52 m/s) para agua caliente en cobre.

El IPC no fija un límite de velocidad para estos materiales. Los valores salen de guías de fabricantes y de la Copper Development Association (*Copper Tube Handbook*). El UPC (ediciones 2024 y 2021, Apéndice A, sección A 105.1) da 8 fps para agua fría. La autoridad local decide qué se aplica, así que confírmalo antes de fiarte de un límite.

## La fórmula detrás de la tabla

Despeja la ecuación de la velocidad para obtener el caudal que lleva un tubo a una velocidad dada:

**GPM = velocidad en fps × d² / 0,4085**

Aquí d es el diámetro interior en pulgadas. A 8 fps, GPM = 19,58 × d². A 5 fps, GPM = 12,24 × d².

## Diámetros interiores

Los diámetros interiores vienen de ASTM B88 (cobre tipo L) y ASTM F876 (PEX, SDR 9). El tamaño nominal es solo una etiqueta. En España el cobre se pide por diámetro exterior y espesor (por ejemplo 22 x 1 mm). Estas tablas usan los tamaños de EE. UU.

## Caudal máximo, cobre tipo L

| Tamaño nominal | DI (in) | DI (mm) | GPM máx. a 8 fps (frío) | GPM máx. a 5 fps (caliente) |
|---|---|---|---|---|
| 1/2" | 0,545 | 13,8 | 5,82 | 3,64 |
| 3/4" | 0,785 | 19,9 | 12,07 | 7,54 |
| 1" | 1,025 | 26,0 | 20,58 | 12,86 |
| 1-1/4" | 1,265 | 32,1 | 31,34 | 19,59 |
| 1-1/2" | 1,505 | 38,2 | 44,36 | 27,72 |
| 2" | 1,985 | 50,4 | 77,17 | 48,23 |
| 2-1/2" | 2,465 | 62,6 | 119,0 | 74,37 |
| 3" | 2,945 | 74,8 | 169,9 | 106,2 |
| 4" | 3,905 | 99,2 | 298,6 | 186,6 |

## Dimensionar tuberías de agua con PEX: caudal máximo, PEX (SDR 9)

Con la guía que se usa aquí, el PEX no tiene límite de 5 fps para agua caliente, así que una columna a 8 fps cubre los dos casos.

| Tamaño nominal | DI (in) | DI (mm) | GPM máx. a 8 fps |
|---|---|---|---|
| 1/2" | 0,475 | 12,1 | 4,42 |
| 3/4" | 0,671 | 17,0 | 8,82 |
| 1" | 0,862 | 21,9 | 14,55 |
| 1-1/4" | 1,054 | 26,8 | 21,76 |
| 1-1/2" | 1,244 | 31,6 | 30,31 |
| 2" | 1,629 | 41,4 | 51,97 |
| 2-1/2" | 2,011 | 51,1 | 79,20 |
| 3" | 2,400 | 61,0 | 112,8 |
| 4" | 3,162 | 80,3 | 195,8 |

Compara las dos tablas. Con el mismo tamaño nominal, el PEX transporta menos, porque su pared es más gruesa y su diámetro interior es menor. Una línea de PEX de 1" lleva unos 14,5 GPM (55 l/min) a 8 fps, mientras que el cobre L de 1" lleva unos 20,6 GPM (78 l/min).

## Cómo usar la tabla

1. Busca tu caudal de diseño en GPM (1 GPM = 3,785 l/min). Si tienes unidades de fixture, conviértelas con la curva de Hunter (consulta [WSFU a GPM](../wsfu-to-gpm-conversion-chart/)).
2. Elige el material y el límite de velocidad.
3. Baja por la columna hasta el primer tamaño cuyo GPM máximo sea igual o mayor que tu caudal.

## Ejemplo

Una línea de agua caliente debe llevar 14,6 GPM (55,3 l/min) en cobre tipo L, con el límite de 5 fps para agua caliente.

1. 3/4" admite como máximo 7,54 GPM, demasiado poco.
2. 1" admite como máximo 12,86 GPM, todavía poco.
3. 1-1/4" admite como máximo 19,59 GPM. Es el primer tamaño que sirve.

Comprueba la velocidad: 0,4085 × 14,6 / 1,265² = 3,7 fps (1,14 m/s). El mismo caudal en una línea de agua fría a 8 fps cabría en 1" (5,7 fps, 1,73 m/s).

## Comprueba también la pérdida por fricción

La velocidad es solo una parte de la comprobación, porque los tramos largos pierden presión. La pérdida por fricción de Hazen-Williams para el ejemplo de agua fría (14,6 GPM, cobre L de 1", C = 130) es de unos 6,99 psi por cada 100 ft (0,48 bar por cada 30,5 m). En un tramo de 60 ft (18,3 m) son unos 4,2 psi (0,29 bar). La página de la [fórmula de Hazen-Williams para la pérdida por fricción](../hazen-williams-friction-loss-formula/) muestra el cálculo completo.

## Límites de esta tabla y del IPC y el UPC

- Los valores son calculados y pueden diferir un poco de las tablas impresas.
- Los tamaños mínimos del código siguen vigentes. Por ejemplo, el IPC 2024 fija 3/4" como mínimo para una acometida (sección 603.1) y el UPC 2024 fija 3/4" para el suministro del edificio (sección 610.8). Un resultado de 1/2" en la tabla no lo anula.
- Los accesorios, contadores, desnivel y presión de red no forman parte de esta tabla.
- El IPC y el UPC son normas de EE. UU. En España rige el CTE DB HS 4 para el suministro de agua.

## Dimensionar tuberías de agua con la app

La app Offline Plumbing Pipe Sizing para Android construye esta tabla para tu caudal exacto. Introduce GPM o WSFU, elige IPC o UPC, la edición 2024 o 2021 y un material. Marca el diámetro más pequeño dentro del límite de velocidad y muestra la velocidad y los psi por cada 100 ft de todos los tamaños de 1/2" a 4". Puedes cambiar el límite de velocidad y volver al valor por defecto. Funciona sin conexión. La app está en inglés y calcula en unidades de EE. UU. Cobre L y PEX están disponibles desde el primer inicio. Cobre K y M, CPVC, PEX-AL-PEX y PE-RT, además de los trabajos guardados, vienen con la compra única de Pro.

## Fuentes

- ASTM B88, Standard Specification for Seamless Copper Water Tube (diámetros interiores, tipo L).
- ASTM F876, Standard Specification for Crosslinked Polyethylene (PEX) Tubing (diámetros interiores SDR 9).
- Copper Development Association, *Copper Tube Handbook* (guía de velocidad para cobre).
- International Plumbing Code (ICC), edición 2024, sección 603.1.
- Uniform Plumbing Code (IAPMO), edición 2024, secciones 610.8 y Apéndice A, A 105.1.
