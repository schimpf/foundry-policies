# Vida media semaglutida y tirzepatida: tabla y calculadora

> Vida media de semaglutida, tirzepatida y liraglutida con tabla de eliminación, fórmula y ejemplo. Útil para tu diario GLP-1 y el registro de inyecciones.

- Web: https://apps.schimpf.es/glp1/es/semaglutide-tirzepatide-half-life-chart/
- App: GLP Mate: diario GLP-1, https://apps.schimpf.es/glp1/es/index.md
Esta página da la vida media de tres principios activos GLP-1 habituales, una tabla con lo que queda tras un tiempo dado y la fórmula en que se basa. Incluye una calculadora pequeña.

Es información general y no un consejo médico. No cambies tu dosis ni tu pauta por un número de esta página. Sigue las indicaciones de tu médico y el prospecto de tu medicamento.

## Tabla de vida media

| Principio activo | Marcas de ejemplo | Vida media | Pauta habitual |
|---|---|---|---|
| Semaglutida | Ozempic, Wegovy, Rybelsus | unos 7 días (168 horas) | una vez por semana (inyección) o una vez al día (pastilla Rybelsus) |
| Tirzepatida | Mounjaro, Zepbound | unos 5 días (120 horas) | una vez por semana |
| Liraglutida | Victoza, Saxenda | unas 13 horas | una vez al día |

Fuentes: las fichas técnicas europeas (EMA), apartado 5.2 "Propiedades farmacocinéticas", de Ozempic, Mounjaro y Victoza. Indican una vida media de aproximadamente una semana para la semaglutida, unos 5 días para la tirzepatida y unas 13 horas para la liraglutida. Consulta la edición actual de tu propio prospecto, porque se actualiza.

La vida media es el tiempo que tarda la cantidad de fármaco en el cuerpo en reducirse a la mitad. Tras una vida media, queda la mitad. La vida media real también varía de una persona a otra.

## La fórmula

Con una sola dosis, la cantidad que queda tras un tiempo *t* es:

**resto = dosis × 0,5 ^ (t / vida media)**

Usa la misma unidad para *t* y para la vida media, por ejemplo horas.

Con varias dosis, calcula cada una por separado y suma los resultados. Es el modelo sencillo que usa GLP Mate para su gráfico de nivel estimado. Ignora la absorción (la rapidez con que la dosis llega a la sangre), así que solo es una guía aproximada.

## ¿Cuánto queda? Tabla de eliminación

Parte de una dosis única que queda, con las vidas medias de arriba:

| Tiempo tras la dosis | Semaglutida | Tirzepatida |
|---|---|---|
| 1 día | 90,6 % | 87,1 % |
| 3 días | 74,3 % | 66,0 % |
| 7 días | 50,0 % | 37,9 % |
| 14 días | 25,0 % | 14,4 % |
| 21 días | 12,5 % | 5,4 % |
| 35 días | 3,1 % | 0,8 % |

Para la liraglutida, con una vida media de 13 horas:

| Tiempo tras la dosis | Resto |
|---|---|
| 12 horas | 52,7 % |
| 24 horas | 27,8 % |
| 48 horas | 7,7 % |
| 72 horas | 2,2 % |

## Ejemplo resuelto

Te inyectas semaglutida una vez por semana. Vida media: 168 horas (7 días).

1. Una semana después de una dosis, 0,5 ^ (7 / 7) = 0,5, así que queda el 50 %.
2. Dos semanas después, 0,5 ^ 2 = 0,25, así que queda el 25 %.
3. Te pones la misma dosis cada 7 días. Antes de la segunda dosis queda el 50 % de la primera. Antes de la tercera, 50 % + 25 % = 75 %.
4. Antes de la cuarta dosis: 50 + 25 + 12,5 = 87,5 %. Antes de la quinta: 93,75 %.

La cantidad en el cuerpo se acumula durante las primeras semanas y después se estabiliza. Justo tras una dosis, el total es la dosis nueva (100 %) más lo que quedaba. Con un ritmo constante, el punto más bajo antes de una dosis es aproximadamente la mitad del punto más alto justo después. La ficha técnica de la semaglutida indica que el estado estacionario se alcanza tras unas 4 a 5 semanas de dosis semanales.

Con la tirzepatida, una semana son 7 / 5 = 1,4 vidas medias. Cada semana queda 0,5 ^ 1,4 = 37,9 %, así que el nivel oscila más entre dosis que con la semaglutida.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/glp1/es/semaglutide-tirzepatide-half-life-chart/

## Lo que esto no dice sobre efectos secundarios o ruido de comida

- Muestra la cantidad en relación con la dosis y no da ninguna concentración en tu sangre.
- No predice cómo te sientes, cuánto peso pierdes ni cuándo empiezan o terminan los efectos secundarios.
- Los preparados de fórmula magistral pueden diferir de las plumas de marca. Pregunta a tu farmacéutico.
- La vida media es la misma con cualquier dosis. Una dosis mayor dura más en términos absolutos, pero la parte que queda tras una semana es igual.

## Seguimiento de semaglutida y tirzepatida en un diario GLP-1

GLP Mate es un diario GLP-1 para Android. Registras cada dosis con hora, cantidad en mg, zona de inyección, dolor y número de lote. La rotación de zonas de inyección sigue el orden que elijas, y la app te sugiere la siguiente zona. Un recordatorio de inyección semanal avisa cuando toca una dosis, con botones para registrarla o posponerla.

La app suma tus dosis registradas con la fórmula de arriba y dibuja un nivel estimado por principio activo, como porcentaje de su propio máximo. Premium muestra este gráfico. Está marcado claramente como estimación y nunca recomienda una dosis.

Tus datos se quedan cifrados en tu móvil. El mismo diario incluye un seguimiento del ruido de comida (una puntuación diaria de 0 a 10) y un registro de efectos secundarios de los GLP-1. Puedes compartir un informe PDF con tu médico. Para registrar también el peso y el IMC, mira la [calculadora de IMC con tabla de la OMS](../bmi-calculator-kg-cm-lb-in/).
