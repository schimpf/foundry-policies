# Prueba hidrostática de extintores: calcula el vencimiento

> Calcula la próxima prueba hidrostática (retimbrado) de un extintor según NFPA 10, con el tipo y la fecha de fabricación o de la última prueba.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/hydrostatic-test-fire-extinguisher-due-date/
- App: Inspección de extintores, https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/index.md
## Cómo se calcula la fecha de la prueba hidrostática

La calculadora sigue NFPA 10, Standard for Portable Fire Extinguishers (edición de 2022), tal como lo aplica la app FETag. La próxima prueba es la fecha de partida más el intervalo del tipo.

| Tipo | Intervalo |
|---|---|
| Polvo químico ABC, polvo químico BC, agente limpio, polvo de clase D | 12 años |
| CO2, agua, espuma, agente húmedo (clase K, en España clase F) | 5 años |

- La fecha de partida es la última prueba hidrostática. Si no hay ninguna registrada, se usa la fecha de fabricación.
- Sin ninguna de las dos fechas, no hay resultado.
- Una fecha de partida del 29 de febrero más años completos cae en el 28 de febrero.
- El estado es vencido con menos de 0 días, próximo a vencer de 0 a 30 días y, en otro caso, aún no vence.

## Ejemplo

Un extintor de CO2 se fabricó el 2 de marzo de 2016 y no tiene prueba hidrostática registrada. Hoy es el 29 de noviembre de 2026.

1. El intervalo del CO2 es de 5 años.
2. 2 de marzo de 2016 + 5 años = 2 de marzo de 2021.
3. Del 2 de marzo de 2021 al 29 de noviembre de 2026 hay 2098 días.

La prueba está vencida desde hace 2098 días. Si el cilindro se probó el 10 de junio de 2024, la próxima prueba sería el 10 de junio de 2029 y el resultado sería "aún no vence".

## Lo que la calculadora no hace

- No conoce tus normas locales. La autoridad competente puede exigir un intervalo más corto. En España el RIPCI (Real Decreto 513/2017) puede fijar otros plazos.
- No revisa el cilindro, la presión de prueba ni el registro de la prueba. La prueba la hace un taller.
- Calcula un equipo cada vez y no guarda nada.

FETag guarda en el móvil las fechas de fabricación y de prueba de cada equipo. Calcula cada fecha siguiente según el tipo y muestra primero los equipos vencidos. El escáner QR de extintores abre un equipo desde su código QR o de barras sin cobertura. La app solo registra las fechas de la prueba hidrostática y no tiene lista de verificación para ella. La [calculadora completa de vencimientos](../fire-extinguisher-due-date-calculator/) cubre las cuatro fechas de servicio.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/hydrostatic-test-fire-extinguisher-due-date/
