# Calculadora de rugosidad, avance en torno según Ra

> Calcula el avance máximo por vuelta que cumple la Ra del plano con tu radio de punta, o comprueba la Ra del avance que piensas usar.

- Web: https://werkalio.com/cnc-lathe-calculator/es/surface-finish-feed-calculator/
- App: Calculadora Torno CNC, https://werkalio.com/cnc-lathe-calculator/es/index.md
Al tornear, la punta redondeada de la plaquita deja un fino surco en espiral. Un avance mayor separa más los surcos y hace la superficie más rugosa. Un radio de punta mayor los hace menos profundos.

An interactive calculator is on the web page: https://werkalio.com/cnc-lathe-calculator/es/surface-finish-feed-calculator/

## Cómo se calcula

La estimación habitual de la rugosidad teórica es:

Ra ≈ f² ÷ (32 × r) × 1000

Ra está en µm, el avance f en mm por vuelta y el radio de punta r en mm. Despejando el avance:

f = √(Ra × 32 × r ÷ 1000)

En pulgadas, la calculadora convierte a métrico, aplica la misma fórmula y convierte de vuelta (1 µm = 39,37 µin).

## Ejemplo resuelto

El plano pide Ra 1,6 µm y la plaquita tiene un radio de punta de 0,8 mm.

1. 1,6 × 32 × 0,8 ÷ 1000 = 0,04096
2. √0,04096 = 0,2024, así que el avance no debe pasar de 0,202 mm/rev

Un avance previsto de 0,25 mm/rev daría 0,25² ÷ (32 × 0,8) × 1000 = 2,44 µm, más rugoso de lo pedido.

## Comparación de radios de punta

Avance máximo para Ra 1,6 µm:

| Radio de punta | Avance |
|---|---|
| 0,2 mm | 0,101 mm/rev |
| 0,4 mm | 0,143 mm/rev |
| 0,8 mm | 0,202 mm/rev |
| 1,2 mm | 0,247 mm/rev |

Un radio mayor permite más avance, pero también empuja más contra la pieza y puede causar vibración en piezas esbeltas.

## Lo que la estimación no tiene en cuenta

El acabado real depende también de la plaquita, la máquina y el material. El filo de aportación, la vibración, el desgaste de la herramienta y el refrigerante pueden dejarlo más rugoso de lo calculado. Las plaquitas wiper siguen otras reglas. Mide la primera pieza y baja el avance si hace falta.

La fórmula es solo para Ra. No convierte a Rz.

## En la app

La app CNC Lathe Calculator para Android muestra la estimación de Ra junto a las rpm y la velocidad de avance, a partir del avance y el radio de punta que introduces. También tiene rangos de velocidad de corte y avance para 31 materiales. Para ajustar el cabezal, usa la [calculadora de velocidad de corte y avance](../lathe-speeds-and-feeds-calculator/).
