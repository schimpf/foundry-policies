# Inventario de cilindros de refrigerante: tara y neto

> Cómo controlar cada cilindro de recuperación por ID, tara y peso neto, cuadrar el registro con la báscula y no mezclar refrigerantes.

- Web: https://werkalio.com/refrigerant-recovery-log/es/refrigerant-cylinder-inventory/
- App: Registro de refrigerante: HVAC, https://werkalio.com/refrigerant-recovery-log/es/index.md
Un inventario de cilindros te dice qué hay en cada cilindro de la furgoneta y del taller sin tener que pesarlos todos antes. También te permite comprobar que los kilos de tu registro de refrigerante coinciden con los kilos que hay en los cilindros.

## Los tres pesos

| Peso | Significado |
|---|---|
| Tara (TW) | El cilindro vacío, como está grabado en él |
| Bruto | Lo que marca la báscula ahora |
| Neto | El refrigerante que hay dentro, es decir, bruto menos tara |

Un cilindro con 7,50 kg de tara grabada que marca 11,30 kg en la báscula contiene 3,80 kg de refrigerante.

## Qué anotar de cada cilindro

- **ID del cilindro**, igual que en su etiqueta
- **Refrigerante**
- **Tara**
- **Contenido neto** cuando empiezas a controlarlo
- **Estado**, por ejemplo en uso, lleno, vacío o retirado

Después, en cada trabajo en el que uses el cilindro, anota la fecha, el equipo, los kilos que entran y los que salen.

## Cómo llevar el peso neto al día

**Neto actual = neto inicial + kg recuperados en él − kg añadidos desde él**

| Operación | Cambio | Neto en el cilindro |
|---|---|---|
| Inicio, cilindro vacío | | 0,00 kg |
| Recuperado en el trabajo 1 | +2,80 kg | 2,80 kg |
| Recuperado en el trabajo 2 | +2,00 kg | 4,80 kg |
| Cargado de nuevo en el trabajo 3 | −0,90 kg | 3,90 kg |

Un total negativo significa que falta algo o hay un error, como una recuperación sin anotar, un ID de cilindro equivocado o un peso inicial incorrecto.

## Cuadrar con la báscula

Pesa el cilindro con regularidad y siempre antes de enviarlo fuera. Resta la tara y compara con el neto calculado.

En el ejemplo, el registro dice 3,90 kg. Si la báscula marca 11,30 kg con 7,50 kg de tara, el contenido real es de 3,80 kg. Las diferencias pequeñas pueden venir de pérdidas en las mangueras o de la precisión de la báscula. Las grandes conviene rastrearlas antes de que se te olviden los trabajos. Anota la fecha y la lectura cuando corrijas la cifra.

## No mezcles refrigerantes

Recupera cada refrigerante solo en un cilindro usado para ese refrigerante. Un gas mezclado puede ser rechazado por el gestor o costar más de tratar. Etiqueta bien los cilindros y comprueba el ID y el refrigerante antes de conectar.

## Límites de llenado y estado del cilindro

El peso neto calculado es un dato contable y no sirve como control de seguridad. Un cilindro de recuperación no se debe sobrellenar. El máximo seguro depende de la capacidad de agua del cilindro y de la densidad del refrigerante. Sigue las instrucciones del fabricante y la normativa sobre botellas de gas a presión, incluidas las fechas de revisión. Pesa siempre mientras llenas.

## Une el inventario con tu registro de trabajos

El ID del cilindro en cada trabajo es lo que une los dos registros. Permite seguir el contenido de un cilindro hasta cada equipo. Para los demás datos que conviene anotar, consulta [el registro de refrigerante](../refrigerant-recovery-log/). Los kilos cargados desde un cilindro en un equipo cuentan también para su [tasa de fugas](../refrigerant-leak-rate-calculator/).

Los registros del refrigerante enviado a regenerar o destruir van aparte. En Estados Unidos, 40 CFR 82.156(a)(3) pide, al desmontar equipos, la cantidad, el destinatario y la fecha, conservados 3 años. En España se aplican otras normas, entre ellas el Reglamento (UE) 2024/573 de gases fluorados.

## Inventario de cilindros en Refrigerant Recovery Log

Refrigerant Recovery Log es una app para Android que guarda la lista de cilindros junto a tu registro de trabajos:

- Añade cada cilindro una vez con su ID, refrigerante, tara y contenido neto actual
- Cada trabajo que anotas actualiza el peso neto del cilindro
- Después de pesar, usa Volver a pesar para poner el neto en lo que marca la báscula
- Aparece un aviso si el cilindro de un trabajo contiene otro refrigerante
- Estado en uso, lleno, vacío o retirado

Los pesos están en libras (1 kg = 2,2046 lb). La app no calcula límites de llenado, no controla las fechas de revisión ni anota envíos a un gestor, así que lleva eso aparte.
