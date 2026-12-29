# Calculadora de roscas G76 para torno CNC

> Profundidad de rosca, diámetro de núcleo, pasadas, medida con 3 alambres y valores G76 para roscas métricas y UN, con un ejemplo M20x2,5.

- Web: https://werkalio.com/cnc-lathe-calculator/es/g76-threading-calculator/
- App: Calculadora Torno CNC, https://werkalio.com/cnc-lathe-calculator/es/index.md
Antes de escribir un ciclo G76 necesitas cuatro números de la rosca: el diámetro final en X, la profundidad de rosca, la primera pasada y el paso. Esta página explica cómo obtenerlos para roscas métricas ISO y unificadas (UN) de 60°.

## Calculadora de roscas

Introduce los valores en milímetros. En una rosca UN, el paso es 25,4 dividido entre los hilos por pulgada, y el diámetro nominal es la medida en pulgadas por 25,4.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/es/g76-threading-calculator/

## Fórmulas

P es el paso y D el diámetro nominal. El perfil básico de 60° está definido en **ISO 68-1**, y **ASME B1.1** define la rosca unificada. La profundidad exterior y el diámetro de núcleo siguen el perfil de diseño de **DIN 13**. Aquí se usan los mismos factores para roscas métricas y UN.

| Valor | Fórmula |
|---|---|
| Altura del triángulo fundamental H | 0,866025 × P |
| Profundidad de rosca exterior (radio) | 0,61343 × P |
| Profundidad de rosca interior (radio) | 0,54127 × P |
| Diámetro de flancos d2 | D − 0,64952 × P |
| Diámetro de núcleo exterior d3 | D − 1,22687 × P |
| Diámetro menor interior (agujero) D1 | D − 1,08253 × P |
| Diámetro óptimo de alambre w | 0,57735 × P |
| Medida sobre 3 alambres M | d2 + 3 × w − 0,86603 × P |

Son medidas nominales. No incluyen clases de tolerancia como 6g o 6H, así que toma los límites de tu pieza de la norma o del plano.

## Pasadas de roscado

La herramienta de roscar toca más flanco en cada pasada. Si todas las pasadas tuvieran la misma profundidad, la carga aumentaría sin parar. Lo habitual es una **sección de viruta constante**: la profundidad total tras la pasada n es

total(n) = profundidad de desbaste × √(n ÷ N)

N es el número de pasadas de desbaste, y la profundidad de desbaste es la profundidad de rosca menos la demasía de acabado. Ninguna pasada de desbaste es menor que la profundidad mínima que indiques. Después vienen la pasada de acabado y las pasadas en vacío.

## Ejemplo resuelto: rosca exterior M20x2,5

Seis pasadas de desbaste, profundidad mínima 0,1 mm, demasía de acabado 0,05 mm, una pasada en vacío, longitud de rosca 30 mm.

- Profundidad de rosca: 1,534 mm
- Diámetro de núcleo (X final): 16,933 mm
- Diámetro de flancos: 18,376 mm
- Alambre óptimo: 1,443 mm
- Medida sobre 3 alambres: 20,541 mm

| Pasada | Corte (radio) | X (diámetro) |
|---|---|---|
| 1 | 0,606 | 18,789 |
| 2 | 0,251 | 18,287 |
| 3 | 0,193 | 17,902 |
| 4 | 0,162 | 17,577 |
| 5 | 0,143 | 17,291 |
| 6 | 0,129 | 17,033 |
| Acabado | 0,050 | 16,933 |
| En vacío | 0,000 | 16,933 |

## G76 en Fanuc (dos líneas)

En un programa métrico, el ejemplo queda así:

- G76 P010060 Q100 R0.05
- G76 X16.933 Z-30.0 P1534 Q606 F2.5

En la primera línea, P010060 contiene tres pares de cifras: 01 pasada en vacío, 00 chaflán de salida y un ángulo de herramienta de 60°. Q100 es la profundidad mínima de 0,1 mm en micras, y R0.05 es la demasía de acabado.

En la segunda línea, X es el diámetro final, Z el final de la rosca, P la profundidad de rosca (1,534 mm en micras, radio), Q la primera pasada (0,606 mm) y F el paso. En modo pulgadas, las palabras P y Q van en unidades de 0,0001 pulgadas.

## G76 en Haas (una línea)

- G76 X16.933 Z-30.0 K1.534 D0.606 F2.5 A60 P1

K es la profundidad de rosca y D la primera pasada, ambas escritas con punto decimal. A es el ángulo de la herramienta. La pasada de acabado se define en los ajustes del control, no en esta línea.

El significado de los parámetros cambia según el control y la versión de software, así que compruébalo en el **manual de operador del torno Fanuc o Haas** de tu máquina. Un control Siemens no usa este formato de G76. En él puedes programar las pasadas de la tabla como movimientos G33 sueltos.

## Antes de cortar

- Inicia el ciclo libre de la rosca en X y con suficiente distancia en Z para que el eje alcance el paso. El ejemplo anterior puede empezar en X22 Z5.
- Rosca con velocidad de giro fija (G97), no con velocidad de corte constante.
- Ejecuta primero el programa por encima de la pieza o en gráficos.
- Comprueba la rosca terminada con un calibre o con alambres.

## En la app

La app CNC Lathe Calculator para Android hace esto para medidas ISO de M3 a M64, medidas UN de #10 a 1-1/2 pulgadas o tus propias dimensiones, en rosca exterior e interior. Muestra la tabla de pasadas mientras escribes. Con la compra Pro escribe el programa G76 para Fanuc y Haas, o las pasadas G33 para Siemens.

Relacionado: [calculadora de conicidad para torno](../lathe-taper-calculator/) y [compensación de radio de punta](../nose-radius-compensation/).
