# Carga del eje trasero del coche con remolque (GAWR)

> Calcula la carga del eje trasero al remolcar un barco: suma peso en la lanza, voladizo de la bola y carga, y compara con el GAWR trasero.

- Web: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/es/tow-vehicle-rear-axle-load-calculator/
- App: Peso en la lanza: Remolque, https://apps.schimpf.es/offline-boat-trailer-tongue-weight/es/index.md
## Cómo se obtiene la respuesta

El peso en la lanza no solo suma su propio peso al eje trasero. La bola está detrás del eje, así que el peso en la lanza actúa como una palanca alrededor del eje delantero. La parte delantera del vehículo se aligera y el eje trasero soporta más que el peso en la lanza por sí solo.

- Factor de palanca = (distancia entre ejes + voladizo de la bola) / distancia entre ejes
- Carga del eje trasero = peso sobre el eje trasero del vehículo vacío + peso en la lanza x factor de palanca + la mitad de los pasajeros y la carga

La app cuenta la mitad de los pasajeros y la carga sobre el eje trasero. Es una suposición y resulta alta si la mayor parte de la carga va en los asientos delanteros.

El GAWR trasero (carga máxima del eje trasero) figura en la ficha técnica o en la placa del fabricante del vehículo. El resultado es Correcto por debajo del 90 por ciento de ese valor, Aviso del 90 al 100 por ciento y Fallo por encima del 100 por ciento. La banda de aviso del 90 por ciento es el margen propio de la app.

## Ejemplo

Una pickup tiene 300 cm entre ejes, la bola está 110 cm detrás del eje trasero y el eje trasero vacío pesa 1250 kg. Dos adultos y su equipaje suman 180 kg. El peso en la lanza es de 136 kg. El GAWR trasero es de 1650 kg.

| Paso | Valor |
| --- | --- |
| Factor de palanca | (300 + 110) / 300 = 1,367 |
| Peso en la lanza sobre el eje trasero | 136 x 1,367 = 185,9 kg |
| Mitad de la carga | 90 kg |
| Carga del eje trasero | 1250 + 185,9 + 90 = 1525,9 kg |
| Porcentaje del GAWR | 1525,9 / 1650 = 92,5 por ciento |

El resultado es Aviso. Por la palanca, el peso en la lanza añade unos 50 kg más que su propio peso.

## Lo que la calculadora no incluye

- Necesitas el peso sobre el eje trasero del vehículo vacío. Una báscula certificada lo da. Los manuales rara vez lo traen.
- No comprueba el límite de la bola, la carga útil, la masa máxima del vehículo, la masa máxima del conjunto ni la capacidad de remolque.
- No comprueba el eje delantero ni la carga de los neumáticos.
- Los enganches de distribución de carga mueven peso entre los ejes, y la app no los calcula.

La app para Android comprueba el GAWR trasero junto con todos los demás límites de cada conjunto guardado. Si falta un dato, muestra la comprobación del eje trasero como no comprobada en lugar de darla por buena. Funciona sin conexión en la rampa. Esta página es una ayuda de planificación y no sustituye a una báscula certificada.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/es/tow-vehicle-rear-axle-load-calculator/
