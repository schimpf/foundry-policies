# Calculadora RPM torno, velocidad de corte y avance

> Calcula las rpm y la velocidad de avance al tornear con el diámetro, la velocidad de corte y el avance por vuelta, con límite de cabezal y Ra.

- Web: https://werkalio.com/cnc-lathe-calculator/es/lathe-speeds-and-feeds-calculator/
- App: Calculadora Torno CNC, https://werkalio.com/cnc-lathe-calculator/es/index.md
El fabricante de la plaquita da una velocidad de corte, pero la máquina pide revoluciones. La misma velocidad de corte necesita más vueltas en un diámetro pequeño que en uno grande, hasta que el cabezal no puede girar más rápido.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/es/lathe-speeds-and-feeds-calculator/

## Cómo se calcula

| Valor | Fórmula métrica |
|---|---|
| Velocidad de giro | rpm = Vc × 1000 ÷ (π × D) |
| Velocidad de avance | mm/min = rpm × f |
| Velocidad de corte alcanzada | Vc = π × D × rpm ÷ 1000 |
| Diámetro donde empieza el límite | D = Vc × 1000 ÷ (π × límite de rpm) |
| Rugosidad teórica | Ra = f² ÷ (32 × r) × 1000 |

Vc está en m/min, D y el radio de punta r en mm, f en mm por vuelta y Ra en µm. En pulgadas, la primera fórmula es rpm = SFM × 12 ÷ (π × D).

Si la velocidad necesaria supera el límite de tu cabezal, el avance se calcula con el límite y se muestra la velocidad de corte que realmente se alcanza.

## Ejemplo resuelto

Acero al carbono C45 (F-114, 1045), diámetro 20 mm, radio de punta 0,8 mm, límite del cabezal 3000 rpm. El material rellena el centro de sus rangos: 200 m/min y 0,25 mm/rev.

1. Velocidad necesaria: 200 × 1000 ÷ (π × 20) = 3183 rpm
2. Está por encima del límite, así que pon 3000 rpm
3. Velocidad de avance: 3000 × 0,25 = 750 mm/min
4. Velocidad de corte alcanzada: π × 20 × 3000 ÷ 1000 = 188 m/min
5. Diámetro límite: 200 × 1000 ÷ (π × 3000) = 21,221 mm
6. Ra: 0,25² ÷ (32 × 0,8) × 1000 = 2,44 µm

Con velocidad de corte constante (G96), pon un límite de giro (G50 en muchos controles Fanuc, LIMS en Siemens). Por debajo del diámetro límite la velocidad de corte baja.

## Sobre los valores de los materiales

Los rangos son valores de partida para metal duro recubierto en torneado general, ordenados en la app por los grupos de materiales ISO 513. Los datos del fabricante de tu plaquita van primero. Las herramientas de acero rápido (HSS) necesitan velocidades mucho más bajas.

La calculadora no comprueba la profundidad de pasada, la potencia del cabezal, la vibración, la sujeción de la pieza ni la vida de la herramienta.

## En la app

La app CNC Lathe Calculator para Android hace el mismo cálculo para 31 materiales. Puedes cambiar sus rangos, añadir tus materiales y copiar los resultados. Con la compra Pro puedes guardar trabajos y herramientas.

Para ver qué avance cumple el acabado del plano, usa la [calculadora de avance según la rugosidad](../surface-finish-feed-calculator/).
