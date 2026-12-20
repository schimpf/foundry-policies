# Cubicaje de palet: pies cúbicos, densidad y pies lineales

> Calcula el cubicaje de un palet en pies cúbicos o metros cúbicos, la densidad de carga y los pies lineales y plazas de palé para presupuestos LTL.

- Web: https://werkalio.com/pallet-freight-estimator/es/pallet-cube-calculator/
- App: Calculadora de palés, https://werkalio.com/pallet-freight-estimator/es/index.md
## Qué es el cubicaje de un palet

El cubicaje es el volumen que ocupa un palet, medido como una caja alrededor de toda la carga: largo del palet por ancho por la altura del punto más alto. Los transportistas LTL usan el cubicaje para calcular la densidad de carga, y la densidad fija la clase de flete. Un palet ligero, alto y ancho tiene una densidad baja y un número de clase alto.

## La fórmula

Cubicaje en pies cúbicos = largo (in) x ancho (in) x alto (in) / 1728.

Un pie cúbico tiene 1728 pulgadas cúbicas (12 x 12 x 12). En métrico, un pie cúbico son 0,0283168 metros cúbicos, así que un palet de 60 pies cúbicos son 1,70 metros cúbicos.

Densidad en libras por pie cúbico = peso total en libras / cubicaje en pies cúbicos. Una libra por pie cúbico son 16,02 kilogramos por metro cúbico. La tabla de clases está en libras por pie cúbico, consulta la [calculadora de clase de flete](../freight-class-calculator/).

Si calculas en metros: largo x ancho x alto en metros da directamente metros cúbicos. Un europalé de 120 x 80 cm y 165 cm de alto tiene 1,2 x 0,8 x 1,65 = 1,584 m³, unos 55,9 pies cúbicos.

## Cómo se obtiene la altura

La altura decide la mayor parte del cubicaje. La app la calcula así:

1. Para cada SKU del palet comprueba cuántas cajas caben en una capa. Prueba la caja en las dos orientaciones sobre la base del palet y se queda con el mejor ajuste, con al menos una caja por capa.
2. Divide el número de cajas entre las cajas por capa, redondea hacia arriba a capas completas y multiplica por la altura de la caja.
3. Toma la pila de SKU más alta y suma 6 in (15,2 cm) de base del palet.
4. Si tú introduces una altura de pila y es mayor que la altura calculada, la app usa tu número. Nunca usa un valor menor que la altura calculada.

Ejemplo: un palet de 48 x 40 in (122 x 102 cm) con cajas de 20 x 16 x 12 in (51 x 41 x 30 cm). Giradas con el lado de 16 in a lo largo del borde de 48 in, caben 3 x 2 = 6 cajas por capa. En la otra dirección caben 2 x 2 = 4. Así, 24 cajas forman 4 capas, 48 in de cajas más 6 in de base, una altura de 54 in (137 cm).

Cubicaje = 48 x 40 x 54 / 1728 = 60 pies cúbicos (1,70 m³).

Si envuelves la carga con film y se abomba, mide la altura real e introdúcela como altura de pila.

## Pies lineales y plazas de palé

Algunos transportistas presupuestan según el espacio de suelo que usa un envío en el remolque.

- Pies lineales en la app = largo x ancho / (96 x 12), con el tamaño del palet en pulgadas. El 96 corresponde a un remolque de 96 in (8 ft) de ancho. Para un palet de 48 x 40 in son 1920 / 1152 = 1,7 pies lineales (0,51 m). Los pies lineales no equivalen a los metros de carga (LDM), y la app no calcula LDM.
- Las plazas de palé son 0,5 cuando todos los SKU del palet están marcados como apilables y la altura total es de 48 in (122 cm) o menos. En otro caso el palet cuenta como 1 plaza.

Son números de planificación. Las reglas de tu transportista sobre apilado, doble apilado y cargos mínimos deciden la cifra facturada, así que confírmalas cuando pidas un presupuesto.

## Errores de cubicaje que cambian la clase

- Medir las cajas y olvidar la base. Una base de 6 in en una carga de 48 in añade un 12,5 por ciento al cubicaje.
- Usar la base de las cajas en lugar de la del palet. El saliente cuenta, porque el transportista mide los puntos más anchos.
- Mezclar pulgadas con centímetros. Convierte primero, o usa una app que guarda una unidad y convierte en el borde.
- Redondear demasiado pronto. Conserva los decimales hasta tener la densidad.

La densidad del ejemplo es 760 lb / 60 pies cúbicos = 12,67 pcf, que es clase 85. Con una quinta capa son 30 cajas en total, la altura pasa a 66 in (168 cm) y el cubicaje es 48 x 40 x 66 / 1728 = 73,3 pies cúbicos (2,08 m³). El peso es 940 lb (426 kg) y la densidad 12,82 pcf, que sigue siendo clase 85. El cubicaje y el peso cambian con cada capa, así que recalcula todo el palet cada vez. La parte del peso está en la [calculadora de peso de palé](../pallet-weight-calculator/).

## Calcúlalo en la app

Pallet Freight Estimator muestra el cubicaje en pies cúbicos o metros cúbicos, junto con la densidad, el peso total y la clase de flete, mientras cambias el número de cajas. Guardas las medidas de la caja una vez por SKU y eliges el palet entre los modelos. Al primer inicio se crea el modelo Estándar de 48 x 40 in con 72 in de altura máxima, y puedes añadir tus propios tamaños de palet y fijar uno por defecto.

Si la altura apilada supera la altura máxima del modelo, el resultado muestra un aviso. Los resultados se pueden guardar, compartir como texto y mostrar en un widget de la pantalla de inicio. La app funciona sin conexión y sin cuenta.

Los números son estimaciones. El transportista puede volver a medir el palet y cambiar la clase.
