# Compensación de radio de punta en torno, calculadora

> Qué error deja el radio de punta en un cono o chaflán sin G41/G42, cómo corregir los puntos y qué número de punta usar.

- Web: https://werkalio.com/cnc-lathe-calculator/es/nose-radius-compensation/
- App: Calculadora Torno CNC, https://werkalio.com/cnc-lathe-calculator/es/index.md
Una plaquita de torneado no tiene una punta viva. La punta está redondeada, a menudo con un radio de 0,4, 0,8 o 1,2 mm. Al medir los correctores, tocas un lado de esa curva en X y otro en Z. El control guía entonces una **punta teórica** donde se cruzan esas dos líneas, y ese punto no está en la plaquita.

En un cilindro o una cara esto no importa. En un cono, un chaflán o un arco, la parte de la plaquita que corta está en otro sitio de la curva, y la superficie sale mal.

## Calculadora del error por radio de punta

Introduce el inicio y el final de una línea recta tal como aparecen en el plano: X como diámetro, Z como posición. Z se hace más negativa hacia el plato.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/es/nose-radius-compensation/

## La fórmula del error

α es el ángulo de la línea medido desde el eje Z y r el radio de punta. Cuando la línea sube hacia el plato (torneado exterior, el diámetro crece mientras Z se hace negativa), el error medido perpendicular a la superficie es

**e = r × (sin α + cos α − 1)**

El resultado es material que queda en la pieza. Es cero a 0° y 90° y máximo a 45°. Si la línea tiene la pendiente contraria, la fórmula es e = r × (cos α − sin α − 1). El resultado es negativo, es decir, la herramienta corta demasiado. En un agujero, los dos casos se invierten.

Para eliminar el error sin compensación, desplaza la línea según uno de estos valores:

- En X (valor en radio): e ÷ cos α
- En Z: e ÷ sin α

| Ángulo α | Error con r = 0,4 | Error con r = 0,8 | Error con r = 1,2 |
|---|---|---|---|
| 15° | 0,090 mm | 0,180 mm | 0,270 mm |
| 30° | 0,146 mm | 0,293 mm | 0,439 mm |
| 45° | 0,166 mm | 0,331 mm | 0,497 mm |
| 60° | 0,146 mm | 0,293 mm | 0,439 mm |

## Ejemplo: un chaflán a 45°

Torneado exterior, r = 0,8 mm, de X18 Z0 a X20 Z-1.

- Error: quedan 0,331 mm de material
- Desplazamiento en X: 0,469 mm en el radio, que son 0,937 mm en el diámetro
- Línea corregida: de X17.063 Z0 a X19.063 Z-1

La línea corregida todavía tiene que unirse con la superficie siguiente. Aquí debe continuar hasta llegar al diámetro de 20 mm, lo que ocurre cerca de Z-1,469. Comprueba los dos extremos de la línea donde se unen con una cara o un diámetro.

## Usar G41 y G42 en su lugar

La compensación de radio de punta deja este trabajo al control. Programas los puntos del plano, introduces el radio y el número de punta en la tabla de correctores y activas la compensación con un código G.

| Operación (torreta trasera, X hacia arriba) | Código | Número de punta |
|---|---|---|
| Torneado exterior hacia el plato | G42 | 3 |
| Mandrinado hacia el plato | G41 | 2 |

Los números de punta siguen las direcciones de punta teórica del **manual de operador del torno Fanuc**. Las torretas delanteras y otras direcciones de corte cambian el caso, así que confirma el tuyo en el manual de tu máquina.

Consejos prácticos:

- Activa la compensación con un movimiento lineal en vacío, antes del contorno, y desactívala con G40 después.
- El movimiento de entrada debe ser más largo que el radio de punta.
- Un radio cóncavo menor que el radio de punta no se puede mecanizar, y muchos controles dan una alarma.
- No apliques las dos cosas. Si desplazas los puntos a mano, no llames además a G41 o G42.

## Radio de punta y acabado superficial

El mismo radio determina la rugosidad teórica para un avance f en mm por vuelta:

**Ra ≈ f² ÷ (32 × r) × 1000** (resultado en µm)

Con f = 0,2 y r = 0,8, Ra es de unos 1,56 µm. Es una estimación geométrica. El acabado real depende también de la plaquita, la máquina y el material.

## En la app

La app CNC Lathe Calculator para Android calcula el error, los desplazamientos en X y Z y los puntos corregidos para exterior e interior. Indica G41 o G42 y el número de punta, y estima Ra cuando introduces un avance.

Consulta también la [calculadora de conicidad para torno](../lathe-taper-calculator/) y la [calculadora de roscas G76](../g76-threading-calculator/).
