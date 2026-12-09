# Recordatorio persistente: intervalos y fórmula de escalada

> Cómo un recordatorio persistente acorta el intervalo entre avisos: tabla de 5 a 60 minutos, fórmula, ejemplo y calculadora.

- Web: https://apps.schimpf.es/persistent-reminder-pro/es/escalating-reminder-gap-chart/
- App: Recordatorio Persistente App, https://apps.schimpf.es/persistent-reminder-pro/es/index.md
Un recordatorio que sube de nivel se repite hasta que respondes. Cuanto más esperas, más cortos son los intervalos y más fuerte suena el aviso. Esta página muestra los pasos exactos de la app, una tabla para intervalos habituales y una calculadora para comprobar tu intervalo antes de guardar.

## Los tres modos de escalada

Cada recordatorio tiene un intervalo, el tiempo entre dos avisos. El modo de escalada decide cómo cambia ese tiempo mientras no respondes.

- **Constante**: el intervalo no cambia y todos los avisos suenan con fuerza normal.
- **Suave**: empieza con avisos suaves, acorta el intervalo dos veces y termina fuerte.
- **Fuerte**: llega a intervalos cortos y al aviso fuerte tras pocas repeticiones.

Hecho, Posponer y Detener paran la repetición en todos los modos. Un recordatorio terminado no vuelve a sonar.

## La fórmula

La app toma tu intervalo como intervalo base y calcula dos más cortos a partir de él:

- Intervalo medio: base dividida entre 2
- Intervalo de un quinto: base dividida entre 5
- Ningún intervalo baja de 60 segundos, así que un intervalo corto se queda en 60 segundos.

El paso depende de cuántos avisos se han mostrado ya en la ocurrencia actual.

| Avisos ya mostrados | Constante | Suave | Fuerte |
|---|---|---|---|
| 0 | base, normal | base, suave | base, normal |
| 1 | base, normal | base, suave | medio, normal |
| 2 | base, normal | base, suave | medio, normal |
| 3 | base, normal | medio, normal | quinto, fuerte |
| 4 a 5 | base, normal | medio, normal | quinto, fuerte |
| 6 o más | base, normal | quinto, fuerte | quinto, fuerte |

## Ejemplo: intervalo de 10 minutos

Programas un recordatorio para tomar una pastilla con un intervalo de 10 minutos.

- Intervalo base: 10 minutos (600 segundos)
- Intervalo medio: 5 minutos (300 segundos)
- Intervalo de un quinto: 2 minutos (120 segundos)

Con Suave, los tres primeros avisos llegan cada 10 minutos y son suaves. Los avisos 4 a 6 llegan cada 5 minutos con fuerza normal. A partir del séptimo aviso, el intervalo es de 2 minutos y el aviso es fuerte. El paso fuerte empieza 45 minutos después del primer aviso (3 x 10 + 3 x 5).

Con Fuerte, el primer intervalo es de 10 minutos, los dos siguientes de 5 minutos, y desde el cuarto aviso el intervalo es de 2 minutos y fuerte. El paso fuerte empieza 20 minutos después del primer aviso (10 + 5 + 5).

## Tabla para intervalos habituales

El tiempo hasta el paso más fuerte se cuenta desde el primer aviso.

| Intervalo | Intervalo medio | Intervalo de un quinto | Fuerte tras (Suave) | Fuerte tras (Fuerte) |
|---|---|---|---|---|
| 5 min | 2,5 min | 1 min | 22,5 min | 10 min |
| 10 min | 5 min | 2 min | 45 min | 20 min |
| 15 min | 7,5 min | 3 min | 67,5 min | 30 min |
| 30 min | 15 min | 6 min | 135 min | 60 min |
| 60 min | 30 min | 12 min | 270 min | 120 min |

La escalera Suave con 10 minutos queda así, en minutos entre avisos: 10, 10, 10 (suave), 5, 5, 5 (normal), luego 2 (fuerte).

## Calculadora

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/es/escalating-reminder-gap-chart/

## Elegir un modo

- Usa Constante para una tarea en la que basta el mismo aviso cada pocos minutos, como regar las plantas.
- Usa Suave para rutinas que sueles hacer por tu cuenta, así los primeros avisos suenan bajos.
- Usa Fuerte para tareas con hora límite, como una factura que vence hoy o una llamada de seguimiento.

## Horas de silencio

Las horas de silencio vienen ajustadas de 22:00 a 07:00 y pueden cruzar la medianoche. Un aviso que cae dentro de la ventana espera hasta que termina. Un recordatorio concreto puede saltarse las horas de silencio si lo marcas.

## Configurarlo en la app

1. Abre un recordatorio y ajusta el intervalo.
2. Elige Constante, Suave o Fuerte. El editor dibuja los pasos en un gráfico antes de guardar.
3. Guarda. La repetición empieza a la hora del recordatorio y sigue hasta que pulsas Hecho, Posponer o Detener.

También puedes escribir el intervalo en una frase. Consulta las [frases para crear un recordatorio insistente](../nag-reminder-quick-add-phrases/). Si los avisos llegan tarde en tu móvil, lee [por qué un recordatorio no suena a tiempo en Android](../persistent-reminder-not-going-off-android/).
