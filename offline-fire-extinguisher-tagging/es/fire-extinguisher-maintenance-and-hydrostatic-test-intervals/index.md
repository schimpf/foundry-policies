# Inspección de extintores: plazos de revisión y retimbrado

> Plazos de inspección mensual y anual de extintores, mantenimiento de 6 años y prueba hidrostática según NFPA 10, por tipo: ABC, CO2, agua, espuma.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/fire-extinguisher-maintenance-and-hydrostatic-test-intervals/
- App: Inspección de extintores, https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/index.md
## Tabla de plazos de inspección de extintores por tipo

NFPA 10, Standard for Portable Fire Extinguishers (edición de 2022), fija con qué frecuencia cada extintor portátil necesita inspección, mantenimiento y prueba hidrostática (retimbrado). Los plazos dependen del tipo. La tabla recoge los que usa la app.

| Tipo | Inspección mensual | Mantenimiento anual | Mantenimiento de 6 años | Prueba hidrostática |
|---|---|---|---|---|
| Polvo químico ABC | cada 31 días | 12 meses | sí | cada 12 años |
| Polvo químico BC | cada 31 días | 12 meses | sí | cada 12 años |
| Agente limpio | cada 31 días | 12 meses | sí | cada 12 años |
| Polvo para fuegos de metales (clase D) | cada 31 días | 12 meses | no | cada 12 años |
| CO2 | cada 31 días | 12 meses | no | cada 5 años |
| Agua / agua nebulizada | cada 31 días | 12 meses | no | cada 5 años |
| Espuma (AFFF/FFFP) | cada 31 días | 12 meses | no | cada 5 años |
| Agente húmedo (clase K, en España clase F) | cada 31 días | 12 meses | no | cada 5 años |

Fuentes: NFPA 10 (2022), sección 7.2 para la inspección mensual, sección 7.3 para el mantenimiento anual y de 6 años, y sección 8.3 para la prueba hidrostática. Tu autoridad competente puede exigir plazos más cortos. En España el RIPCI (Real Decreto 513/2017) puede fijar otros plazos.

## Qué significa cada plazo

### Inspección mensual de extintores: cada 31 días

Una revisión visual rápida de ubicación, precinto, manómetro, estado y etiqueta. La app cuenta 31 días desde la última fecha mensual.

### Inspección anual de extintores: 12 meses

Una revisión de mantenimiento más completa, con piezas mecánicas, estado del agente extintor, manguera y boquilla. La fecha siguiente es 12 meses después de la última fecha anual. La [lista de verificación](../nfpa-10-monthly-annual-inspection-checklist/) recoge cada punto.

### Mantenimiento de 6 años

Se aplica a los tipos polvo químico ABC, polvo químico BC y agente limpio de la tabla anterior. El extintor se vacía y se examina por dentro. La fecha siguiente es 6 años después del último mantenimiento de 6 años. Si no hay ninguno registrado, la app cuenta 6 años desde la fecha de fabricación.

### Prueba hidrostática: 5 o 12 años

El cilindro se prueba a presión para comprobar que sigue aguantando. La fecha siguiente es el plazo de la prueba después de la última fecha hidrostática. Si no hay ninguna registrada, la app cuenta desde la fecha de fabricación.

## Ejemplo

Un extintor de polvo químico ABC se fabricó el 2 de marzo de 2016. No hay más registros, salvo una revisión mensual el 10 de enero de 2026 y una revisión anual el 15 de junio de 2025.

- **Próxima mensual:** 10 de enero de 2026 más 31 días es el 10 de febrero de 2026.
- **Próxima anual:** 15 de junio de 2025 más 12 meses es el 15 de junio de 2026.
- **Próxima de 6 años:** no hay fecha registrada, así que 2 de marzo de 2016 más 6 años es el 2 de marzo de 2022. Esa fecha quedó muy atrás, así que el equipo está vencido.
- **Próxima prueba hidrostática:** no hay fecha registrada, así que 2 de marzo de 2016 más 12 años es el 2 de marzo de 2028.

Ahora un extintor de CO2 fabricado el 20 de agosto de 2021 sin más fechas. El CO2 no tiene mantenimiento de 6 años, así que esa fila indica no requerido. Su prueba hidrostática es el 20 de agosto de 2021 más 5 años, es decir, el 20 de agosto de 2026.

El cálculo de fechas usa meses y años de calendario. Una fecha que cae en un día que el mes de destino no tiene pasa al último día de ese mes, así que 31 de agosto más 6 meses da el 28 de febrero (o el 29 en año bisiesto).

## Cómo marca la app el estado

Para cada fecha de vencimiento, la app compara la fecha con hoy:

- **Vencido:** la fecha de vencimiento ya pasó.
- **Próximo a vencer:** puntos mensuales a 7 días o menos, todos los demás a 30 días o menos.
- **Correcto:** cualquier fecha posterior.
- **Sin registrar:** no hay fecha desde la que contar.

Un extintor muestra su peor punto. Una última inspección con fallos pesa más que "vencido", y después van vencido, próximo a vencer y correcto. Un equipo sin registros aparece como nuevo.

## Calcúlalo para un extintor

En la [página de la calculadora de vencimientos](../fire-extinguisher-due-date-calculator/) introduces las fechas de un extintor y ves las cuatro fechas siguientes.

## Etiquetado de extintores y vencimientos de toda una instalación

FETag guarda las últimas fechas mensual, anual, de 6 años y de prueba hidrostática de cada extintor y calcula las siguientes según el tipo, con las reglas de arriba. Cada equipo, instalación y cliente aparece como correcto, próximo a vencer o vencido. Envía un aviso al día por instalación, y el widget de la pantalla de inicio muestra el número de equipos vencidos y próximos a vencer y la siguiente instalación que visitar. Solo registra las fechas. No tiene listas de verificación para el mantenimiento de 6 años ni para la prueba hidrostática.
