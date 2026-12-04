# Carga por eje del remolque: calculadora de remolque

> Calcula la carga por eje de un remolque de barco con el peso total y el peso en la lanza, y compárala con la carga máxima del eje.

- Web: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/es/trailer-axle-load-calculator/
- App: Peso en la lanza: Remolque, https://apps.schimpf.es/offline-boat-trailer-tongue-weight/es/index.md
## Cómo se obtiene la respuesta

La bola soporta el peso en la lanza. Los ejes soportan todo lo demás. La calculadora toma el peso total del remolque, resta el peso en la lanza y divide el resto entre el número de ejes.

- Carga por eje = (peso total del remolque - peso en la lanza) / número de ejes
- Porcentaje del límite = carga por eje / límite de un eje

El resultado es Correcto por debajo del 90 por ciento del límite, Aviso desde el 90 por ciento hasta el 100 por ciento y Fallo por encima. La app usa los mismos umbrales. La banda de aviso del 90 por ciento es el margen propio de la app y no una norma legal.

Introduce el límite de un eje, tal como figura en la placa del remolque. Si la placa solo muestra una cifra combinada, divídela entre el número de ejes.

## Ejemplo

Un remolque de dos ejes con casco, motor, combustible y equipo pesa 1710 kg. El peso en la lanza es de 136 kg (8,0 por ciento). Cada eje tiene un límite de 1000 kg.

| Paso | Valor |
| --- | --- |
| Peso sobre los ejes | 1710 - 136 = 1574 kg |
| Carga por eje | 1574 / 2 = 787 kg |
| Porcentaje del límite | 787 / 1000 = 78,7 por ciento |

El resultado es Correcto, con 213 kg de margen en cada eje. Si añades 250 kg de lastre de agua sobre los ejes, cada eje soporta 125 kg más y llega al 91,2 por ciento, que es un Aviso.

## Lo que la calculadora no incluye

- Supone que los ejes reparten la carga por igual. En un remolque de dos ejes con ballestas desiguales o un chasis inclinado, un eje puede cargar más.
- No comprueba la carga de los neumáticos. Compara también la carga por eje con el valor del flanco del neumático.
- No comprueba la masa máxima del remolque, el límite de la bola, la capacidad de remolque del vehículo ni la carga del eje trasero del vehículo.
- No estima el peso en la lanza. Sin un valor medido, la app lo calcula con el peso y la posición del casco, el motor, el combustible, el agua y el equipo.

La app para Android hace todas estas comprobaciones para un conjunto guardado, muestra el remolque vacío y el cargado lado a lado y funciona sin conexión en la rampa. Esta página es una ayuda de planificación y no sustituye a una báscula certificada.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-boat-trailer-tongue-weight/es/trailer-axle-load-calculator/
