# Cálculo de fugas de refrigerante: tasa y fórmula

> Calcula la tasa de fugas anual con las libras añadidas, la carga completa y los días desde la última carga, con límites de la EPA y ejemplos.

- Web: https://werkalio.com/refrigerant-recovery-log/es/refrigerant-leak-rate-calculator/
- App: Registro de refrigerante: HVAC, https://werkalio.com/refrigerant-recovery-log/es/index.md
La tasa de fugas convierte una recarga en un porcentaje anual de la carga completa del equipo. Así puedes comparar una carga pequeña a los dos meses con una mayor al cabo de un año, y medir las dos contra un límite.

## Calculadora

An interactive calculator is on the web page: https://werkalio.com/refrigerant-recovery-log/es/refrigerant-leak-rate-calculator/

La calculadora hace las mismas cuentas que la app Refrigerant Recovery Log y sigue las normas de la EPA de Estados Unidos. Trabaja en libras (1 kg = 2,2046 lb). Es una ayuda y no decide si cumples la norma. Comprueba cada resultado con el texto vigente. No aplica el Reglamento (UE) 2024/573 de gases fluorados, vigente en España.

## La fórmula

Es el método de anualización de las normas de la EPA (40 CFR 84.102 para HFC y sustitutos, 40 CFR 82.152 para refrigerantes que agotan la capa de ozono):

**Tasa de fugas % = (libras añadidas ÷ carga completa) × (365 ÷ días) × 100**

- **Libras añadidas** es lo que has cargado en esta visita.
- **Carga completa** es toda la carga de refrigerante del equipo, en libras.
- **Días** son los días desde la última carga de refrigerante, con un máximo de 365.

Dos detalles coinciden con cómo trata la app los casos límite. Si no hay ninguna carga anterior, usa 365 días. Si la anterior fue el mismo día, usa 1 día, así que nunca divide entre cero.

Las normas también permiten un método de media móvil. Esta calculadora y la app usan solo el de anualización. Ninguna de las dos ajusta por variación estacional ni por otras cargas que la norma permita excluir.

## Límites federales de EE. UU. por tipo de equipo

| Categoría de equipo | Límite | Se muestra cercano desde |
|---|---|---|
| Climatización de confort | 10 % | 8 % |
| Refrigeración comercial | 20 % | 16 % |
| Refrigeración de procesos industriales | 30 % | 24 % |

Los límites vienen de 40 CFR 84.106 y 40 CFR 82.157. La columna de cercano no forma parte de ninguna norma. Es un aviso temprano al 80 % del límite.

La norma actúa cuando la tasa **supera** el límite. La app y esta calculadora ya marcan como superado una tasa **igual** al límite, que es la lectura más prudente.

## Qué equipos están incluidos

Depende del refrigerante.

- **HFC y sustitutos con un GWP superior a 53** (como R-410A, R-404A, R-32 o R-454B): 40 CFR 84.106 se aplica desde el 1 de enero de 2026 a equipos con una carga completa de **15 lb** (unos 6,8 kg) **o más**. No se aplica al aire acondicionado ni a las bombas de calor residenciales y de pequeño comercio.
- **Refrigerantes que agotan la capa de ozono** (como R-22 o R-12): 40 CFR 82.157 se aplica a equipos con una carga completa de **50 lb** (unos 22,7 kg) **o más**.

La app aplica la prueba de 15 lb y GWP superior a 53 a todos los refrigerantes de su lista, incluidos R-22 y R-12, y no pregunta por el subsector. Por eso puede marcar un equipo que la norma federal de reparación de fugas no cubre. Las normas estatales o locales pueden ser más estrictas.

## Ejemplos resueltos

### Equipo de cubierta recargado dos veces

Un equipo de climatización de confort tiene 40 lb (unos 18,1 kg) de R-410A. Añades 2 lb (unos 0,9 kg) y la última carga fue hace 90 días.

2 ÷ 40 × 365 ÷ 90 × 100 = alrededor del **20 %**, por encima del límite del 10 %.

Las mismas 2 lb sin ninguna carga en el último año dan un **5,0 %**.

### Central frigorífica comercial

Una instalación de refrigeración comercial tiene 120 lb (unos 54,4 kg) de R-404A. Añades 6 lb (unos 2,7 kg), 150 días después de la última carga.

6 ÷ 120 × 365 ÷ 150 × 100 = alrededor del **12,2 %**, por debajo del límite del 20 %.

## Qué hacer cuando la tasa supera el límite

Según 40 CFR 84.106 y 82.157, el propietario u operador debe en general reparar la fuga en 30 días, o en 120 días si hace falta parar un proceso industrial, y después verificar la reparación con pruebas. Pueden seguir inspecciones de fugas. Hay prórrogas y alternativas, así que lee la sección que corresponde a tu equipo.

Un equipo que pierde el 125 % o más de su carga completa en un año natural también debe notificarse a la EPA antes del 1 de marzo del año siguiente. La app no suma este total anual por ti.

## Guarda los datos de cada tasa

La tasa depende de las fechas y los pesos que anotas. Registra cada carga, también las pequeñas, con la fecha y el equipo. Consulta [qué anotar en un registro de refrigerante](../refrigerant-recovery-log/).

## Tasas de fuga en Refrigerant Recovery Log

Refrigerant Recovery Log es una app para Android para técnicos de climatización y refrigeración. Anotas una vez la categoría, el refrigerante y la carga completa de cada equipo. Cuando registras una carga, la app busca la anterior de ese equipo y muestra la tasa antes de guardar. La pestaña Alertas lista los equipos que están cerca de su límite o lo superan. La app trabaja en libras y guarda los registros en tu teléfono.

Es una app privada, no está afiliada a la EPA ni cuenta con su aprobación, y no certifica el cumplimiento.
