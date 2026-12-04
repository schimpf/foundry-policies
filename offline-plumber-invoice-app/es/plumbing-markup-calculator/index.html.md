# Calculadora de recargo para lista de precios fontanería

> Calcula el precio de venta de tubos, accesorios y piezas con el coste y el recargo %. Fórmula, tabla y ejemplo para la lista de precios fontanería.

- Web: https://apps.schimpf.es/offline-plumber-invoice-app/es/plumbing-markup-calculator/
- App: Plumber Invoice: Presupuestos, https://apps.schimpf.es/offline-plumber-invoice-app/es/index.md
## Fórmula del recargo para piezas de fontanería

El recargo es el porcentaje que añades al coste de una pieza. El precio de venta es:

**precio de venta = coste × (1 + recargo ÷ 100)**

Un recargo del 35 % sobre una pieza que te cuesta 42,50 $ da 42,50 $ × 1,35 = 57,375 $, que se redondea a 57,38 $. Tu beneficio en la pieza es de unos 14,88 $.

Se redondea al céntimo más cercano, y la mitad hacia arriba. 57,375 pasa a 57,38 y 57,374 pasa a 57,37.

## Pruébalo

An interactive calculator is on the web page: https://apps.schimpf.es/offline-plumber-invoice-app/es/plumbing-markup-calculator/

La calculadora usa el punto como separador decimal (42.50) y trabaja en dólares.

## Recargo y margen son números distintos

El recargo se mide sobre tu coste. El margen se mide sobre el precio de venta. La misma venta da dos porcentajes distintos.

- Recargo = beneficio ÷ coste
- Margen = beneficio ÷ precio de venta

Con un coste de 100 $ y un recargo del 30 %, el precio de venta es 130 $ y el beneficio 30 $. El recargo es del 30 %. El margen es 30 $ ÷ 130 $ = 23,1 %.

Esto importa cuando un proveedor, un gestor o un libro de negocios habla de "margen". Si quieres un margen del 30 %, un recargo del 30 % se queda corto. Usa esta fórmula:

**recargo = margen ÷ (1 − margen)**

Para un margen del 30 % salen 0,30 ÷ 0,70 = 42,9 % de recargo.

## Tabla de recargo y margen

Todas las filas parten de un coste de 100 $.

| Recargo | Precio de venta | Beneficio | Margen |
|---------|-----------------|-----------|--------|
| 10 % | 110,00 $ | 10,00 $ | 9,1 % |
| 20 % | 120,00 $ | 20,00 $ | 16,7 % |
| 30 % | 130,00 $ | 30,00 $ | 23,1 % |
| 40 % | 140,00 $ | 40,00 $ | 28,6 % |
| 50 % | 150,00 $ | 50,00 $ | 33,3 % |
| 75 % | 175,00 $ | 75,00 $ | 42,9 % |
| 100 % | 200,00 $ | 100,00 $ | 50,0 % |

El margen nunca llega al 100 %, por alto que sea el recargo.

## Ejemplo: presupuesto para cambiar un termo eléctrico

Compras estas piezas para un presupuesto de fontanería:

| Pieza | Cant. | Coste unidad | Recargo | Venta unidad | Total de línea |
|-------|-------|--------------|---------|--------------|----------------|
| Termo eléctrico 80 l | 1 | 540,00 $ | 25 % | 675,00 $ | 675,00 $ |
| Latiguillo flexible | 2 | 11,40 $ | 40 % | 15,96 $ | 31,92 $ |
| Vaso de expansión | 1 | 38,75 $ | 40 % | 54,25 $ | 54,25 $ |

El total de línea es la cantidad por el precio de venta, redondeado al céntimo. Las piezas suman 761,17 $ antes de impuesto y mano de obra.

Las piezas distintas suelen llevar recargos distintos. Los artículos grandes y fáciles de comparar, como un termo, suelen llevar un porcentaje menor que los accesorios pequeños, porque el cliente puede buscar el precio del artículo grande en internet.

## Qué incluir en el coste

Empieza por el precio que pagas al proveedor. Después suma los costes que asumes con cada pieza, o se comen tu beneficio:

- El viaje al almacén, en tu tiempo o en combustible
- Las devoluciones que pierdes cuando una pieza no es la correcta
- Las visitas de garantía por piezas que suministraste

Un recargo pequeño sobre un accesorio de 3 $ rara vez cubre un viaje de 40 minutos. Por eso muchos fontaneros ponen un recargo mayor a las piezas pequeñas.

## Lista de precios fontanería con recargo en la app

Offline Plumber Invoice App es una app para fontaneros que trabajan solos. Su lista de precios fontanería tiene unos 120 artículos habituales en ocho categorías: tubería, accesorios, válvulas, calentadores de agua, sanitarios, desagües, gas y mano de obra. Los artículos vienen sin precio.

1. Abre un artículo e introduce tu coste por unidad.
2. Introduce un recargo % para ese artículo, o déjalo vacío para usar el recargo por defecto de tu perfil de empresa. Empieza en 0 %.
3. El artículo muestra el precio de venta, por ejemplo "Sell price $57.38 / each".
4. Añade el artículo a un presupuesto. La línea toma el precio de venta y aún puedes cambiar el precio en la línea.

La app usa la fórmula de arriba con céntimos enteros y redondea la mitad hacia arriba. El recargo puede llegar al 1000 %. Un artículo sin coste no tiene precio, y el presupuesto no se puede firmar hasta que cada línea tenga uno.

Los artículos de mano de obra se marcan como mano de obra y por defecto no llevan impuesto. Lo que pasa después de fijar el precio está en [cómo un presupuesto suma impuesto y depósito](../plumbing-quote-sales-tax-and-deposit/).
