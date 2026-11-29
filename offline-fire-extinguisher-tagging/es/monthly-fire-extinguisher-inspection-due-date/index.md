# Inspección mensual de extintores: ¿está vencida?

> ¿Está vencida la inspección mensual de extintores? NFPA 10 fija un máximo de 31 días entre inspecciones, así que el cálculo suma 31 días.

- Web: https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/monthly-fire-extinguisher-inspection-due-date/
- App: Inspección de extintores, https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/index.md
## Cómo se calcula la fecha de la inspección mensual

NFPA 10, Standard for Portable Fire Extinguishers (edición de 2022), pide una inspección mensual a intervalos que no superen los 31 días. La app FETag usa la misma regla, y esta calculadora también.

- Próxima fecha = última inspección mensual + 31 días.
- Vencido significa que quedan menos de 0 días.
- Próximo a vencer significa que quedan de 0 a 7 días.
- Con más de 7 días restantes, aún no vence.

No hay alternativa. Sin una inspección mensual registrada, el resultado es "sin registrar".

## Ejemplo

La última inspección mensual de un equipo fue el 1 de noviembre de 2026. Hoy es el 29 de noviembre de 2026.

1. 1 de noviembre de 2026 + 31 días = 2 de diciembre de 2026.
2. Del 29 de noviembre al 2 de diciembre hay 3 días.

La inspección está próxima a vencer, en 3 días. El 3 de diciembre el mismo equipo estaría vencido desde hace 1 día.

## Lo que la calculadora no hace

- No dice qué hay que revisar. La [lista de verificación NFPA 10](../nfpa-10-monthly-annual-inspection-checklist/) recoge los puntos mensuales y anuales.
- No mira las demás fechas. El mantenimiento anual, el de 6 años y la prueba hidrostática siguen su propio reloj.
- Calcula un equipo cada vez y no guarda nada.

En FETag, cada inspección mensual de extintores es una lista con correcto o fallo por punto. Un fallo necesita un motivo, y cada inspección admite hasta 3 fotos. La fecha siguiente sale de la última fecha mensual con la regla de 31 días. Los avisos y el widget de la pantalla de inicio cuentan los equipos vencidos por instalación, sin necesidad de cobertura.

An interactive calculator is on the web page: https://apps.schimpf.es/offline-fire-extinguisher-tagging/es/monthly-fire-extinguisher-inspection-due-date/
