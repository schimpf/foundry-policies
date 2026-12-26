# Próximo mantenimiento: ¿antes por horas o por fecha?

> Indica el intervalo en días y en horas o km y mira qué límite llega primero, en qué fecha y si la máquina ya tiene el mantenimiento vencido.

- Web: https://werkalio.com/equipment-maintenance-manager/es/next-service-due-calculator/
- App: Mantenimiento de Maquinaria, https://werkalio.com/equipment-maintenance-manager/es/index.md
## Cómo se calcula la respuesta

Un intervalo como «cada 100 horas o 180 días» tiene dos límites, y el mantenimiento vence con el primero que alcances.

- Fecha de vencimiento = fecha del último mantenimiento + intervalo en días
- Contador de vencimiento = contador total en el último mantenimiento + intervalo por contador
- Falta en el contador = contador de vencimiento − contador total actual
- Fecha prevista por contador = hoy + (falta en el contador ÷ media diaria, redondeando hacia arriba)

El mantenimiento está vencido cuando ha pasado la fecha de vencimiento o cuando lo que falta en el contador es cero o menos. El mismo día del vencimiento, vence hoy y todavía no está vencido.

## Ejemplo resuelto

Hoy es 1 de abril de 2027. El último mantenimiento de un cortacésped fue el 2 de noviembre de 2026, a las 400 horas. El intervalo es de 100 horas o 180 días, el contador marca ahora 470 y el cortacésped trabaja de media 1,5 horas al día.

1. Fecha de vencimiento: 2 de noviembre de 2026 + 180 días = 1 de mayo de 2027, dentro de 30 días.
2. Contador de vencimiento: 400 + 100 = 500 horas.
3. Falta en el contador: 500 − 470 = 30 horas.
4. Días hasta llegar: 30 ÷ 1,5 = 20, así que hacia el 21 de abril de 2027.

Las horas llegan primero, 10 días antes del límite por fecha. Con un aviso 7 días antes, el cortacésped sigue al día.

## Las tres formas de recibir el aviso

| Ajuste | La tarea aparece como «vence pronto» cuando |
|---|---|
| Con un tiempo fijo de antelación | la fecha de vencimiento está dentro de tus días, o lo que falta en el contador está dentro de tus horas o km |
| Según cuánto se usa | la fecha prevista por contador está dentro de tus días (una tarea con solo límite de fecha usa la fecha) |
| Lo que llegue antes | se cumple cualquiera de las anteriores |

## Lo que la calculadora no incluye

Comprueba una tarea cada vez y toma tu media tal como la escribes. Usa el intervalo de tu manual o del fabricante. El resultado no garantiza la seguridad ni el cumplimiento normativo.

La app Mantenimiento de Maquinaria guarda las tareas de cada máquina, calcula la media con las lecturas de los últimos 60 días y muestra qué máquinas están vencidas, vencen pronto o están al día. Un mantenimiento anotado fija la nueva fecha de partida y el nuevo contador. Las tareas que se repiten después de cada mantenimiento necesitan la suscripción Pro.

An interactive calculator is on the web page: https://werkalio.com/equipment-maintenance-manager/es/next-service-due-calculator/
