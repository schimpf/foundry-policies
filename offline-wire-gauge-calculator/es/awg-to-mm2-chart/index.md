# Tabla AWG a mm²: calibre de cable AWG y calculadora

> Convierte AWG a mm² con una tabla de calibre de cable AWG: área, sección métrica siguiente y resistencia del cobre, más calculadora y ejemplo.

- Web: https://apps.schimpf.es/offline-wire-gauge-calculator/es/awg-to-mm2-chart/
- App: Wire Gauge: Calibre de cable, https://apps.schimpf.es/offline-wire-gauge-calculator/es/index.md
Un calibre AWG es una posición en una escala. Cuanto mayor es el número, más fino es el cable. Esta página ofrece una tabla de conversión de 18 AWG a 250 kcmil, la fórmula que hay detrás y una calculadora pequeña para cualquier calibre.

## Tabla AWG a mm² (cobre)

La columna "Sección métrica siguiente" es la sección métrica estándar más pequeña que es al menos tan grande como el cable AWG. Solo empareja tamaños y no dimensiona un circuito.

| AWG | Área (mm²) | Sección métrica siguiente (mm²) | Ω/km | Ω por 1000 ft |
|---|---|---|---|---|
| 18 | 0,823 | 1 | 20,9 | 6,39 |
| 16 | 1,31 | 1,5 | 13,2 | 4,02 |
| 14 | 2,08 | 2,5 | 8,29 | 2,53 |
| 12 | 3,31 | 4 | 5,21 | 1,59 |
| 10 | 5,26 | 6 | 3,28 | 0,999 |
| 8 | 8,37 | 10 | 2,06 | 0,628 |
| 6 | 13,3 | 16 | 1,30 | 0,395 |
| 4 | 21,2 | 25 | 0,815 | 0,248 |
| 2 | 33,6 | 35 | 0,513 | 0,156 |
| 1/0 | 53,5 | 70 | 0,322 | 0,0983 |
| 2/0 | 67,4 | 70 | 0,256 | 0,0779 |
| 3/0 | 85,0 | 95 | 0,203 | 0,0618 |
| 4/0 | 107 | 120 | 0,161 | 0,0490 |
| 250 kcmil | 127 | 150 | 0,136 | 0,0415 |

La resistencia es para un conductor macizo de cobre a 20 °C. El aluminio tiene cerca de 1,64 veces la resistencia del cobre con el mismo calibre, porque su conductividad es el 61 % de la del cobre.

## Cómo funciona el AWG

Cada paso hacia abajo en el número AWG hace el cable más grueso. Cada 6 pasos el diámetro se reduce a la mitad aproximadamente, y cada 3 pasos el área se duplica aproximadamente. Eso permite algunas comprobaciones rápidas de cabeza:

- 10 AWG tiene unos 5,3 mm². Tres pasos más grueso (7 AWG) tendría unos 10,6 mm², el doble de área.
- Pasar de 12 AWG a 6 AWG multiplica el área aproximadamente por cuatro (de 3,31 a 13,3 mm²).
- Los calibres por encima de 4/0 se dan en kcmil. Un kcmil son 0,5067 mm².

## La fórmula

El diámetro AWG se define con una progresión geométrica entre 36 AWG y 0000 (4/0) AWG. La norma ASTM B258, *Standard Specification for Standard Nominal Diameters and Cross-Sectional Areas of AWG Sizes of Solid Round Wires Used as Electrical Conductors*, la usa.

1. Diámetro en mm: d = 0,127 × 92^((36 − n) / 39), donde n es el número de calibre. Usa n = 0 para 1/0, −1 para 2/0, −2 para 3/0 y −3 para 4/0.
2. Área en mm²: A = π / 4 × d².
3. Para calibres en kcmil: A = kcmil × 0,5067.
4. Resistencia en Ω/km: ρ / A × 1000, con ρ = 1/58 Ω·mm²/m para cobre recocido (100 % IACS, International Annealed Copper Standard) y ρ = (1/58) / 0,61 para aluminio (61 % IACS).
5. Ω por 1000 ft = Ω/km × 0,3048.

### Ejemplo resuelto: 10 AWG de cobre

1. n = 10, así que d = 0,127 × 92^(26 / 39) = 0,127 × 92^0,6667 = 0,127 × 20,38 = 2,588 mm.
2. A = π / 4 × 2,588² = 5,26 mm².
3. Resistencia = (1 / 58) / 5,26 × 1000 = 3,28 Ω/km.
4. En pies: 3,277 × 0,3048 = 0,999 Ω por 1000 ft.
5. La sección métrica más pequeña igual o superior a 5,26 mm² es 6 mm².

## Secciones métricas

La columna "Sección métrica siguiente" usa las secciones nominales de IEC 60228, *Conductors of insulated cables*. Son 0,5; 0,75; 1; 1,5; 2,5; 4; 6; 10; 16; 25; 35; 50; 70; 95; 120; 150; 185; 240; 300; 400; 500; 630; 800 y 1000 mm². Los tamaños AWG y métricos rara vez coinciden exactamente, así que cambiar un cable suele significar redondear hacia arriba a la siguiente sección métrica. Comprueba por separado la intensidad admisible del cable métrico. El área sola no da la ampacidad, porque el aislamiento, el método de instalación y la temperatura ambiente la modifican.

## Calculadora de calibre de cable: convierte cualquier calibre

An interactive calculator is on the web page: https://apps.schimpf.es/offline-wire-gauge-calculator/es/awg-to-mm2-chart/

## Límites de esta tabla

- La tabla muestra un conductor macizo. Los conductores flexibles tienen la misma área nominal, pero un diámetro exterior algo mayor y una resistencia algo más alta.
- La resistencia es a 20 °C. La resistencia del cobre sube cerca de un 0,39 % por °C, así que un cable a 75 °C tiene cerca de un 22 % más de resistencia.
- Los cálculos de caída de tensión de la NEC usan los valores de resistencia de NFPA 70, capítulo 9, tabla 8 (edición 2023), que son para otra temperatura y para conductores sin recubrimiento. Difieren un poco de las cifras de arriba. Esta página no reproduce tablas de la NEC.

## Calculadora AWG y calculadora NEC en la app

Offline Wire Gauge Calculator tiene esta tabla integrada en "Reference", para cobre y aluminio, en mm² y en Ω por km y por 1000 ft. Funciona sin cobertura. La misma app es una calculadora AWG que dimensiona el cable por ampacidad NEC (tabla 310.16), caída de tensión y reglas del interruptor, con la NEC 2023 como edición predeterminada. Para un tendido de 12 V o 24 V, consulta la [guía de calibre de cable y caída de tensión a 12V](../12v-wire-size-voltage-drop/). Cada resultado muestra qué límite fijó el calibre y de qué tabla y edición de la NEC procede. Los resultados son estimaciones. Verifícalos con la normativa local y la autoridad competente.
