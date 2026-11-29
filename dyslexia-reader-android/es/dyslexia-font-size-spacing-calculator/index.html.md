# Fuente para dislexia: calculadora de tamaño y espaciado

> Calcula cuántas pantallas ocupa un texto con letra más grande, más espacio entre letras y palabras e interlineado mayor. Con ejemplo resuelto.

- Web: https://apps.schimpf.es/dyslexia-reader-android/es/dyslexia-font-size-spacing-calculator/
- App: Dyslexia Reader: Dislexia, https://apps.schimpf.es/dyslexia-reader-android/es/index.md
## Cómo se calcula

Una letra más grande y más espaciado significan menos caracteres por línea y menos líneas por pantalla. La calculadora cuenta las dos cosas.

- Caracteres por línea = parte entera( ancho del texto / (tamaño de letra × ancho por carácter) ).
- Ancho por carácter = 0,5 + espaciado entre letras + una sexta parte del espacio extra entre palabras, en em.
- Líneas por pantalla = parte entera( alto del texto / (tamaño de letra × interlineado) ).
- Pantallas = redondeo hacia arriba( caracteres / (caracteres por línea × líneas por pantalla) ).

Las reglas de espaciado siguen los controles de Dyslexia Reader. El espaciado entre letras es un porcentaje de un em, de 0 a 20. El espaciado entre palabras es espacio extra en cada espacio, de 0 a 100. Compose no tiene espaciado entre palabras, así que la app suma 0,3 em de espaciado entre letras por cada 100 % a cada espacio. Más o menos uno de cada seis caracteres es un espacio, de ahí la sexta parte. El tamaño de letra va de 14 a 40 sp y el interlineado de 1,2 a 3,0 veces el tamaño de letra.

El ancho medio de 0,5 em por carácter es una estimación. Las fuentes cambian: Lexend y OpenDyslexic son más anchas, así que las pantallas reales salen más altas.

## Ejemplo resuelto

Un libro de 50.000 palabras tiene unos 300.000 caracteres. El área de texto mide 328 × 560 dp. Valores de la app: 20 sp, interlineado 1,6 y sin espaciado extra.

Valores de la app:
1. Ancho por carácter: 0,5 em, es decir, 10 dp. Caracteres por línea: parte entera(328 / 10) = 32.
2. Alto de línea: 20 × 1,6 = 32 dp. Líneas por pantalla: parte entera(560 / 32) = 17.
3. 32 × 17 = 544 caracteres por pantalla. 300.000 / 544 = 551,5, es decir, 552 pantallas.

Tus ajustes: 24 sp, interlineado 2,0, espaciado entre letras 5 %, espaciado entre palabras 40 %.
1. Ancho por carácter: 0,5 + 0,05 + 0,4 × 0,3 / 6 = 0,57 em, es decir, 13,68 dp. Caracteres por línea: parte entera(328 / 13,68) = 23.
2. Alto de línea: 24 × 2,0 = 48 dp. Líneas por pantalla: parte entera(560 / 48) = 11.
3. 23 × 11 = 253 caracteres por pantalla. 300.000 / 253 = 1185,8, es decir, 1186 pantallas.

Son 634 pantallas más, un 115 % más.

## Qué no incluye la calculadora

- Saltos de párrafo, títulos y líneas cortas, que añaden pantallas.
- El ajuste de palabras, que desperdicia algo de espacio al final de cada línea.
- Márgenes y barra de estado. Mide tu propia área de texto si necesitas una cifra más exacta.
- Qué ajuste te ayuda a leer. Pruébalos con un texto real. La app tiene un control para el espaciado entre letras, otro entre palabras y otro entre líneas, tres fuentes (Lexend, OpenDyslexic y Atkinson Hyperlegible) y perfiles de lectura para el fondo y el contraste. La regla de lectura oscurece las líneas que rodean la que lees.

An interactive calculator is on the web page: https://apps.schimpf.es/dyslexia-reader-android/es/dyslexia-font-size-spacing-calculator/
