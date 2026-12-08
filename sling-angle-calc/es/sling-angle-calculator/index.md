# Calculadora de ángulo de eslinga y tensión por ramal

> Calculadora de ángulo de eslinga: introduce la longitud del ramal y el alcance y obtén el ángulo, la tensión de eslinga por ramal y el ángulo mínimo.

- Web: https://apps.schimpf.es/sling-angle-calc/es/sling-angle-calculator/
- App: Slingr: Calculadora Eslingas, https://apps.schimpf.es/sling-angle-calc/es/index.md
## Cómo se obtiene el resultado

El ángulo de eslinga se mide respecto a la horizontal. Un ramal vertical tiene 90 grados. Introduces la longitud del ramal y el alcance horizontal desde el punto bajo el gancho hasta el punto de izaje.

- Altura del gancho = raíz cuadrada de (longitud del ramal al cuadrado - alcance al cuadrado).
- Ángulo = arcoseno de (altura del gancho / longitud del ramal).
- Tensión por ramal = carga x factor de impacto / (ramales que cargan x sen(ángulo)).
- Ramales que cargan = el número de ramales, salvo que 4 ramales cuentan como 3.
- Ángulo mínimo = arcoseno de (carga x factor de impacto / (ramales que cargan x WLL)).

Por debajo de 45 grados el resultado avisa de ángulo bajo. Por debajo de 30 grados dice no izar, diga lo que diga el porcentaje. La app acepta ángulos de 5 a 90 grados.

## Ejemplo resuelto

Una carga de 3000 kg cuelga de una eslinga de 4 ramales. Cada ramal mide 2,5 m y el alcance es de 1,25 m. Un ramal tiene una capacidad de 2000 kg.

1. Altura del gancho = raíz cuadrada de (2,5 al cuadrado - 1,25 al cuadrado) = 2,17 m.
2. Ángulo = arcoseno de (2,17 / 2,5) = 60 grados.
3. Tensión por ramal = 3000 / (3 x sen(60)) = 1155 kg, es decir, el 58 % de 2000 kg.
4. Ángulo mínimo = arcoseno de (3000 / (3 x 2000)) = 30 grados.

El izaje pasa. Si acortas los ramales a 1,8 m con el mismo alcance, el ángulo es de 46 grados y el factor de tensión es de 1,39. Con ramales de 1,5 m el ángulo baja a 34 grados y la tensión sube a 1809 kg por ramal.

| Ángulo | Factor de tensión (1 / sen) |
|---|---|
| 90 | 1,00 |
| 60 | 1,15 |
| 45 | 1,41 |
| 30 | 2,00 |

## Qué deja fuera la calculadora

- Ramales de distinta longitud y una carga descentrada, donde cada ramal tiene su propio ángulo y su propio reparto.
- Triángulos de 3 ramales y rectángulos de 4 ramales con posiciones reales de los puntos de izaje.
- Tamaños de eslinga y factores de reducción de lazo corredizo y canasta de las tablas de ASME B30.9 y EN 13414.
- Planes guardados y exportación a PDF.

Fuente: ASME B30.9, Slings, y EN 13414-1, eslingas de cable de acero. La calculadora ayuda a planificar. Una persona competente debe revisar el izaje en obra.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/es/sling-angle-calculator/
