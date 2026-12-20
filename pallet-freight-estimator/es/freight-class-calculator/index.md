# Calculadora de clase de flete: densidad a clase NMFC

> Calcula la densidad del palé y la clase de flete NMFC a partir del peso y las medidas. Incluye la tabla de las 18 clases y un ejemplo.

- Web: https://werkalio.com/pallet-freight-estimator/es/freight-class-calculator/
- App: Calculadora de palés, https://werkalio.com/pallet-freight-estimator/es/index.md
## Cómo la densidad fija la clase de flete

Los transportistas LTL cobran un palé según su clase de flete. En las mercancías que se clasifican por densidad, la clase sale de un solo número: libras por pie cúbico (pcf). Divides el peso total del palé entre su volumen y buscas el resultado en una tabla.

La National Motor Freight Classification (NMFC), publicada por la National Motor Freight Traffic Association (NMFTA), define las clases. Se usa en el transporte de EE. UU. Muchas mercancías tienen además en la NMFC una clase propia del artículo que no depende de la densidad. Consulta el listado NMFC o pregunta a tu transportista si tu producto la tiene antes de fiarte de un resultado por densidad.

## La fórmula

1. Peso total = (número de cajas x peso de la caja) + tara del palé.
2. Altura = la altura apilada de las cajas más la base del palé (la app usa 6 in para la base).
3. Cubicaje en pies cúbicos = largo x ancho x alto en pulgadas, dividido entre 1728.
4. Densidad = peso total en libras dividido entre el cubicaje en pies cúbicos.
5. Busca la densidad en la tabla.

Usa la medida exterior de todo el palé, saliente incluido, y el punto más alto de la carga.

Para medidas en cm y kg: 1 in = 2,54 cm, 1 lb = 0,4536 kg, 1 pie cúbico = 0,0283 m³.

## Tabla de densidad a clase de flete

Un palé entra en una clase cuando su densidad es igual o superior al valor inferior e inferior al siguiente. Los valores en kg/m³ están redondeados.

| Densidad (lb por pie cúbico) | Densidad (kg/m³) | Clase |
|---|---|---|
| 50 o más | 801 o más | 50 |
| 35 a menos de 50 | 561 a menos de 801 | 55 |
| 30 a menos de 35 | 481 a menos de 561 | 60 |
| 22,5 a menos de 30 | 360 a menos de 481 | 65 |
| 15 a menos de 22,5 | 240 a menos de 360 | 70 |
| 13,5 a menos de 15 | 216 a menos de 240 | 77,5 |
| 12 a menos de 13,5 | 192 a menos de 216 | 85 |
| 10,5 a menos de 12 | 168 a menos de 192 | 92,5 |
| 9 a menos de 10,5 | 144 a menos de 168 | 100 |
| 8 a menos de 9 | 128 a menos de 144 | 110 |
| 7 a menos de 8 | 112 a menos de 128 | 125 |
| 6 a menos de 7 | 96 a menos de 112 | 150 |
| 5 a menos de 6 | 80 a menos de 96 | 175 |
| 4 a menos de 5 | 64 a menos de 80 | 200 |
| 3 a menos de 4 | 48 a menos de 64 | 250 |
| 2 a menos de 3 | 32 a menos de 48 | 300 |
| 1 a menos de 2 | 16 a menos de 32 | 400 |
| menos de 1 | menos de 16 | 500 |

Un número de clase más bajo significa una tarifa más baja. La carga densa y pesada cae en las clases 50 a 70. La carga ligera y voluminosa cae en las clases 200 a 500.

## Ejemplo resuelto

Un palé mide 48 x 40 in (122 x 102 cm) y tiene una tara de 40 lb (18 kg). Cada caja mide 20 x 16 x 12 in (51 x 41 x 30 cm) y pesa 30 lb (13,6 kg). Cargas 24 cajas.

- En la base de 48 x 40 in caben 6 cajas por capa cuando las cajas van giradas de modo que el lado de 16 in queda a lo largo del borde de 48 in (3 x 2). En la otra dirección caben solo 4.
- 24 cajas forman 4 capas de 12 in, es decir, 48 in. Con la base de 6 in la altura es de 54 in (137 cm).
- Peso: 24 x 30 lb + 40 lb = 760 lb (345 kg).
- Cubicaje: 48 x 40 x 54 / 1728 = 60 pies cúbicos (1,70 m³).
- Densidad: 760 / 60 = 12,67 pcf (203 kg/m³).

12,67 pcf está en el tramo de 12 a menos de 13,5, así que la estimación es clase 85.

## Pruébalo

An interactive calculator is on the web page: https://werkalio.com/pallet-freight-estimator/es/freight-class-calculator/

La calculadora de arriba usa el mismo ajuste de capas, la misma altura de base y la misma tabla de clases que la app. Trabaja con un SKU. La app combina varios SKU en un palé.

## Por qué el transportista puede cambiar tu clase

El resultado es una estimación. El transportista puede volver a pesar y a medir el palé y reclasificarlo, y una pulgada de diferencia en la altura puede pasar un palé al otro lado de un límite de clase. Mide el palé después de envolverlo y añade un pequeño margen al presupuestar.

Si la densidad está cerca de un límite, comprueba qué ocurre con la altura siguiente. Un palé con 13,4 pcf es clase 85, y con 13,5 pcf es clase 77,5.

## Hazlo desde el móvil

Pallet Freight Estimator guarda en una biblioteca el tamaño de la caja, el peso de la caja y las unidades por caja de cada SKU. Eliges SKU, introduces el número de cajas, eliges un modelo de palé, y el peso, el cubicaje, la densidad y la clase de flete se actualizan mientras escribes. La app también muestra pies lineales y plazas de palé para presupuestos LTL, y avisa cuando la carga supera la altura máxima del modelo.

Funciona sin conexión, no necesita cuenta y no tiene permiso de internet. Los valores se pueden mostrar en pulgadas y libras o en centímetros y kilogramos. Una libra por pie cúbico son 16,02 kilogramos por metro cúbico.

Para la parte del peso, consulta la [calculadora de peso de palé](../pallet-weight-calculator/). Para cubicaje, altura y pies lineales, consulta la [calculadora de cubicaje de palet](../pallet-cube-calculator/).
