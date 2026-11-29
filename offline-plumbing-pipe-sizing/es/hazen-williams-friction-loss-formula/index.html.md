# Calculadora Hazen-Williams: pérdida por fricción

> Calculadora Hazen-Williams para dimensionar tuberías de agua: fórmula en psi por 100 ft, valores C del cobre y el PEX y un ejemplo paso a paso.

- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/hazen-williams-friction-loss-formula/
- App: Dimensionar tuberías agua, https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/index.md
Hazen-Williams es el método habitual para estimar la pérdida por fricción en tuberías de agua. Es sencillo, usa unidades de EE. UU. y es lo bastante preciso para dimensionar tuberías de agua fría y caliente. Esta página da la fórmula, los valores C que se usan para cobre y plástico, una calculadora de pérdida por fricción y un ejemplo que puedes seguir a mano.

Equivalencias: 1 GPM = 3,785 l/min, 1 ft = 0,3048 m, 1 in = 25,4 mm, 1 psi = 0,06895 bar, 1 fps = 0,3048 m/s.

## Fórmula de pérdida por fricción en psi por 100 ft

Para agua en una tubería llena, la pérdida por fricción en psi por cada 100 pies de tubo es:

**psi por 100 ft = 100 × 4,52 × Q^1,852 / (C^1,852 × d^4,8704)**

Donde:

- Q es el caudal en galones por minuto (GPM).
- C es el coeficiente de rugosidad de Hazen-Williams. Una C más alta significa un tubo más liso.
- d es el diámetro interior real del tubo en pulgadas. El tamaño nominal no entra en la fórmula.

La fórmula procede del trabajo de Williams y Hazen (*Hydraulic Tables*, 1905). La forma de arriba es la versión habitual en unidades de EE. UU. de los manuales de fontanería y protección contra incendios.

Para obtener la pérdida en un tramo, multiplica por la longitud:

**pérdida en psi = psi por 100 ft × longitud en ft / 100**

Esto vale solo para tubo recto. Los accesorios, las válvulas y los contadores añaden una pérdida que esta fórmula no incluye.

## Velocidad

La velocidad importa tanto como la fricción. El agua rápida causa ruido y erosión, así que casi todo dimensionado parte de un límite de velocidad.

**velocidad en fps = 0,4085 × Q / d²**

Q va en GPM y d es el diámetro interior en pulgadas.

## Valores C

Valores de diseño, más bajos que los mejores casos de tubo nuevo:

| Material | C |
|---|---|
| Cobre (tipos K, L, M) | 130 |
| PEX, PE-RT, CPVC, PEX-AL-PEX | 150 |

## Usa el diámetro interior

El tamaño nominal es solo un nombre. El tubo de cobre se nombra por su diámetro nominal, y el diámetro interior real cambia con el tipo de pared. Estos son los diámetros interiores de esta página, de ASTM B88 (cobre tipo L) y ASTM F876 (PEX, SDR 9):

| Tamaño nominal | Cobre L DI (in) | Cobre L DI (mm) | PEX SDR 9 DI (in) | PEX SDR 9 DI (mm) |
|---|---|---|---|---|
| 1/2" | 0,545 | 13,8 | 0,475 | 12,1 |
| 3/4" | 0,785 | 19,9 | 0,671 | 17,0 |
| 1" | 1,025 | 26,0 | 0,862 | 21,9 |
| 1-1/4" | 1,265 | 32,1 | 1,054 | 26,8 |
| 1-1/2" | 1,505 | 38,2 | 1,244 | 31,6 |
| 2" | 1,985 | 50,4 | 1,629 | 41,4 |

Como la fricción depende de d elevado a 4,87, un cambio pequeño en el diámetro interior tiene un efecto grande. Una línea de PEX suele ser un tamaño mayor que el cobre para el mismo caudal.

## Ejemplo

Un ramal sirve 10 unidades de fixture de suministro de agua (WSFU) con cisternas. Con la curva de Hunter ([WSFU a GPM](../wsfu-to-gpm-conversion-chart/)), 10 WSFU son 14,6 GPM (55,3 l/min). La tubería es de cobre tipo L (C = 130) y el límite de velocidad en agua fría es 8 fps (2,44 m/s). El tramo mide 60 ft (18,3 m).

Paso 1: comprueba cada tamaño. La velocidad es 0,4085 × 14,6 / d², es decir, 5,964 / d²:

| Tamaño | DI (in) | Velocidad (fps) | Fricción (psi/100 ft) | ¿Dentro de 8 fps? |
|---|---|---|---|---|
| 1/2" | 0,545 | 20,1 | 152 | No |
| 3/4" | 0,785 | 9,68 | 25,6 | No |
| 1" | 1,025 | 5,68 | 6,99 | Sí |

Paso 2: elige el tamaño más pequeño dentro del límite. Es 1".

Paso 3: calcula a mano la pérdida por fricción de 1".

1. 14,6^1,852 = 143,3
2. 130^1,852 = 8.223
3. 1,025^4,8704 = 1,128
4. psi por 100 ft = 100 × 4,52 × 143,3 / (8.223 × 1,128) = 64.785 / 9.274 = 6,99

Paso 4: pasa a 60 ft. 6,99 × 60 / 100 = 4,19 psi (0,29 bar) de pérdida en el tramo recto.

El mismo caudal en cobre de 3/4" perdería 25,6 psi por 100 ft y circularía a casi 10 fps (2,95 m/s).

## Calculadora de pérdida por fricción

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/hazen-williams-friction-loss-formula/

La calculadora usa las fórmulas y los diámetros interiores de arriba. Los resultados son valores calculados y pueden diferir un poco de las tablas impresas.

## Qué no cubre esta página (dimensionar con IPC y UPC)

- Accesorios y válvulas. Suma su pérdida aparte.
- Cambio de altura y presión de red.
- Agua que no sea agua potable normal a temperaturas habituales.

Consulta el código adoptado y a la autoridad local para las reglas de dimensionado y los tamaños mínimos. Por ejemplo, el IPC (edición 2024) trata el dimensionado de tuberías de agua en la sección 604.3 y el Apéndice E, y el UPC (edición 2024) en la sección 610.1 y el Apéndice A. En España rige el CTE DB HS 4 para el suministro de agua. La app calcula con IPC y UPC.

## Dimensionar tuberías de agua en obra

Para el GPM máximo por tamaño, consulta la [tabla de cobre y PEX](../copper-and-pex-pipe-size-chart-gpm/). La app Offline Plumbing Pipe Sizing para Android hace este cálculo para todos los tamaños de 1/2" a 4" a la vez. Introduce WSFU o GPM, elige un material y muestra en una tabla el diámetro recomendado, la velocidad y los psi por 100 ft. Con la longitud de un tramo añade la pérdida total en tubo recto. Funciona sin conexión y cita la sección del IPC o del UPC de la edición que elijas (2024 o 2021). Está en inglés y calcula en unidades de EE. UU. Cobre L y PEX están listos desde el primer inicio.

## Fuentes

- Williams, G. S. y Hazen, A., *Hydraulic Tables*, 1905.
- ASTM B88, Standard Specification for Seamless Copper Water Tube (diámetros interiores, tipo L).
- ASTM F876, Standard Specification for Crosslinked Polyethylene (PEX) Tubing (diámetros interiores SDR 9).
- International Plumbing Code (ICC), edición 2024, sección 604.3 y Apéndice E.
- Uniform Plumbing Code (IAPMO), edición 2024, sección 610.1 y Apéndice A.
