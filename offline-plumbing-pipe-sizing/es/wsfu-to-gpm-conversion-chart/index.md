# WSFU a GPM: curva de Hunter y dimensionar tuberías

> Tabla de WSFU a GPM para dimensionar tuberías de agua: valores de la curva de Hunter con cisterna y fluxómetro, y un ejemplo resuelto a mano.

- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/wsfu-to-gpm-conversion-chart/
- App: Dimensionar tuberías agua, https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/index.md
Las unidades de fixture de suministro de agua (WSFU) indican cuánta carga pone un aparato sobre una tubería de agua. Para dimensionar tuberías de agua por unidades de fixture necesitas el caudal en galones por minuto (GPM). La curva de Hunter une ambos datos. Esta página muestra una tabla de WSFU a GPM, explica las dos curvas y resuelve un ejemplo a mano.

Equivalencias: 1 GPM = 3,785 l/min, 1 fps = 0,3048 m/s.

## Qué es la curva de Hunter

No todos los aparatos funcionan a la vez. Roy B. Hunter usó la probabilidad para estimar el caudal punta que un grupo de aparatos consume de verdad. Su trabajo, *Methods of Estimating Loads in Plumbing Systems* (National Bureau of Standards, Building Materials and Structures Report BMS 65, 1940), es de dominio público y sigue siendo la base de las tablas de demanda de los códigos de plomería de EE. UU.

Hay dos curvas:

- Cisterna (flush tank), para instalaciones con inodoros de cisterna. Da un caudal punta menor.
- Fluxómetro (flush valve), para instalaciones con inodoros de fluxómetro. Da un caudal punta mayor, porque un fluxómetro toma mucha agua muy rápido.

Elige la curva según el tipo de inodoro. Un trabajo con fluxómetros usa la curva de fluxómetro para todo el tramo.

## Tabla de WSFU a GPM

Puntos seleccionados de las curvas. Los valores intermedios se obtienen por interpolación lineal.

| WSFU totales | Cisterna (GPM) | Fluxómetro (GPM) |
|---|---|---|
| 5 | 9,4 (35,6 l/min) | 15,0 (56,8 l/min) |
| 10 | 14,6 (55,3 l/min) | 27,0 (102,2 l/min) |
| 20 | 19,6 (74,2 l/min) | 35,0 (132,5 l/min) |
| 30 | 23,3 (88,2 l/min) | 42,0 (159,0 l/min) |
| 40 | 26,3 (99,5 l/min) | 46,0 (174,1 l/min) |
| 50 | 29,1 (110,1 l/min) | 50,0 (189,3 l/min) |
| 100 | 43,5 (164,6 l/min) | 67,5 (255,5 l/min) |
| 200 | 65,0 (246,0 l/min) | 90,0 (340,7 l/min) |
| 300 | 85,0 (321,7 l/min) | 108,0 (408,8 l/min) |
| 500 | 124,0 (469,3 l/min) | 143,0 (541,3 l/min) |
| 1.000 | 208,0 (787,3 l/min) | 208,0 (787,3 l/min) |

Notas sobre los rangos:

- La curva de cisterna va de 1 a 5.000 WSFU. Con 1 WSFU son 3,0 GPM y con 2 WSFU, 5,0 GPM.
- La curva de fluxómetro va de 5 a 5.000 WSFU.
- Las dos curvas coinciden desde 1.000 WSFU. Las instalaciones grandes tienen tantos aparatos que el tipo de inodoro ya no cambia el caudal punta.

## Cómo convertir

1. Suma los WSFU de todos los aparatos que sirve la tubería, con los valores del código que te aplique.
2. Elige la curva de cisterna o la de fluxómetro.
3. Busca los dos puntos de la tabla a cada lado de tu total.
4. Interpola entre ellos.

La interpolación es:

**GPM = GPM₁ + (WSFU − WSFU₁) / (WSFU₂ − WSFU₁) × (GPM₂ − GPM₁)**

## Ejemplo

Un grupo de baños con cisternas suma 22 WSFU.

1. Los puntos de la tabla a cada lado son 20 WSFU (19,6 GPM) y 25 WSFU (21,5 GPM).
2. La posición entre ellos es (22 − 20) / (25 − 20) = 0,4.
3. GPM = 19,6 + 0,4 × (21,5 − 19,6) = 19,6 + 0,76 = 20,36, que se redondea a 20,4 GPM (77,2 l/min).

Los mismos 22 WSFU con fluxómetros:

1. Puntos: 20 WSFU (35,0 GPM) y 25 WSFU (38,0 GPM).
2. GPM = 35,0 + 0,4 × (38,0 − 35,0) = 36,2 GPM (137,0 l/min).

La instalación con fluxómetros necesita casi 16 GPM (60 l/min) más para las mismas unidades de fixture.

## De GPM a dimensionar tuberías de agua

El caudal solo no da un diámetro. Después comparas la velocidad de cada diámetro con un límite y miras la pérdida por fricción. Consulta la [fórmula de Hazen-Williams para la pérdida por fricción](../hazen-williams-friction-loss-formula/) y la [tabla de cobre y PEX](../copper-and-pex-pipe-size-chart-gpm/) para el GPM máximo por tamaño.

Por ejemplo, 20,4 GPM en cobre tipo L (diámetro interior de 1,025 in para 1", es decir 26,0 mm) dan una velocidad de 0,4085 × 20,4 / 1,025² = 7,9 fps (2,41 m/s). Eso queda dentro de un límite de 8 fps (2,44 m/s) en agua fría, así que 1" sirve. Con 36,2 GPM el mismo tubo circularía a 14,1 fps (4,30 m/s) y necesitarías 1-1/2" (6,5 fps, 1,98 m/s).

## Límites del método y del IPC y el UPC

- La curva de Hunter da una estimación del caudal punta para mezclas habituales de aparatos. Las cargas continuas, como el riego o el agua de proceso, se suman aparte.
- Los aparatos modernos de bajo consumo suelen gastar menos de lo que predice la curva. Los códigos siguen usando la curva, así que sigue el código vigente.
- Tu código vigente decide qué valores de aparatos y qué edición se aplican. El IPC (edición 2024) trata la demanda en el Apéndice E, sección E103.3. El UPC (edición 2024) la trata en el Apéndice A, sección A 103.0.
- Las tablas impresas del código pueden diferir un poco de los valores de la curva calculados así.
- En España el CTE DB HS 4 dimensiona el suministro de agua con caudales instantáneos por aparato, no con WSFU.

## Calculadora de WSFU y dimensionar tuberías de agua en la app

La app Offline Plumbing Pipe Sizing para Android funciona como calculadora de WSFU y hace la conversión por ti. Introduce el total de WSFU, elige una vez cisterna o fluxómetro y la app lo convierte a GPM con la curva de Hunter. Después muestra el diámetro recomendado, la velocidad y la pérdida por fricción en psi por 100 ft de todos los tamaños de 1/2" a 4". Funciona sin conexión y muestra la sección del IPC o del UPC de la edición que elijas. La app está en inglés y calcula en unidades de EE. UU.

## Fuentes

- Hunter, R. B., *Methods of Estimating Loads in Plumbing Systems*, National Bureau of Standards, Building Materials and Structures Report BMS 65, 1940.
- International Plumbing Code (ICC), edición 2024, Apéndice E.
- Uniform Plumbing Code (IAPMO), edición 2024, Apéndice A.
