# Calculadora de hiperfocal y distancia hiperfocal

> Calcula la distancia hiperfocal según tu sensor, distancia focal y apertura. Fórmula, ejemplos resueltos, tabla hiperfocal y calculadora.

- Web: https://werkalio.com/lens-field-of-view-calc/es/hyperfocal-distance-calculator/
- App: Lens FoV: Profundidad de campo, https://werkalio.com/lens-field-of-view-calc/es/index.md
La distancia hiperfocal es la distancia de enfoque con la que todo, desde la mitad de esa distancia hasta el infinito, se ve aceptablemente nítido. Los fotógrafos de paisaje la usan para enfocar una vez y mantener nítidos una roca en primer plano y el horizonte.

## La fórmula

**H = f² ÷ (N × c) + f**

- f es la distancia focal en milímetros.
- N es el número f (8 para f/8).
- c es el círculo de confusión en milímetros, la mancha borrosa más grande que aún parece un punto.

Si enfocas a H, el límite lejano es el infinito. El límite cercano es H ÷ 2. Todo de H ÷ 2 al infinito cuenta como nítido.

Algunas fuentes usan H = f² ÷ (N × c) sin el + f final. La diferencia es la propia distancia focal, que es pequeña frente a H (50 mm sobre una distancia de casi 11 m). Lens FoV Calc la incluye.

## Calculadora

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/es/hyperfocal-distance-calculator/

## El círculo de confusión decide el resultado

No existe un único círculo de confusión correcto. Depende del tamaño del sensor, del tamaño de la copia o la pantalla y de lo cerca que se mire. Una regla común es la diagonal del sensor dividida entre 1500, y es el valor por defecto en Lens FoV Calc.

| Sensor | Diagonal | Círculo de confusión (diagonal ÷ 1500) |
|---|---|---|
| Formato completo | 43,27 mm | 0,0288 mm |
| APS-C (Nikon, Sony, Fujifilm) | 28,2 mm | 0,0188 mm |
| Micro Cuatro Tercios | 21,6 mm | 0,0144 mm |
| Tipo 1 pulgada | 15,9 mm | 0,0106 mm |

Un sensor más pequeño tiene un círculo de confusión menor, así que la misma distancia focal y apertura dan una distancia hiperfocal mayor. Si imprimes en grande o revisas las imágenes al 100 por ciento, usa un valor menor y la distancia hiperfocal crece. Puedes introducir tu propio valor en la app.

## Ejemplo resuelto

Un objetivo de 35 mm a f/8 en una cámara de formato completo:

H = 35² ÷ (8 × 0,0288) + 35 = 1225 ÷ 0,2304 + 35 = 5351,8 mm, es decir, 5,35 m.

Enfoca a 5,35 m. Todo desde unos 2,68 m hasta el infinito es aceptablemente nítido.

El mismo objetivo y apertura en una cámara APS-C (c = 0,0188 mm) da H = 8,18 m. El sensor más pequeño necesita un punto de enfoque más lejano con los mismos ajustes.

## Tabla hiperfocal para formato completo

Círculo de confusión 0,0288 mm.

| Distancia focal | f/8 | f/11 |
|---|---|---|
| 24 mm | 2,52 m | 1,84 m |
| 35 mm | 5,35 m | 3,90 m |
| 50 mm | 10,90 m | 7,94 m |

La distancia crece con el cuadrado de la distancia focal. Pasar de 24 mm a 50 mm (algo más del doble) la multiplica por más de cuatro. Cerrar un paso el diafragma (de f/8 a f/11) la reduce un 27 por ciento aproximadamente.

## Uso sobre el terreno

1. Elige el ángulo más amplio que convenga a la escena. Una distancia focal más corta da una distancia hiperfocal más cercana.
2. Elige una apertura. Ir mucho más allá de f/11 en un sensor pequeño empieza a suavizar la imagen por difracción, así que la profundidad de campo extra cuesta nitidez.
3. Calcula H y enfoca ahí. Muchos objetivos no tienen escala de distancias, así que estima la distancia en pasos o usa la indicación de distancia de enfoque de la cámara.
4. Comprueba el límite cercano. Si tu primer plano está más cerca que H ÷ 2, cierra más el diafragma, usa una distancia focal más corta o enfoca algo más cerca y acepta un horizonte más suave.

Enfocar algo más allá de H no aporta nada, porque el límite lejano ya es el infinito y el límite cercano se aleja.

## Distancia hiperfocal en Lens FoV Calc

Lens FoV Calc es una app de Android que calcula H para cualquier sensor, distancia focal y apertura. Los controles se quedan dentro del rango focal real y la apertura máxima del objetivo que elijas en la base de datos de 63 sensores y 286 objetivos. El resultado muestra la distancia hiperfocal junto con los límites cercano y lejano y el [campo de visión](../lens-field-of-view/), en metros o pies.

Con Pro, la app exporta una tabla hiperfocal de un objetivo en CSV o texto, para llevar las cifras sin abrir la app. El widget de la pantalla de inicio muestra la distancia hiperfocal y el campo de visión de tu kit favorito. Los cálculos funcionan sin conexión, y tus objetivos y kits se quedan en el dispositivo. Para ver cómo cambia la nitidez a otras distancias, lee la guía de la [calculadora de profundidad de campo](../depth-of-field-calculator/).
