# Calculadora de eslinga de 4 ramales: ¿aguanta la carga?

> Calculadora de eslinga de cuatro ramales: cuenta 4 ramales como 3, aplica el factor de reducción y compara la tensión con la capacidad de carga.

- Web: https://apps.schimpf.es/sling-angle-calc/es/4-leg-sling-calculator/
- App: Slingr: Calculadora Eslingas, https://apps.schimpf.es/sling-angle-calc/es/index.md
## Cómo se obtiene el resultado

Una eslinga de cuatro ramales casi nunca reparte la carga por igual, porque una carga rígida se apoya en tres ramales y el cuarto solo la estabiliza. La app sigue la práctica de ASME B30.9 y cuenta 4 ramales como 3.

- Tensión por ramal = carga x factor de impacto / (3 x sen(ángulo)).
- Capacidad por ramal = capacidad vertical (WLL) x factor del enganche.
- Utilización = tensión / capacidad. Por encima del 100 % el izaje no pasa.
- Factores de esta calculadora: vertical 1,0, lazo corredizo 0,8, canasta 2,0. La app usa estos valores para cadena, eslingas textiles y redondas y para cable de acero según EN 13414. El cable de acero según ASME B30.9 trae valores propios de lazo corredizo y de canasta para cada tamaño. En ese caso introduce esa capacidad directamente con enganche vertical.
- El ángulo se mide respecto a la horizontal. Por debajo de 45 grados el resultado avisa. Por debajo de 30 grados dice no izar.

## Ejemplo resuelto

Una carga de 5000 kg cuelga de una eslinga de cadena de cuatro ramales. El ángulo es de 45 grados y cada ramal tiene una capacidad vertical de 3000 kg.

1. sen(45) = 0,707.
2. Tensión por ramal = 5000 / (3 x 0,707) = 2357 kg.
3. Enganche vertical, capacidad 3000 kg: 79 %, el izaje pasa.
4. Lazo corredizo, capacidad 3000 x 0,8 = 2400 kg: 98 %, con muy poco margen.

La misma carga a 60 grados da 1925 kg por ramal, un 64 % con enganche vertical. Subir el ángulo 15 grados quita 432 kg a cada ramal.

## Qué deja fuera la calculadora

- Tamaños de eslinga: la app te deja elegir cadena, cable de acero, eslinga textil o redonda en las tablas de ASME B30.9 y EN 13414, en lugar de escribir un límite.
- Ramales de distinta longitud y una carga descentrada, donde cada ramal tiene su propio ángulo y su propio reparto.
- El aviso de vuelco cuando las longitudes de los ramales no coinciden en una misma altura del gancho.
- Planes guardados y exportación a PDF.

Fuente: ASME B30.9, Slings, y EN 13414-1, eslingas de cable de acero. La calculadora ayuda a planificar. Una persona competente debe revisar el izaje en obra.

An interactive calculator is on the web page: https://apps.schimpf.es/sling-angle-calc/es/4-leg-sling-calculator/
