# Horómetro a cero o cambiado: calculadora de horas

> Calcula las horas o km totales de una máquina cuando el contador vuelve a cero o se cambia, y cuánto falta para el próximo mantenimiento.

- Web: https://werkalio.com/equipment-maintenance-manager/es/hour-meter-rollover-calculator/
- App: Mantenimiento de Maquinaria, https://werkalio.com/equipment-maintenance-manager/es/index.md
## Cómo se calcula el total

Después de una vuelta a cero o de cambiar el contador, el número que marca y el total acumulado de la máquina ya no coinciden. La calculadora guarda una cantidad añadida y la suma a todas las lecturas posteriores.

- Total acumulado = número que marca el contador ahora + cantidad añadida
- Vuelta a cero: cantidad añadida = sumas anteriores + el número en el que el contador vuelve a empezar
- Cambio: cantidad añadida = sumas anteriores + último número del contador antiguo

Si dejas vacío el número de vuelta a cero, o escribes uno que no supera la última lectura, la calculadora usa la siguiente potencia de diez por encima de esa lectura: 10.000 después de 9940, o 100.000 después de 99.980.

## Ejemplo resuelto

El contador de cuatro cifras de una biotrituradora marcaba 9940 horas. Ahora marca 35. No hubo vueltas a cero anteriores y hay un mantenimiento que vence con un total acumulado de 10.050.

1. Siguiente potencia de diez por encima de 9940: 10.000.
2. Cantidad añadida: 0 + 10.000 = 10.000.
3. Total acumulado: 35 + 10.000 = 10.035 horas.
4. Falta para el mantenimiento: 10.050 − 10.035 = 15 horas.

Si en vez de eso se hubiera cambiado el contador, la cantidad añadida sería 9940 y el total 35 + 9940 = 9975 horas, con 75 horas restantes.

## Comprueba esto antes de fiarte del total

- Se supone que un contador de recambio empezó en cero. Si es usado, resta el número que marcaba el día que se montó.
- Algunos contadores vuelven a empezar en un número que no es potencia de diez. Búscalo en el manual y escríbelo.
- Un número más bajo también puede ser un error al escribir. Vuelve a leer el contador antes de sumar miles de horas.
- Un contador de recambio que ya marca un número más alto que el antiguo parece uso normal. Corrige ese caso a mano.

## Qué hace además la app

La app Mantenimiento de Maquinaria pregunta «Ha vuelto a cero» o «Se ha cambiado» cuando guardas una lectura más baja que la anterior, y después conserva la cantidad añadida para esa máquina, así que solo escribes lo que marca el contador. Puede guardar una foto del contador con la lectura y compara el total acumulado con el intervalo por contador de cada tarea.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/es/hour-meter-rollover-calculator/
