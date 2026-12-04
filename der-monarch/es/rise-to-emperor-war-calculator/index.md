# Calculadora de guerra: de barón a emperador

> ¿Atacar o no en Der Monarch? Introduce tus compañías y los soldados del defensor y mira la probabilidad de ganar, la tierra y las bajas.

- Web: https://apps.schimpf.es/der-monarch/es/rise-to-emperor-war-calculator/
- App: Monarch: Estrategia económica, https://apps.schimpf.es/der-monarch/es/index.md
## Cómo se calcula la respuesta

En Der Monarch puedes ordenar una campaña por año contra el vecino neutral o contra otro jugador vivo. Una compañía son 100 soldados. La guerra se libra al final del año y ambos bandos sortean un factor entre 0,8 y 1,25.

- Ataque: soldados enviados × una tirada entre 0,8 y 1,25
- Defensa: soldados del defensor × una tirada entre 0,8 y 1,25 × 1,1
- Ganas si el ataque es mayor que la defensa

La calculadora recorre las 90.000 combinaciones de las dos tiradas en una cuadrícula uniforme y cuenta las victorias. El vencedor se lleva lo menor entre el 20 % de la tierra del defensor y (ataque − defensa) × 4 Morgen. El vencedor pierde lo menor entre los soldados enviados y el 35 % de los defensores. El perdedor pierde la mitad de los soldados enviados. Contra un jugador, el vencedor también se queda con un botín de hasta una décima parte del grano del defensor, con un tope de 3 fanegas por soldado enviado. El vecino neutral tiene 7.500 Morgen y de 100 a 600 soldados.

## Ejemplo de cálculo

Envías 3 compañías (300 soldados) contra un vecino neutral con 300 soldados.

1. Tu ataque va de 240 a 375.
2. Su defensa va de 264 a 412,5, porque 300 × 1,1 = 330 se multiplica por 0,8 a 1,25.
3. Los rangos se solapan y ganas en cerca del 31 % de los casos.
4. Una victoria te cuesta 105 soldados, el 35 % de 300. Una derrota te cuesta 150.
5. Tu cosecha baja un 6 % en ambos casos, un 2 % por compañía.

Si envías 5 compañías contra el mismo vecino, el ataque sube a entre 400 y 625 y la probabilidad de ganar a más del 99 %, con una pérdida de cosecha del 10 %.

## Qué deja fuera la calculadora

Los soldados de un jugador pueden cambiar antes de que acabe el año, y las guerras se libran por orden de turno. Cada soldado cuesta 2,5 Taler de paga y construir una compañía cuesta 500 Taler. Si la caja está vacía al final del año, desertan un cuarto de los soldados. La app también muestra el informe de batalla y la clasificación. Todo el texto de la app está en alemán.

An interactive calculator is on the web page: https://apps.schimpf.es/der-monarch/es/rise-to-emperor-war-calculator/
