# Horómetro: registro de horas, vuelta a cero y revisiones

> Cómo llevar el control de horas con el horómetro, qué hacer si vuelve a cero o se cambia y cómo estimar el día del próximo mantenimiento.

- Web: https://werkalio.com/equipment-maintenance-manager/es/hour-meter-log/
- App: Mantenimiento de Maquinaria, https://werkalio.com/equipment-maintenance-manager/es/index.md
Un registro de horómetro es una lista de lecturas con fecha de una máquina. Con él sabes cuántas horas faltan para el próximo mantenimiento y, según el uso reciente, qué día llegará más o menos.

## Qué anotar en cada lectura

| Fecha | Marca el contador | Horas totales | Nota |
|---|---|---|---|
| 3 de marzo | 392 | 392 | |
| 17 de marzo | 415 | 415 | |
| 2 de abril | 440 | 440 | Foto del contador |

«Marca el contador» es el número que se ve en la máquina. «Horas totales» es la suma acumulada de la máquina, que es distinta después de una vuelta a cero o de cambiar el contador. Una foto del horómetro resuelve más tarde las dudas sobre un número mal escrito.

Lee el contador siempre en el mismo momento, por ejemplo en cada repostaje o al final de cada semana.

## Horas que faltan para el mantenimiento

Horas que faltan = horas en el último mantenimiento + intervalo − horas totales actuales

Con el último mantenimiento a las 400 h, un intervalo de 50 h y un total actual de 440 h, te quedan 400 + 50 − 440 = 10 horas. Con cero o menos, el mantenimiento está vencido.

## Estima la fecha

Toma dos lecturas de las últimas semanas y calcula el uso medio por día:

Media diaria = (total más reciente − total anterior) ÷ días entre las dos

Días hasta el vencimiento = horas que faltan ÷ media diaria, redondeando hacia arriba

De 392 h el 3 de marzo a 440 h el 2 de abril van 48 horas en 30 días, es decir, 1,6 horas al día. Con 10 horas restantes, 10 ÷ 1,6 = 6,25, así que el mantenimiento vence en unos 7 días. Son días naturales, por lo que los fines de semana ya están en la media. La estimación cambia con la temporada, así que usa solo lecturas recientes.

## Cuando el contador vuelve a cero

Un contador con un número limitado de cifras empieza otra vez en cero. Un contador de cuatro cifras que marcaba 9985 y ahora marca 12 ha pasado de 10.000, así que el total es 10.000 + 12 = 10.012 horas. Sigue sumando 10.000 a todas las lecturas posteriores.

## Cuando se cambia el contador

Suma el último total del contador antiguo a cada lectura del nuevo. Si el antiguo se paró en 3240 y el nuevo marca 5, el total es 3245. Esto supone que el contador nuevo empezó en cero. Si el recambio es un contador usado, apunta el número con el que empieza y réstalo, o el total saldrá demasiado alto.

Sin esa nota, un número más bajo parece un error al escribir, y un mantenimiento que vence a las 3250 h parece estar a miles de horas.

## El registro de horómetro en Mantenimiento de Maquinaria

En esta app para Android escaneas la etiqueta QR de la máquina, tocas «Lectura» y escribes el número, con una foto del contador si quieres una prueba. El valor del contador que anotas con un mantenimiento también se guarda como lectura.

Si un número es más bajo que el anterior, la app pregunta «Ha vuelto a cero» o «Se ha cambiado»:

- Ha vuelto a cero: suma el número más alto que hayas indicado para ese contador. Si ese campo está vacío, usa la siguiente potencia de diez por encima de la última lectura (10.000 después de 9985).
- Se ha cambiado: suma la última lectura del contador antiguo, así que escribe los números del nuevo tal como los marca. Supone que el contador nuevo empezó en cero.

La app solo pregunta cuando el número es más bajo. Un contador de recambio que marca un número más alto que el antiguo se cuenta como uso normal.

Calcula el uso medio diario con las lecturas de los últimos 60 días, a partir de la primera y la última. Necesita dos lecturas de días distintos con uso entre ellas. Una tarea puede marcarse como «vence pronto» un número fijo de días antes (7 por defecto), un número fijo de horas antes o según la fecha prevista.

El contador también puede contar kilómetros, por ejemplo en un remolque. Los planes que se repiten después de cada mantenimiento necesitan la suscripción Pro, que además sube el límite de 3 máquinas a 100.

Para los demás campos que conviene anotar, mira [qué incluye un registro de mantenimiento de maquinaria](../equipment-maintenance-log/).
