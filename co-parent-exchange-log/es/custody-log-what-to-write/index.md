# Registro de custodia: qué anotar en cada entrega

> Cómo llevar un registro de entregas: los campos de cada recogida y entrega, un apunte de ejemplo y reglas para redactar con claridad.

- Web: https://apps.schimpf.es/co-parent-exchange-log/es/custody-log-what-to-write/
- App: Exchange Log: Custodia, https://apps.schimpf.es/co-parent-exchange-log/es/index.md
## Qué es un registro de custodia

Un registro de custodia es tu propio apunte fechado del tiempo con los hijos. Cada vez que los niños cambian de casa, anotas cuándo, dónde y qué pasó. Mediadores y juzgados suelen pedir fechas y horas, así que un registro hecho en el momento de la entrega es más fiable que uno reconstruido de memoria.

Esto no es asesoría legal. Pregunta a tu abogado, abogada o mediador qué necesita tu caso.

## Los campos que debes anotar

Anota los mismos campos cada vez. Un registro de entregas solo sirve si los apuntes se pueden comparar.

| Campo | Qué escribir | Ejemplo |
| --- | --- | --- |
| Tipo | Recogida o entrega | Recogida |
| Fecha y hora | Cuándo ocurrió la entrega | 06/03/2026, 17:42 |
| Lugar | Dónde ocurrió | Aparcamiento del colegio, calle Mayor |
| Hijos | Qué hijos se entregaron | Lucía, Mateo |
| Hora prevista | La hora acordada, solo si importa | 17:30 |
| Estado | A tiempo, tarde o no presentado | Tarde, 12 minutos |
| Estado del niño | Cómo se veía el niño, con palabras sencillas | Cansada, había comido |
| Nota | Uno o dos hechos sobre algo fuera de lo normal | Mochila olvidada en la otra casa |

Exchange Log, el registro de custodia para Android, usa estos campos. Un apunte nuevo toma la fecha y la hora de tu teléfono. Eliges entrega o recogida, revisas el lugar y los hijos, y guardas.

## Un ejemplo

> Recogida, 06/03/2026, 17:42. Aparcamiento del colegio, calle Mayor. Lucía y Mateo. Prevista 17:30, 12 minutos de retraso. Lucía cansada, había comido. La mochila de Mateo se quedó en la otra casa.

Cada parte de este apunte es un hecho que alguien puede comprobar. El retraso sale de dos horas: 17:42 menos 17:30 son 12 minutos. [Retrasos en la recogida: cómo contar los minutos](../late-pickup-log-minutes-late/) muestra la regla completa.

## Reglas para redactar

1. Escribe lo que viste y oíste. "Lucía dijo que tenía frío" es un hecho. "Lucía estaba desatendida" es una conclusión.
2. Cita frases cortas cuando alguien dijo algo que importa, e indica quién lo dijo.
3. Deja fuera las opiniones sobre el otro progenitor. Quien lea debe ver los mismos hechos que tú viste.
4. Escribe el apunte el mismo día, lo mejor en el minuto de la entrega.
5. Anota también las entregas que salen bien. Un registro con solo problemas parece parcial.
6. Limita cada nota a lo que pasó en esta entrega. Otros temas van en su propio apunte.

## Corregir errores sin perder el original

A veces te equivocas al escribir una hora o un lugar. Un diario de custodia sigue siendo creíble cuando la corrección se ve y la primera versión sigue ahí.

En Exchange Log, la hora guardada de un apunte queda fija. Una edición añade una revisión nueva y conserva el original. Un apunte anulado sigue en el registro, marcado como anulado, y los apuntes nunca se borran. Cada revisión se encadena con la anterior mediante SHA-256, y "Verificar registros" en Ajustes comprueba la cadena. [Cómo se exportan y se verifican los registros de custodia](../custody-documentation-export-csv-pdf/) explica qué muestra esa comprobación.

## Cuándo anotar

- En cada recogida y cada entrega, también en las que salen según lo previsto.
- En un retraso, con la hora prevista y los minutos de retraso.
- En una ausencia, con el tiempo que esperaste.
- En un cambio de lugar acordado de antemano.

## Mantén el registro privado

Un registro de convivencia con los hijos contiene nombres, lugares y notas sobre menores. Exchange Log guarda todo en tu teléfono. No hay cuenta ni nube, y la versión de publicación no tiene permiso de internet. Nombres, lugares, notas y fotos se cifran con una clave del Android Keystore, y el bloqueo de la app se abre con tu huella o con el bloqueo de pantalla.
