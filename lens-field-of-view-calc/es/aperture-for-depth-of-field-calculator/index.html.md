# Calculadora de apertura para profundidad de campo

> Calcula la apertura y la distancia de enfoque que mantienen nítido todo entre un límite cercano y uno lejano, según tu sensor y tu distancia focal.

- Web: https://werkalio.com/lens-field-of-view-calc/es/aperture-for-depth-of-field-calculator/
- App: Lens FoV: Profundidad de campo, https://werkalio.com/lens-field-of-view-calc/es/index.md
El cálculo habitual de la profundidad de campo parte de una apertura y una distancia de enfoque y devuelve los límites cercano y lejano. Esta calculadora lo hace al revés. Introduces la distancia más cercana y la más lejana que deben verse nítidas, y te da la distancia de enfoque y el número f.

## Cómo se obtiene el resultado

Con límite cercano Dn y límite lejano Df, la distancia de enfoque s es la media armónica de ambos: 1/s = (1/Dn + 1/Df) ÷ 2. Al enfocar ahí, los límites cercano y lejano quedan exactamente en las distancias que elegiste. Si el límite lejano es el infinito, s es el doble del límite cercano.

La distancia hiperfocal H sale de H − f = 2 × (s − f) ÷ (s × (1/Dn − 1/Df)), y el número f de N = f² ÷ ((H − f) × c). Aquí f es la distancia focal y c el círculo de confusión, con todas las longitudes en milímetros. La calculadora usa la diagonal del sensor dividida entre 1500 para c, el mismo valor por defecto que la app. Como la profundidad de campo solo crece con el número f, la página sugiere el valor de tercio de paso más pequeño que sea igual o mayor que el resultado exacto.

## Ejemplo resuelto

Un objetivo de 35 mm en formato completo (c = 0,0288 mm). Todo de 2 m a 6 m debe estar nítido.

- Distancia de enfoque: 2 ÷ (1/2 + 1/6) = 3 m
- Número f exacto: f/7,2
- Paso sugerido: f/8

Comprobación a f/8: H = 5,34 m, y al enfocar a 3 m la zona nítida va de 1,92 m a 6,80 m. Eso cubre los 2 m a 6 m que pedías.

## Cuando ninguna apertura basta

Las aperturas pequeñas pierden nitidez por difracción, y la fórmula no lo tiene en cuenta. La página indica que un resultado no es alcanzable cuando necesita un paso por encima de f/64. En la práctica, resultados más allá de f/16 en formato completo o f/11 en Micro Cuatro Tercios ya cuestan algo de detalle. Una distancia focal más corta o un rango más estrecho da un número f menor.

## Qué deja fuera la calculadora

Usa un solo tamaño de sensor y el círculo de confusión por defecto. Lens FoV Calc te deja fijar tu propio círculo de confusión, elegir entre 286 objetivos con su apertura máxima real y leer límite cercano, límite lejano y profundidad de campo de cualquier configuración. Con Pro, la app exporta una tabla hiperfocal por apertura en CSV o texto.

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/es/aperture-for-depth-of-field-calculator/
