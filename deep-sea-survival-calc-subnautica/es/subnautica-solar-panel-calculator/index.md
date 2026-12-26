# Calculadora de paneles solares para Subnautica

> Calcula cuántos paneles solares necesita tu base según su profundidad y la luz del día, en Subnautica y Below Zero.

- Web: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-solar-panel-calculator/
- App: Deep Dive Calc: Energía base, https://werkalio.com/deep-sea-survival-calc-subnautica/es/index.md
## Cómo se calcula la respuesta

Un panel produce hasta 0,25 de energía por segundo. La producción baja en línea recta con la profundidad y llega a cero a 250 m en el juego original y a 200 m en Below Zero.

`un panel = 0,25 × (profundidad máxima − profundidad) ÷ profundidad máxima × parte de luz del día`

La calculadora suma lo que gastan tus aparatos, lo divide entre la producción de un panel y redondea hacia arriba a un panel entero.

## Ejemplo resuelto

Tu base en el juego original está a 100 m y tiene un filtro de agua, una sala de escáner escaneando y un cargador de células de energía.

1. Los aparatos gastan 0,85 + 0,50 + 1,25 = 2,60 por segundo.
2. Un panel produce 0,25 × (250 − 100) ÷ 250 = 0,15 por segundo.
3. 2,60 ÷ 0,15 = 17,33, así que necesitas 18 paneles.
4. Producen 18 × 0,15 = 2,70, un excedente de 0,10.

En Below Zero un panel a la misma profundidad produce 0,125, así que necesitas 21. Con un 50 % de luz en el juego original necesitas 35.

## Paneles por aparato con plena luz

| Aparato | Superficie | 100 m, original | 100 m, Below Zero | 200 m, original |
|---|---|---|---|---|
| Cargador de células de energía (1,25) | 5 | 9 | 10 | 25 |
| Filtro de agua (0,85) | 4 | 6 | 7 | 17 |
| Cargador de baterías (0,75) | 3 | 5 | 6 | 15 |
| Sala de escáner (0,50) | 2 | 4 | 4 | 10 |

Cada fila es para ese aparato solo. Con varios aparatos, suma primero los consumos y redondea una vez.

## Lo que no se tiene en cuenta

El resultado vale para la parte de luz del día que introduces. De noche los paneles no aportan nada. La calculadora no calcula cuánta energía almacena tu base para pasar la noche.

Las cifras son las tablas incluidas en Deep Dive Calc (versión de datos 1). Salen de pruebas de la comunidad y pueden cambiar con las actualizaciones del juego. Esta es una herramienta no oficial hecha para aficionados. No está afiliada a Unknown Worlds Entertainment ni a KRAFTON, ni cuenta con su respaldo.

La aplicación para Android (en inglés) permite combinar paneles solares con otras fuentes, guardar varias bases con nombre y poner el excedente o el déficit de una base en la pantalla de inicio. Para combinar fuentes aquí, usa la [calculadora de energía de la base](../subnautica-base-power-calculator/).

An interactive calculator is on the web page: https://werkalio.com/deep-sea-survival-calc-subnautica/es/subnautica-solar-panel-calculator/
