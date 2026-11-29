# Calcular tiempo estándar: fórmula y ejemplo

> Calcular tiempo estándar con la toma de tiempos con cronómetro, la valoración y el suplemento PF&D: fórmula, ejemplo con números y calculadora.

- Web: https://apps.schimpf.es/time-study-stopwatch/es/standard-time-formula-example/
- App: Cronómetro Estudio de Tiempos, https://apps.schimpf.es/time-study-stopwatch/es/index.md
El tiempo estándar es el tiempo que necesita un operario formado para una tarea a ritmo normal, más el tiempo de descanso y de demoras inevitables. Es el número que hay detrás de los estándares de mano de obra, el equilibrado de líneas y los planes de capacidad en la medición del trabajo. Esta página da la fórmula, un ejemplo con números reales y una calculadora de tiempo estándar que puedes usar al momento. Para reunir antes las lecturas, consulta [cómo hacer un estudio de tiempos con cronómetro](../how-to-do-a-time-study/).

## La fórmula del tiempo estándar

El tiempo estándar se obtiene en dos pasos.

1. Tiempo normal = tiempo observado × valoración ÷ 100
2. Tiempo estándar = tiempo normal × (1 + suplemento ÷ 100)

Donde:

- El tiempo observado es lo que marca el cronómetro para un elemento.
- La valoración es tu juicio sobre el ritmo del operario. 100 % es un ritmo normal. Más del 100 % es más rápido que lo normal, menos del 100 % es más lento.
- El suplemento es el tiempo extra por necesidades personales, fatiga y demoras (PF&D), como porcentaje del tiempo normal.

El método sigue los textos clásicos de medición del trabajo, por ejemplo Niebel y Freivalds, *Methods, Standards, and Work Design* (McGraw-Hill, 12.ª edición, 2009), y la Oficina Internacional del Trabajo, *Introduction to Work Study* (4.ª edición, 1992).

### Reglas usadas en la app y en esta página

- El tiempo normal se calcula por elemento. Cada observación se multiplica por su valoración y después se hace la media de los resultados.
- Los tiempos normales de todos los elementos se suman para obtener el tiempo normal del ciclo.
- El suplemento es un recargo sobre el tiempo normal. Un suplemento del 15 % multiplica el tiempo normal por 1,15.
- Se acepta un suplemento del 0 al 100 %.
- Se acepta una valoración del 50 al 200 %.

Algunas fuentes definen el suplemento como una parte de todo el tiempo de trabajo. En esa versión, tiempo estándar = tiempo normal ÷ (1 − suplemento ÷ 100), que da resultados distintos. La fórmula de esta página es la versión de recargo.

## Ejemplo resuelto

Un operario de embalaje se cronometra en una tarea con dos elementos, durante tres ciclos. Cada observación tiene una valoración.

| Elemento | Ciclo | Observado (s) | Valoración (%) | Observado × valoración (s) |
|---|---|---|---|---|
| 1. Coger el artículo | 1 | 20 | 110 | 22,00 |
| 1. Coger el artículo | 2 | 22 | 100 | 22,00 |
| 1. Coger el artículo | 3 | 18 | 120 | 21,60 |
| 2. Embalar y cerrar | 1 | 40 | 90 | 36,00 |
| 2. Embalar y cerrar | 2 | 44 | 100 | 44,00 |
| 2. Embalar y cerrar | 3 | 42 | 95 | 39,90 |

### Paso 1: tiempo normal por elemento

- Elemento 1: (22,00 + 22,00 + 21,60) ÷ 3 = 21,87 s
- Elemento 2: (36,00 + 44,00 + 39,90) ÷ 3 = 39,97 s

### Paso 2: tiempo normal del ciclo

- 21,87 + 39,97 = 61,83 s

Para comparar, la media observada sin valorar: 20 s + 42 s = 62 s. La valoración movió el resultado solo un poco porque los valores altos y bajos se compensan en parte. Con un operario que trabaja siempre rápido o siempre lento, la diferencia es mayor.

### Paso 3: aplicar el suplemento

Con un suplemento del 15 %:

- 61,83 × 1,15 = 71,11 s

El tiempo estándar de un ciclo de embalaje es de unos 71,1 segundos. Con ese estándar, un operario hace unos 50 ciclos por hora (3600 ÷ 71,11 = 50,6).

## Calculadora de tiempo estándar

An interactive calculator is on the web page: https://apps.schimpf.es/time-study-stopwatch/es/standard-time-formula-example/

## Errores frecuentes con la valoración y el suplemento

- Valorar a la persona. Valora la velocidad y el esfuerzo del trabajo que ves, y valora cada observación mientras la miras.
- Omitir la valoración. Sin ella obtienes la media de cómo trabajó este operario ese día, que todavía no es un estándar.
- Mezclar métodos de suplemento. Comprueba si tu empresa define el suplemento sobre el tiempo normal o sobre toda la jornada antes de comparar cifras.
- Pocos ciclos. Tres ciclos bastan para una demostración. Para un estándar real, usa más ciclos y mira la dispersión. Una desviación estándar grande indica que el método o los elementos todavía no son estables.
- Cronometrar ciclos incompletos. Cuenta solo los ciclos en los que se midió cada elemento, para que el total del ciclo no quede por debajo de lo real.

## App de estudio de tiempos con tiempo estándar: Cronómetro Estudio de Tiempos

Cronómetro Estudio de Tiempos aplica esta misma fórmula en la pantalla de resultados. Defines los elementos de trabajo una vez, tocas el botón de vuelta grande cada vez que termina un elemento y ajustas una valoración por observación. Introduce el suplemento en la pantalla de configuración del estudio y la app muestra el tiempo normal del ciclo y el tiempo estándar por ciclo.

La media, el mínimo, el máximo y la desviación estándar por elemento vienen con la app. La valoración (del 50 al 200 %), el suplemento y el tiempo estándar forman parte de Time Study Pro, una compra única en Google Play. Tus datos se quedan en el dispositivo, y la exportación CSV lleva las cifras a una hoja de cálculo.
