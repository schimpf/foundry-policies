# Importar Anki y CSV a un palacio de la memoria

> Convierte un mazo de Anki o un CSV en tarjetas de palacio de la memoria: límites, columnas, dónde caen las estaciones y cómo preparar la lista.

- Web: https://apps.schimpf.es/memory-palace-builder/es/memory-palace-flashcards-anki-csv/
- App: Palacio de la Memoria: Loci, https://apps.schimpf.es/memory-palace-builder/es/index.md
Si ya tienes un mazo de tarjetas, no hace falta que lo escribas otra vez para usar un palacio de la memoria. Memory Palace Builder puede rellenar un palacio desde un paquete de Anki (.apkg) o un archivo CSV. Las tarjetas pasan a ser estaciones, y cada estación recibe su propio calendario FSRS. La importación forma parte de Pro.

## Qué necesitas

- Una exportación de Anki en .apkg o un archivo CSV.
- Un palacio con al menos una foto. Las estaciones importadas van a la última foto del palacio.
- Tiempo para mover las estaciones después. La app coloca los marcadores importados en una cuadrícula de 5 por fila en la parte de arriba de la foto, y tú arrastras cada uno a un punto de referencia.

## Límites

| Límite | Valor |
|---|---|
| Tamaño del archivo | 20 MB |
| Filas | 5.000 |
| Columnas leídas por fila | 20 |
| Texto por celda | 500 caracteres |
| Emoji | hasta 8 caracteres |

Un archivo que supera el límite de tamaño o de filas se rechaza con un error y no se importa nada. Los caracteres de control se quitan de las celdas, y el HTML de los campos de Anki se convierte en texto plano.

## Exportar desde Anki

1. En Anki, en el ordenador, abre el mazo y elige Exportar.
2. Elige el formato .apkg para un paquete, o Notas en texto plano (.txt) para un archivo de texto con una nota por línea.
3. Copia el archivo al móvil. La importación de CSV detecta una coma, un punto y coma o un tabulador entre campos, así que un texto separado por tabuladores funciona.
4. Mantén los mazos en 5.000 notas como máximo. Divide un mazo más grande en varios archivos.

## Pasos de la importación

1. Abre el palacio y elige importar.
2. Elige el archivo .apkg o CSV.
3. Elige qué columna será el texto de la estación. Puedes añadir una segunda columna, que se une a la primera en una línea nueva.
4. Elige qué columna será el emoji, o ninguna. La app sugiere una columna cuando las primeras filas son cortas y no contienen letras ni cifras.
5. Revisa la vista previa de las tres primeras estaciones.
6. Confirma. Las estaciones se añaden después de la última existente, en el orden del archivo.

## Preparar un CSV

Un CSV con dos columnas funciona bien:

| texto | emoji |
|---|---|
| Nervio craneal III: oculomotor | 👁 |
| Nervio craneal IV: troclear | 🪢 |
| Nervio craneal V: trigémino | 🔱 |

- Si la primera fila contiene nombres de columna, activa la opción "La primera fila es un encabezado" en el paso de asignación. La app salta entonces esa fila.
- Mantén cada celda en 500 caracteres como máximo. El texto más largo se corta.
- Usa un elemento por fila. Una fila pasa a ser una estación.

## Colocar las estaciones

Una lista importada tiene un orden. Sus marcadores quedan en una cuadrícula en la parte de arriba de la foto, lejos de cualquier punto de referencia. Este paso convierte la lista en un palacio de la memoria.

1. Abre el editor del palacio y busca la primera estación importada.
2. Arrástrala a un punto de referencia de la foto.
3. Dale al elemento una imagen vívida. El texto de la tarjeta es la pista, y la imagen es tuya.
4. Recorre la lista en orden, para que la ruta siga el orden del mazo.

Para 30 tarjetas importadas, calcula dos o tres fotos con 10 a 15 marcadores cada una, y pasa las estaciones a las otras fotos arrastrándolas en el editor. En una foto llena cuesta distinguir los marcadores vecinos. Hay consejos sobre la separación en [crear un palacio de la memoria con fotos](../memory-palace-from-photos/).

## Diferencias con Anki

- La app lee solo los campos de la tarjeta. Cada estación empieza como tarjeta nueva, sin historial de repasos.
- Si asignas una segunda columna, el texto de la estación contiene las dos líneas. Al revelar ves el texto entero.
- El calendario usa FSRS-5 con un objetivo del 90 %. [Cómo funciona la repetición espaciada FSRS](../fsrs-spaced-repetition-explained/) explica los intervalos.

## Después de importar

Empieza un repaso. Las estaciones nuevas salen en el orden de la ruta. Tras valorar cada una, la app muestra el siguiente intervalo en el botón, por ejemplo 10 min o 3 d. Tu progreso se queda en tu móvil, y puedes guardarlo en un archivo que elijas, con contraseña opcional. La copia de seguridad y la restauración también forman parte de Pro.
