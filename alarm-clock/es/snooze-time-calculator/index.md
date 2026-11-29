# Calculadora de posponer alarma para dormilones

> Calcula cuánto cuesta posponer la alarma y cuándo suena la última vez. Calculadora, ejemplo y una misión para despertar que frena a los dormilones.

- Web: https://apps.schimpf.es/alarm-clock/es/snooze-time-calculator/
- App: Alarma para dormilones, https://apps.schimpf.es/alarm-clock/es/index.md
Cada vez que pospones la alarma, te levantas más tarde. Esta página muestra la fórmula, un ejemplo resuelto y una calculadora pequeña para que veas cuánto te cuesta el hábito de posponer. También explica cómo una alarma para dormilones puede limitar las veces que pospones.

## La fórmula

El tiempo extra que pierdes sigue esta fórmula:

**Retraso total = intervalo de posposición × número de posposiciones**

La última alarma suena a esta hora:

**Última alarma = hora de la alarma + retraso total**

Algunos detalles sobre cómo funciona en la práctica:

- El intervalo se cuenta desde el momento en que pulsas Snooze.
- Si dejas sonar la alarma un rato antes de pulsar, el retraso real es algo mayor que el de la fórmula.
- La fórmula da el retraso mínimo. Es exacta cuando pulsas Snooze enseguida.

## Calculadora

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/es/snooze-time-calculator/

## Ejemplo resuelto

Pones una alarma a las 6:30 con un intervalo de 5 minutos y pulsas Snooze 3 veces.

1. Retraso total = 5 min × 3 = 15 min.
2. Última alarma = 6:30 + 15 min = 6:45.
3. Te levantas a las 6:45 como pronto.

La misma alarma con un intervalo de 10 minutos y 4 posposiciones:

1. Retraso total = 10 min × 4 = 40 min.
2. Última alarma = 6:30 + 40 min = 7:10.

Este es el retraso con algunos ajustes habituales:

| Intervalo | Posposiciones | Retraso total |
| --- | --- | --- |
| 5 min | 1 | 5 min |
| 5 min | 3 | 15 min |
| 9 min | 3 | 27 min |
| 10 min | 4 | 40 min |
| 15 min | 5 | 75 min |
| 30 min | 10 | 300 min (5 h) |

## Lee el resultado como un presupuesto

Si tienes que estar fuera de la cama a las 7:00 y piensas posponer, calcula hacia atrás:

1. Elige tu intervalo y las posposiciones que esperas hacer.
2. Multiplícalos para obtener el retraso total.
3. Resta ese retraso a las 7:00 para obtener la hora de la alarma.

Con un intervalo de 5 minutos y 3 posposiciones, el retraso es de 15 minutos, así que la alarma suena a las 6:45. La última vez cae a las 7:00. Añade un pequeño margen para el tiempo entre una alarma y otra, porque no pulsarás Snooze en el segundo exacto en que empieza a sonar.

## Fija un límite con el que puedas vivir

Posponer sin límite no tiene tope, y el retraso total tampoco. Un límite permite saber el coste de antemano. Cuando se alcanza, la alarma deja de ofrecer Snooze y tienes que levantarte.

## Ajustes de posposición en Alarm Clock

Alarm Clock te deja fijar los dos números en cada alarma:

- **Intervalo:** de 1 a 30 minutos. Por defecto son 5 minutos.
- **Máximo de posposiciones:** de 0 a 10, o sin límite. Por defecto son 3.
- **0 posposiciones** desactiva posponer en esa alarma.
- Un chip en la pantalla de la alarma muestra cuántas veces has pospuesto.
- Snooze está siempre disponible en la pantalla de la alarma hasta que llegas a tu límite.
- Cuando una misión para despertar ha empezado, ya no se puede posponer. Primero terminas la misión.

Con los valores por defecto, el peor caso son 5 × 3 = 15 minutos de sueño extra, igual que en el primer ejemplo de arriba.

## Alarma para dormilones: combina posponer con una misión

Si posponer es el hábito que quieres romper, pon el máximo en un número pequeño y añade una misión para despertar. Alarm Clock ofrece cuatro: problemas de matemáticas (resuélvelos para apagar la alarma), agitar el móvil, escanear un código QR o de barras y caminar un número de pasos. Mira [problemas de matemáticas para la alarma](../math-alarm-problems-examples/). La misión no se puede saltar. Si fallas tres veces, la app ofrece un problema de matemáticas más fácil para que nunca te quedes atascado.

Alarm Clock suena en el minuto exacto con la API de reloj despertador del sistema, usa el volumen de alarma y por eso suena también en silencio, y no tiene permiso de internet. Es de código abierto bajo la GNU GPL v3 o posterior. Fija el intervalo y el límite de posposiciones en el editor de alarmas.
