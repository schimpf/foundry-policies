# Calculadora de vencimiento de extintores: NFPA 10

> Calcula cuándo vence la inspección de extintores: revisión mensual, mantenimiento anual y de 6 años y prueba hidrostática según NFPA 10.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/fire-extinguisher-due-date-calculator/
- App: Inspección de extintores, https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/index.md
## Calcula las próximas fechas de servicio

Elige el tipo de extintor e introduce las fechas que tengas. Deja un campo vacío si no hay registro. La calculadora usa las mismas reglas que la app y sigue NFPA 10, Standard for Portable Fire Extinguishers (edición de 2022).

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/fire-extinguisher-due-date-calculator/

## Fórmulas de la inspección mensual y anual de extintores

Cada fecha siguiente parte de la última fecha registrada.

| Punto | Próxima fecha | ¿Usa la fecha de fabricación si falta el registro? |
|---|---|---|
| Mensual | última revisión mensual + 31 días | no |
| Anual | último mantenimiento anual + 12 meses | no |
| Mantenimiento de 6 años | último mantenimiento de 6 años + 6 años | sí |
| Prueba hidrostática | última prueba hidrostática + 5 o 12 años | sí |

- El mantenimiento de 6 años se aplica a los extintores de polvo químico ABC, polvo químico BC y agente limpio. Para los demás tipos la fila indica "no requerido".
- El intervalo de la prueba hidrostática (retimbrado) es de 12 años para ABC, BC, agente limpio y polvo de clase D, y de 5 años para CO2, agua, espuma y agente húmedo (clase K, en España clase F).
- La fecha mensual y la anual no tienen alternativa. Sin última revisión mensual o anual, el resultado es "sin registrar".

La lista completa por tipo está en la [tabla de plazos](../fire-extinguisher-maintenance-and-hydrostatic-test-intervals/).

## Cómo se fija el estado

La calculadora cuenta los días entre hoy y la fecha de vencimiento.

- **Vencido:** quedan menos de 0 días.
- **Próximo a vencer:** de 0 a 7 días en la revisión mensual, de 0 a 30 días en los demás puntos.
- **Correcto:** más días que eso.

## Ejemplo

Un extintor de agua se fabricó el 14 de mayo de 2019. La última revisión mensual fue el 1 de noviembre de 2026, el último mantenimiento anual el 20 de diciembre de 2025 y no hay prueba hidrostática registrada. Hoy es el 27 de noviembre de 2026.

1. **Mensual:** 1 de noviembre de 2026 + 31 días = 2 de diciembre de 2026. Faltan 5 días, así que está próximo a vencer (7 días o menos).
2. **Anual:** 20 de diciembre de 2025 + 12 meses = 20 de diciembre de 2026. Faltan 23 días, así que está próximo a vencer (30 días o menos).
3. **6 años:** el agua no lo necesita, así que no requerido.
4. **Prueba hidrostática:** no hay fecha, así que 14 de mayo de 2019 + 5 años = 14 de mayo de 2024. Esa fecha ya pasó, por lo que está vencida desde hace 927 días.

El equipo aparece como vencido porque la prueba hidrostática está vencida y "vencido" pesa más que "próximo a vencer".

## Casos especiales

- **Fin de mes:** 31 de agosto + 6 meses da el último día del mes de destino, el 28 de febrero o el 29 en año bisiesto. Un 29 de febrero + 1 año da el 28 de febrero.
- **Inspección con fallos:** en la app, una última inspección con fallos pesa más que "vencido" en el estado del extintor. La calculadora solo muestra fechas.
- **Normas locales más estrictas:** la autoridad competente puede exigir plazos más cortos. Aplica el más corto. En España el RIPCI (Real Decreto 513/2017) puede fijar otros plazos, y la app calcula según NFPA 10.

## Etiquetado de extintores y vencimientos de toda una instalación

Escribir fechas en una calculadora sirve para un extintor. En una instalación con 40 extintores, FETag guarda las fechas en el móvil, calcula cada fecha siguiente según el tipo con estas fórmulas y muestra primero los equipos vencidos. El escáner QR de extintores abre un equipo al escanear el código QR o de barras de su etiqueta. Funciona sin cobertura y sin cuenta. Sin Pro la app admite 25 extintores, así que una instalación de 40 necesita Pro.

La [lista de verificación NFPA 10](../nfpa-10-monthly-annual-inspection-checklist/) describe las inspecciones mensual y anual que actualizan estas fechas.
