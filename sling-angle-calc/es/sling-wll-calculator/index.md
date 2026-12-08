# Capacidad de carga de eslingas: WLL según el enganche

> Cómo hallar la capacidad de carga de una eslinga con enganche vertical, lazo corredizo y canasta. Valores de cable, cadena y eslingas textiles.

- Web: https://apps.schimpf.es/sling-angle-calc/es/sling-wll-calculator/
- App: Slingr: Calculadora Eslingas, https://apps.schimpf.es/sling-angle-calc/es/index.md
La capacidad de carga de trabajo (WLL, Working Load Limit) es la fuerza máxima que una eslinga puede soportar en uso normal. Una calculadora de WLL toma el valor vertical de una tabla y lo ajusta al enganche con un factor de reducción. Esta página muestra cómo, con valores de las tablas de la app Sling Angle Calc.

## Cómo se obtiene la capacidad de carga

1. Elige el tipo y el tamaño de eslinga: cable de acero, cadena grado 80, cadena grado 100, eslinga textil o eslinga redonda.
2. Elige la norma: ASME B30.9 o EN 13414. Las tablas difieren en las unidades y en algunos valores.
3. Lee la WLL vertical de ese tamaño.
4. Multiplica por el factor del enganche: vertical, lazo corredizo o canasta.
5. Compara la tensión de cada ramal con ese límite.

En la app, el límite de un ramal es su WLL vertical por el factor del enganche de la misma tabla.

## Factores del enganche

| Enganche | Factor en la mayoría de las tablas |
|---|---|
| Vertical | 1,0 |
| Lazo corredizo | 0,8 |
| Canasta | 2,0 |

El cable de acero según ASME es la excepción. La tabla de cable de acero de ASME B30.9 da un valor propio de lazo corredizo y de canasta para cada tamaño, y la app usa esos valores directamente. Una eslinga de 1/2 in tiene 2,5 toneladas US en vertical, 1,9 toneladas en lazo corredizo y 5,1 toneladas en canasta. Ese valor de lazo corredizo es el 76 % del vertical.

Los valores de canasta de las tablas suponen ramales verticales. Una canasta con ramales inclinados necesita la comprobación de ángulo de la [tabla de tensión por ángulo de eslinga](../sling-angle-chart/).

## Valores de ejemplo

### EN 13414, cable de acero (6x19 / 6x36 alma textil, grado 1770)

| Diámetro | WLL vertical | Lazo corredizo | Canasta |
|---|---|---|---|
| 8 mm | 0,70 t | 0,56 t | 1,40 t |
| 12 mm | 1,55 t | 1,24 t | 3,10 t |
| 16 mm | 2,75 t | 2,20 t | 5,50 t |
| 20 mm | 4,30 t | 3,44 t | 8,60 t |

### ASME B30.9, cadena de aleación

Las tablas de ASME van en lb (1 lb = 0,4536 kg).

| Tamaño | Grado 80 vertical | Grado 100 vertical |
|---|---|---|
| 3/8 in | 7100 lb | 8800 lb |
| 1/2 in | 12 000 lb | 15 000 lb |
| 5/8 in | 18 100 lb | 22 600 lb |
| 3/4 in | 28 300 lb | 35 300 lb |

En 1/2 in, una cadena de grado 80 en lazo corredizo es el 80 % de 12 000 lb, es decir, 9600 lb (4354 kg). El mismo tamaño en grado 100 tiene 15 000 lb, o 6804 kg en vertical.

### Eslingas textiles y redondas con código de colores (EN 1492)

| Color | WLL vertical |
|---|---|
| Violeta | 1 t |
| Verde | 2 t |
| Amarillo | 3 t |
| Gris | 4 t |
| Rojo | 5 t |
| Marrón | 6 t |
| Azul | 8 t |
| Naranja | 10 t |

La app lista los mismos colores para eslingas textiles y redondas EN. Las eslingas redondas ASME usan su propia lista de colores, del púrpura con 2600 lb al negro con 53 000 lb.

## Ejemplo resuelto: ¿pasa?

Una carga de 3000 kg en una eslinga de cadena de 4 ramales, grado 80, a 60 grados. La tensión por ramal es 3000 / (3 x sen 60) = 1155 kg, porque una eslinga de 4 ramales cuenta como 3.

| Cadena (EN) | Límite vertical | Tensión % | Límite en lazo corredizo | Tensión % |
|---|---|---|---|---|
| 7 mm | 1,50 t | 77 % | 1,20 t | 96 % |
| 8 mm | 2,00 t | 58 % | 1,60 t | 72 % |

La cadena de 7 mm pasa en enganche vertical con holgura y pasa en lazo corredizo con un 4 % de margen. Un poco más de carga o un ángulo más plano la deja por encima.

## Por qué el valor de la tabla es solo el principio

- La WLL de la etiqueta de la eslinga manda siempre sobre el valor de la tabla. La etiqueta refleja la eslinga exacta, sus terminales y su construcción.
- Una eslinga dañada, una eslinga sobre una arista viva o una con un diámetro de curvatura pequeño necesita un límite menor que el de la tabla.
- Las tablas de la app cubren los tipos de eslinga indicados arriba. Los grilletes y otros accesorios no están incluidos.

## Fuentes

- ASME B30.9, Slings (American Society of Mechanical Engineers).
- EN 13414-1, eslingas de cable de acero. Seguridad. Eslingas para usos generales de elevación.
- EN 818-4, cadenas de eslabón corto para elevación. Seguridad. Eslingas de cadena. Grado 8.
- EN 1492-1 (eslingas planas de cinta tejida) y EN 1492-2 (eslingas redondas), eslingas textiles. Seguridad.
- PAS 1061, para eslingas de cadena de grado 10.
- NACM, para las tablas de eslingas de cadena de aleación.

Los valores mostrados son los que lleva la app. Compruébalos con la etiqueta de tu eslinga y con tu edición vigente de la norma antes de izar.

## Úsalo en la app

Sling Angle Calc guarda estas tablas sin conexión. Elige la norma y el enganche, escoge el tamaño de la lista y cada ramal se comprueba contra el límite. La [guía de la calculadora de tensión de eslinga](../sling-tension-calculator/) explica la parte de la tensión.
