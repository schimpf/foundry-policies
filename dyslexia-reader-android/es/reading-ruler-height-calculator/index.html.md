# Regla de lectura: calcula su altura según tu texto

> Calcula la altura de la regla de lectura según tu tamaño de letra e interlineado y cuántas líneas quedan oscurecidas. Reglas de 1 a 5 líneas.

- Web: https://apps.schimpf.es/dyslexia-reader-android/es/reading-ruler-height-calculator/
- App: Dyslexia Reader: Dislexia, https://apps.schimpf.es/dyslexia-reader-android/es/index.md
## Cómo se calcula

Una regla de enfoque de línea es una banda de líneas que se queda nítida mientras el texto de arriba y de abajo se oscurece. La altura de la banda depende del texto.

- Alto de línea = tamaño de letra × interlineado.
- Alto de la banda = líneas de la regla × alto de línea.
- Líneas en pantalla = parte entera( alto del texto / alto de línea ).
- Líneas oscurecidas = líneas en pantalla - líneas de la regla.
- Parte nítida de la pantalla = alto de la banda / alto del texto.

Dyslexia Reader dibuja la regla de la misma manera. La banda cubre de 1 a 5 líneas, y la regla básica cubre 2 líneas y oscurece el resto a media intensidad. El tamaño de letra va de 14 a 40 sp y el interlineado de 1,2 a 3,0 veces el tamaño de letra. El valor por defecto es 20 sp con 1,6.

## Ejemplo resuelto

Área de texto de 560 dp. Tamaño de letra 20 sp, interlineado 1,6, regla de 2 líneas.

1. Alto de línea: 20 × 1,6 = 32 dp.
2. Alto de la banda: 2 × 32 = 64 dp.
3. Líneas en pantalla: parte entera(560 / 32) = 17.
4. Líneas oscurecidas: 17 - 2 = 15.
5. Parte nítida: 64 / 560 = 11,4 %.

Con 1 línea la banda mide 32 dp y se oscurecen 16 líneas. Con 5 líneas mide 160 dp y se oscurecen 12 líneas.

## Elegir una altura

- Una línea da el enfoque más fuerte. El ojo no puede saltar a la línea siguiente, pero tampoco ve la línea de abajo cuando baja.
- Dos o tres líneas mantienen a la vista la línea que lees y la anterior o la siguiente. Muchos lectores empiezan ahí.
- Cuatro o cinco líneas van bien con letra grande, donde una línea tiene pocas palabras.

Prueba cada altura con una página de texto real. La comodidad cambia de un lector a otro, y ninguna cifra de esta calculadora la predice.

## Qué no incluye la calculadora

- La intensidad de la oscuridad y el tono. La app te deja ajustar los dos, y puedes mover la banda arrastrando un tirador o con acciones de lector de pantalla que avanzan de una línea en una línea.
- La elección de la fuente. Lexend, OpenDyslexic y Atkinson Hyperlegible tienen alturas distintas, así que el mismo valor en sp se ve diferente.
- La escala de pantalla. La calculadora trata sp y dp como iguales, algo cierto con el tamaño de fuente por defecto de Android. Un tamaño de fuente del sistema mayor hace las líneas más altas.

An interactive calculator is on the web page: https://apps.schimpf.es/dyslexia-reader-android/es/reading-ruler-height-calculator/
