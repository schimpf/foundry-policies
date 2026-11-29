# Tempo medio de una sesión de práctica, cómo calcularlo

> Calcula el tempo medio ponderado de una sesión en tu metrónomo con registro de práctica, con fórmula, ejemplos y errores frecuentes.

- Web: https://apps.schimpf.es/metronome-and-practice-log/es/average-bpm-practice-session/
- App: Metrónomo y diario de práctica, https://apps.schimpf.es/metronome-and-practice-log/es/index.md
Si cambias el tempo del metrónomo mientras practicas, te sirve un solo número para toda la sesión: el tempo medio en BPM. La media simple de los tempos que usaste da un resultado equivocado, así que usa una media ponderada por tiempo. Esta página muestra la fórmula y cómo un metrónomo con registro de práctica la guarda por ti.

## La fórmula

**BPM medio = (BPM1 x tiempo1 + BPM2 x tiempo2 + ...) / (tiempo1 + tiempo2 + ...)**

Cada tempo cuenta en proporción al tiempo que te quedaste en él. Usa la misma unidad de tiempo en todas las partes. Valen minutos o segundos.

Esta es la fórmula de Metrónomo y diario de práctica. Mientras tocas, la app suma el tempo multiplicado por el tiempo transcurrido y, al pausar, lo divide entre el tiempo total.

## Ejemplo resuelto

Practicas una pieza durante 20 minutos:

1. 10 minutos a 80 BPM.
2. 5 minutos a 100 BPM.
3. 5 minutos a 120 BPM.

Paso a paso:

1. Multiplica cada tempo por su tiempo: 80 x 10 = 800, 100 x 5 = 500, 120 x 5 = 600.
2. Suma los resultados: 800 + 500 + 600 = 1900.
3. Suma los tiempos: 10 + 5 + 5 = 20 minutos.
4. Divide: 1900 / 20 = 95 BPM.

```
80 BPM  |##########  10 min
100 BPM |#####        5 min
120 BPM |#####        5 min
Media: 95 BPM
```

La media simple de 80, 100 y 120 es 100. Es demasiado alta, porque pasaste la mitad de la sesión en el tempo más lento.

## BPM medio y último BPM son distintos

Una sesión tiene dos números de tempo que conviene guardar:

- El último BPM es el tempo en el que paraste. En el ejemplo es 120.
- El BPM medio es la cifra ponderada por tiempo. En el ejemplo es 95.

El último BPM te dice dónde terminaste. El BPM medio te dice el tempo de toda la sesión. Si calientas despacio y acabas rápido, el último BPM parece alto mientras la media se queda más baja. Metrónomo y diario de práctica guarda los dos valores de cada sesión.

## Un segundo ejemplo con segundos

Tocas 45 segundos a 60 BPM y luego 15 segundos a 90 BPM.

1. 60 x 45 = 2700.
2. 90 x 15 = 1350.
3. Total: 4050, dividido entre 60 segundos = 67,5 BPM.

## Errores frecuentes

- Hacer la media de los tempos sin pesos. Pondera siempre por tiempo.
- Contar las pausas. El tiempo con el metrónomo parado no entra en el cálculo. La app empieza una sesión al pulsar play y la termina al pausar, así que solo cuenta el tiempo sonando.
- Mezclar unidades. No uses minutos en una parte y segundos en otra.
- Esperar que un cambio de tempo al final pese mucho. Un cambio cerca del final apenas mueve la media, y eso es correcto.

## Seguir tu progreso con un diario de práctica

Una sesión dice poco. Lleva un diario de práctica de la misma pieza durante varias semanas y mira cómo sube la media:

| Semana | BPM medio |
|---|---|
| 1 | 72 |
| 2 | 80 |
| 3 | 88 |
| 4 | 96 |

Unos 8 BPM más por semana son una tendencia clara. Si el número se estanca, mantén el tempo unos días más antes de subir.

## Qué guarda el metrónomo con registro de práctica

- Una sesión empieza al pulsar play y termina al pausar.
- Las sesiones de menos de 30 segundos se ignoran, para que una prueba rápida de tempo no ensucie el registro.
- Cada sesión guarda su pieza (o "General"), el compás, el último tempo y el tempo medio ponderado por tiempo.
- Puedes editar o borrar cualquier sesión, con deshacer.
- Cada día con al menos un minuto de práctica cuenta para tu racha de práctica diaria. En las estadísticas ves el tiempo semanal junto al de la semana anterior.
- La evolución del tempo por pieza y la vista de 12 semanas forman parte de la compra Pro. El gráfico de 7 días funciona sin ella.

Todos los datos se quedan en tu dispositivo. La app no tiene permiso de internet ni cuenta.

## Pruébalo en la app

Metrónomo y diario de práctica es una app de Android con metrónomo, tap tempo y registro de práctica. Anota tu práctica sola, así que no tienes que hacer estas cuentas a mano.

Para pasar un tempo a tiempo entre clics, mira [BPM a milisegundos](../bpm-to-milliseconds-calculator/). Para los nombres de los movimientos, mira la [tabla de tempos y BPM](../tempo-markings-bpm-chart/).
