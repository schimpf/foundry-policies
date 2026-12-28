# Calculadora de longitud de escala y tensión de cuerdas

> Compara la tensión en dos longitudes de escala, como 648 y 686 mm en guitarra o 864 y 889 mm en bajo, cuerda por cuerda.

- Web: https://werkalio.com/string-tension-calc/es/scale-length-string-tension-calculator/
- App: Calculadora Tensión de Cuerdas, https://werkalio.com/string-tension-calc/es/index.md
## Cómo se obtiene la respuesta

La calculadora usa la fórmula que D'Addario publica en su guía «String Tension Guide», una vez para cada longitud de escala:

**T = UW × (2 × L × F)² / 386,4**

T es la tensión en libras, UW el peso de la cuerda en libras por pulgada, L la longitud de escala en pulgadas y F la frecuencia en hercios, con La4 a 440 Hz (ISO 16).

La longitud de escala va al cuadrado, así que con la misma cuerda y la misma nota la razón entre las dos tensiones es (B / A)². Ese porcentaje es el mismo para todas las cuerdas y todos los juegos. La segunda línea convierte la diferencia en semitonos: 12 × log2(B / A).

## Ejemplo: 648 mm frente a 686 mm

1. 27 pulgadas / 25,5 pulgadas = 1,0588
2. 1,0588² = 1,121, así que la tensión sube un 12,1 %
3. Un juego .010 a .046 en estándar de Mi pasa de 46,6 kg a 52,2 kg
4. 12 × log2(1,0588) = 1,0, así que medio tono abajo la guitarra de 686 mm se siente más o menos como el estándar de Mi en 648 mm

| Par de escalas | Cambio de tensión |
|---|---|
| 648 a 629 mm (25,5 a 24,75 pulgadas) | 5,8 % menos |
| 648 a 686 mm (25,5 a 27 pulgadas) | 12,1 % más |
| 864 a 889 mm, bajo (34 a 35 pulgadas) | 6 % más |
| 864 a 762 mm, bajo (34 a 30 pulgadas) | 22,1 % menos |

## Afinación barítono

Esta calculadora y la app definen la afinación barítono como cinco semitonos por debajo del estándar, así que la cuerda más grave de una guitarra de 6 cuerdas es un Si1. Un juego .010 a .046 en esa afinación suma 29,3 kg en 686 mm, muy por debajo de los 46,6 kg del estándar de Mi en 648 mm. La escala más larga por sí sola no compensa la diferencia, así que también necesitas calibres más gruesos. Cambia los calibres en la tabla para ver cuánto añaden.

## Lo que la calculadora no tiene en cuenta

Los resultados son estimaciones. Los pesos de las cuerdas entorchadas son un modelo propio para entorchado de níquel, y las marcas difieren. La longitud de escala también cambia la separación entre trastes y el alcance de la mano, algo que las cifras no muestran. Comprueba que las cuerdas que compres sean lo bastante largas para la escala mayor.

La app de Android Calculadora Tensión de Cuerdas funciona sin conexión y permite elegir la escala, los calibres y las notas y guardar hasta 3 juegos con nombre. Pro, una compra única, añade juegos sin límite, la comparación de dos juegos guardados y la multiescala, en la que el lado grave y el agudo de un mástil con trastes en abanico tienen su propia escala.

An interactive calculator is on the web page: https://werkalio.com/string-tension-calc/es/scale-length-string-tension-calculator/
