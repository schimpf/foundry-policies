# Calculadora de profundidad de campo: límites

> Calcula el límite cercano, el límite lejano y la profundidad de campo según sensor, distancia focal, apertura y distancia. Fórmulas y ejemplos.

- Web: https://werkalio.com/lens-field-of-view-calc/es/depth-of-field-calculator/
- App: Lens FoV: Profundidad de campo, https://werkalio.com/lens-field-of-view-calc/es/index.md
La profundidad de campo es el rango de distancias que se ve aceptablemente nítido en una foto. Una cámara enfoca a una sola distancia, y la nitidez cae poco a poco a ambos lados. La profundidad de campo es la zona donde esa caída se mantiene por debajo de un límite elegido, el círculo de confusión.

## Cuatro factores la determinan

- **Apertura.** Un número f mayor (f/11 en lugar de f/2,8) da más profundidad de campo.
- **Distancia focal.** Un objetivo más largo da menos, a la misma distancia al sujeto.
- **Distancia al sujeto.** Enfocar más cerca da menos.
- **Tamaño del sensor.** Con la misma distancia focal, apertura y distancia, un sensor más pequeño tiene un círculo de confusión menor y da menos profundidad de campo. Encuadrar la misma escena desde el mismo sitio con un objetivo más corto en ese sensor da más.

## Las fórmulas

Primero la distancia hiperfocal H = f² ÷ (N × c) + f, con f la distancia focal, N el número f y c el círculo de confusión, con todas las longitudes en milímetros. Para una distancia al sujeto s:

- **Límite cercano = s × (H − f) ÷ (H + s − 2f)**
- **Límite lejano = s × (H − f) ÷ (H − s)**
- **Profundidad de campo = límite lejano − límite cercano**

Cuando s es igual o mayor que H, el límite lejano es el infinito y la profundidad de campo no tiene fin. La calculadora y la app lo muestran como infinito.

## Calculadora

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/es/depth-of-field-calculator/

## Ejemplo 1: un objetivo de retrato a máxima apertura

85 mm a f/1,8, sujeto a 2 m, formato completo (c = 0,0288 mm).

H = 85² ÷ (1,8 × 0,0288) + 85 = 139,5 m.

- Límite cercano: 1,97 m
- Límite lejano: 2,03 m
- Profundidad de campo: unos 5,5 cm

Si enfocas al ojo, la punta de la nariz ya queda fuera de la zona nítida. Por eso los fotógrafos de retrato cierran a f/2,8 o f/4 en las fotos de grupo.

## Ejemplo 2: un objetivo normal a distancia media

50 mm a f/2,8, sujeto a 3 m, formato completo.

H = 31,05 m.

- Límite cercano: 2,74 m
- Límite lejano: 3,32 m
- Profundidad de campo: 0,58 m

Aquí 26 cm de la zona quedan delante del punto de enfoque y 32 cm detrás. Cerca de la cámara el reparto es casi igual, y a más distancia más zona cae detrás del sujeto. En la distancia hiperfocal, el límite cercano es la mitad de la distancia de enfoque.

## Qué círculo de confusión usar

El cálculo necesita un valor para c. Lens FoV Calc usa por defecto la diagonal del sensor dividida entre 1500:

| Sensor | Círculo de confusión |
|---|---|
| Formato completo | 0,0288 mm |
| APS-C (Nikon, Sony, Fujifilm) | 0,0188 mm |
| Micro Cuatro Tercios | 0,0144 mm |
| Tipo 1 pulgada | 0,0106 mm |

El resultado describe una visualización normal, y la nitidez se desvanece poco a poco en los límites. Si recortas mucho o miras al 100 por ciento en un sensor de alta resolución, usa una c menor y la profundidad de campo se reduce. Las cifras también suponen que el objetivo es nítido a la apertura elegida. Más allá de f/11 en sensores pequeños, la difracción suaviza toda la imagen, sea cual sea la profundidad de campo.

## Reglas prácticas

1. En paisaje, enfoca a la [distancia hiperfocal](../hyperfocal-distance-calculator/) si quieres nitidez desde la mitad de esa distancia hasta el infinito.
2. En retrato, elige la apertura según la profundidad que necesitas a la distancia del sujeto, y compara los límites cercano y lejano con la cara o el grupo.
3. En macro y primeros planos, la profundidad de campo son unos milímetros con aperturas grandes. Calcula antes de disparar.
4. En vídeo, no puedes reenfocar después, así que comprueba la zona calculada antes de la toma.

## Profundidad de campo en Lens FoV Calc

Lens FoV Calc es una app de Android que calcula el límite cercano, el límite lejano y la profundidad de campo a partir de tu sensor, objetivo, distancia focal, apertura y distancia al sujeto. Los valores cambian al mover los controles deslizantes, y los límites aparecen en una escala de distancia junto al diagrama del [campo de visión](../lens-field-of-view/). La base de datos de objetivos tiene 286 objetivos y 63 sensores, con el rango focal real y la apertura máxima de cada objetivo. Puedes cambiar entre metros y pies, fijar tu propio círculo de confusión y compartir el resultado como texto.

Con Pro, la app compara dos configuraciones lado a lado, por ejemplo un 35 mm a f/4 y un 50 mm a f/5,6, y guarda kits con el equipo que llevas. La app funciona sin conexión.
