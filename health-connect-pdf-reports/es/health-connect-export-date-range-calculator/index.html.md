# Health Connect: periodo de exportación y límite de 30 días

> Comprueba qué fechas cubre una exportación de Health Connect a PDF y si necesita el permiso de historial. Para 7, 30, 90 días o tus fechas.

- Web: https://apps.schimpf.es/health-connect-pdf-reports/es/health-connect-export-date-range-calculator/
- App: BP: Informe tensión arterial, https://apps.schimpf.es/health-connect-pdf-reports/es/index.md
## Cómo se calcula el periodo

Health Connect deja que una app lea por defecto los últimos 30 días de datos. Los registros más antiguos necesitan el permiso adicional de historial, que concedes una vez en Android.

La calculadora sigue las mismas reglas que la app Health Connect PDF Reports:

- Los periodos predefinidos (7, 30 y 90 días) terminan ayer, así que el informe contiene solo días completos.
- El inicio es la fecha final menos el número de días, más uno.
- Un periodo necesita el permiso de historial cuando su inicio es anterior a hoy menos 30 días.
- Un periodo personalizado usa las fechas que eliges, y el final no puede ser anterior al inicio.

## Ejemplo resuelto

Hoy es 29 de noviembre de 2026.

| Periodo | Desde | Hasta | Días | Permiso de historial |
|---|---|---|---|---|
| 7 días | 22 nov | 28 nov | 7 | No |
| 30 días | 30 oct | 28 nov | 30 | No |
| 90 días | 31 ago | 28 nov | 90 | Sí |

El límite está 30 días antes de hoy, es decir, el 30 de octubre. El periodo predefinido de 30 días empieza el 30 de octubre, justo en el límite, así que funciona sin el permiso adicional. El de 90 días empieza el 31 de agosto y sí lo necesita.

Un periodo personalizado del 15 de octubre al 28 de noviembre también empieza antes del 30 de octubre, así que también necesita el permiso.

## Lo que la calculadora no cubre

La calculadora solo comprueba fechas. La app pide el permiso de historial cuando eliges un periodo que lo necesita, y crea el PDF en tu móvil. Además:

- lee frecuencia cardíaca, tensión arterial y sueño de Health Connect para las fechas elegidas
- muestra una vista previa de las páginas antes de compartir o imprimir
- añade una tendencia de la frecuencia cardíaca en reposo cuando el periodo tiene 14 días o más
- une los registros duplicados cuando dos apps escribieron la misma medición

Solo hay registros de los días en que una app los escribió en Health Connect. Un periodo largo no crea datos que nunca se registraron.

An interactive calculator is on the web page: https://apps.schimpf.es/health-connect-pdf-reports/es/health-connect-export-date-range-calculator/
