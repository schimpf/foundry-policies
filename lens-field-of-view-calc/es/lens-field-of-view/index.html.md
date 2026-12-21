# Campo de visión del objetivo según la distancia focal

> Cómo calcular el campo de visión horizontal, vertical y diagonal de un objetivo según el sensor y la distancia focal, con calculadora y tabla.

- Web: https://werkalio.com/lens-field-of-view-calc/es/lens-field-of-view/
- App: Lens FoV: Profundidad de campo, https://werkalio.com/lens-field-of-view-calc/es/index.md
El campo de visión de un objetivo es el ángulo de la escena que llega al sensor. Depende solo de dos cifras: la distancia focal del objetivo y el tamaño del sensor. La apertura y la distancia de enfoque no lo cambian (salvo el pequeño focus breathing de algunos objetivos).

## La fórmula

Para un lado del sensor, el ángulo es:

**FOV = 2 × arctan(lado ÷ (2 × distancia focal))**

Usa el ancho del sensor para el ángulo horizontal, el alto para el vertical y la diagonal para el diagonal. La diagonal es la raíz cuadrada de ancho² + alto². Los fabricantes indican el ángulo diagonal, así que un objetivo "50 mm, 46,8°" da la cifra diagonal en formato completo.

## Calculadora

An interactive calculator is on the web page: https://werkalio.com/lens-field-of-view-calc/es/lens-field-of-view/

## Ejemplo: 50 mm en formato completo

Un sensor de formato completo mide 36 × 24 mm, con una diagonal de 43,27 mm.

- Horizontal: 2 × arctan(36 ÷ 100) = 39,6°
- Vertical: 2 × arctan(24 ÷ 100) = 27,0°
- Diagonal: 2 × arctan(43,27 ÷ 100) = 46,8°

Pon el mismo objetivo de 50 mm en un sensor APS-C (23,5 × 15,6 mm) y el ángulo horizontal baja a 26,4°. El objetivo no cambió. El sensor ve una parte menor del círculo de imagen.

## Campo de visión en formato completo según la distancia focal

| Distancia focal | Horizontal | Vertical | Diagonal |
|---|---|---|---|
| 24 mm | 73,7° | 53,1° | 84,0° |
| 35 mm | 54,4° | 37,9° | 63,4° |
| 50 mm | 39,6° | 27,0° | 46,8° |
| 85 mm | 23,9° | 16,1° | 28,6° |
| 135 mm | 15,2° | 10,2° | 18,2° |

El ángulo se reduce más despacio a medida que crece la distancia focal. Pasar de 24 mm a 50 mm recorta el ángulo horizontal unos 34°. Pasar de 85 mm a 135 mm lo recorta unos 9°.

## Factor de recorte

El factor de recorte compara un sensor con el formato completo por la diagonal:

**factor de recorte = 43,27 mm ÷ diagonal del sensor**

| Sensor | Tamaño | Factor de recorte |
|---|---|---|
| Formato completo | 36 × 24 mm | 1,0 |
| APS-C (Nikon, Sony, Fujifilm) | 23,5 × 15,6 mm | 1,53 |
| Micro Cuatro Tercios | 17,3 × 13,0 mm | 2,0 |
| Tipo 1 pulgada | 13,2 × 8,8 mm | 2,73 |

Multiplica la distancia focal por el factor de recorte para obtener la distancia focal en formato completo con el mismo ángulo de visión. Un objetivo de 50 mm en APS-C (1,53) encuadra como uno de 76,5 mm en formato completo. Un 25 mm en Micro Cuatro Tercios encuadra como un 50 mm en formato completo. La equivalencia cubre solo el ángulo. La profundidad de campo y la captación de luz siguen la apertura real y el área real del sensor.

## Errores comunes

- Usar la distancia focal impresa en el objetivo sin el tamaño del sensor. El mismo objetivo da un ángulo distinto en cada sensor.
- Confundir los ángulos horizontal y diagonal al comparar especificaciones. Comprueba cuál indica la ficha técnica.
- Mirar un zoom solo en sus extremos. El ángulo a 70 mm y a 200 mm en un 70-200 mm se diferencia por un factor de casi tres.
- Usar las dimensiones del sensor en píxeles. La fórmula necesita el tamaño físico en milímetros.

## Compruébalo sobre el terreno con Lens FoV Calc

Lens FoV Calc es una app de Android que hace este cálculo para una base de datos de 63 sensores y 286 objetivos de Sony, Canon, Nikon, Fujifilm, Panasonic, OM System, Leica, Pentax, DJI y otros. Eliges un sensor y un objetivo, mueves el control de distancia focal dentro del rango real de ese objetivo y lees el ángulo horizontal, vertical y diagonal con un diagrama. El factor de recorte se muestra para el sensor elegido. Si falta un objetivo o un sensor, puedes añadir uno propio con su distancia focal y tamaño de sensor.

La app funciona sin conexión y guarda todo en el dispositivo. Los resultados se pueden compartir como texto. También puedes leer las mismas cifras en el widget de la pantalla de inicio para tu kit favorito, y usar la misma pantalla para la profundidad de campo y la [distancia hiperfocal](../hyperfocal-distance-calculator/). Para los límites de enfoque, consulta la guía de la [calculadora de profundidad de campo](../depth-of-field-calculator/).
