# Calculadora de peso de palé: peso total con tara

> Cómo calcular el peso total de un palé cargado a partir del peso de las cajas, su número y la tara del palé, con ejemplo y conversión a libras.

- Web: https://werkalio.com/pallet-freight-estimator/es/pallet-weight-calculator/
- App: Calculadora de palés, https://werkalio.com/pallet-freight-estimator/es/index.md
## Qué cuenta en el peso del palé

El peso que cobra un transportista es el peso bruto del envío: todas las cajas del palé más el propio palé más todo lo que viaja con él, como flejes, cantoneras, film estirable y una hoja intermedia. El palé y el embalaje son la tara.

Para calcular el peso del palé necesitas tres datos de cada producto:

- El peso de una caja embalada (la caja, las unidades y el embalaje interior).
- El número de cajas del palé.
- La tara, es decir, el peso del palé vacío.

## La fórmula

Peso total = (cajas del SKU A x peso por caja) + (cajas del SKU B x peso por caja) + ... + tara del palé.

El peso de la caja es el de una caja cerrada y embalada. Si solo conoces el peso de una unidad, multiplícalo por las unidades por caja y suma el peso del cartón. Pesa una caja embalada en una báscula cuando puedas. Las fichas técnicas de los proveedores suelen dar el peso neto, que no incluye el cartón.

## Ejemplo con dos SKU

Envías en un europalé de 120 x 80 cm con una tara de 25 kg.

| SKU | Cajas | Peso por caja | Peso de la línea |
|---|---|---|---|
| Tazas de cerámica, 12 por caja | 10 | 12 kg | 120 kg |
| Tarros de cristal, 6 por caja | 8 | 10 kg | 80 kg |

Peso total de las cajas: 120 + 80 = 200 kg. Con la tara de 25 kg, el palé pesa 225 kg.

En libras, multiplica los kilogramos por 2,20462. Eso da 496 lb para este palé. A la inversa, las libras por 0,45359237 dan kilogramos. La clase de flete se calcula en libras, y la app convierte por ti.

## Taras habituales

La tara depende del palé. La app crea un modelo llamado Estándar con una base de 48 x 40 in (122 x 102 cm) y una tara de 40 lb (18,1 kg), y puedes cambiarlo. Para el europalé de 120 x 80 cm creas un modelo propio. Un palé de madera usado o reforzado, uno de plástico y uno de tacos pueden pesar distinto, así que pesa tu propio palé una vez y guarda ese número. Suma el film y los listones de encima si quieres que el total coincida con lo que ve el transportista en la báscula.

## Comprueba la carga frente a los límites

El peso por sí solo no te dice si el palé está listo:

- Comprueba la capacidad de carga nominal del palé con su fabricante.
- Comprueba la altura máxima que acepta tu transportista. La app avisa cuando la altura apilada supera la altura máxima del modelo elegido (72 in, o 183 cm, en el modelo Estándar).
- Comprueba que el total cabe en el límite de peso del transportista por palé o por envío.

El peso también entra en la clase de flete. Al dividirlo entre el cubicaje se obtiene la densidad de carga, que fija la clase. La tabla está en la [calculadora de clase de flete](../freight-class-calculator/) y la parte del volumen en la [calculadora de cubicaje de palet](../pallet-cube-calculator/).

## Por qué tu número y el del transportista difieren

Los transportistas pesan el palé cargado en una báscula del muelle y pueden volver a pesarlo en las terminales. Las pequeñas diferencias vienen de:

- El peso del embalaje que no está en el peso de tu caja.
- Palés más pesados que tu tara por la humedad o por reparaciones.
- El film, las etiquetas y los flejes.
- El redondeo de las básculas y de tus datos.

Redondea hacia arriba al presupuestar. Una estimación unas libras por debajo puede llevar un envío al siguiente tramo de peso.

## Calcúlalo en la app

En Pallet Freight Estimator guardas cada SKU una vez: nombre, largo, ancho y alto de la caja, peso de la caja, unidades por caja y si se puede apilar. Para montar un palé eliges SKU de la biblioteca, introduces el número de cajas de cada uno y eliges un modelo. El peso total aparece al instante, junto con el cubicaje, la densidad, la clase de flete, los pies lineales y las plazas de palé.

En Ajustes puedes cambiar entre libras y kilogramos. La app guarda todo en libras y pulgadas y convierte para mostrar, así que cambiar de unidad no modifica tus datos. La versión básica admite 10 SKU, y Pro, una compra única, quita ese límite y añade la importación y exportación CSV y la exportación a PDF de un resultado.

La app guarda los 20 resultados guardados más recientes en el Historial, y puedes compartir un resultado como texto o copiarlo. Funciona sin conexión y no necesita cuenta. Los resultados son estimaciones, y el transportista puede volver a pesar tu carga.
