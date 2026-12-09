# Escalada suave o fuerte: calculadora de recordatorio

> Comprueba si un recordatorio insistente suave o fuerte suena fuerte antes de que venza tu tarea. Indica el intervalo y cuánto puede esperar.

- Web: https://apps.schimpf.es/persistent-reminder-pro/es/gentle-or-strong-escalating-reminder-calculator/
- App: Recordatorio Persistente App, https://apps.schimpf.es/persistent-reminder-pro/es/index.md
Un recordatorio que sube de nivel acorta el intervalo entre avisos y suena más fuerte cuanto más tiempo lo ignoras. Suave y Fuerte siguen la misma idea a distinta velocidad. La calculadora muestra cuándo llega cada modo al aviso fuerte, para que compares ese momento con el tiempo que puede esperar tu tarea.

## Cómo se calcula

Los dos modos usan el intervalo como intervalo base, más un intervalo medio y un intervalo de un quinto. Ningún intervalo baja de 60 segundos.

- Suave: tres avisos suaves con el intervalo base, tres avisos normales con el intervalo medio y después avisos fuertes con el intervalo de un quinto.
- Fuerte: un aviso normal con el intervalo base, dos con el intervalo medio y después avisos fuertes con el intervalo de un quinto.

El paso fuerte empieza cuando se suman los intervalos anteriores. En Suave son 3 x base + 3 x medio. En Fuerte son base + 2 x medio. La calculadora compara ese tiempo con el límite que escribes y cuenta los avisos que suenan antes del límite.

## Ejemplo

Una factura vence hoy y hay que hacer una llamada en menos de 30 minutos. El intervalo es de 10 minutos.

- Intervalos en Suave: 10, 10, 10, 5, 5, 5 minutos. El paso fuerte empieza en el minuto 45 (30 + 15). Suenan tres avisos antes del minuto 30.
- Intervalos en Fuerte: 10, 5, 5 minutos. El paso fuerte empieza en el minuto 20. Suenan ocho avisos antes del minuto 30.

Aquí encaja mejor Fuerte, porque Suave solo se vuelve fuerte cuando ya pasaron los 30 minutos. Para una tarea que puede esperar 90 minutos, los dos modos llegan a tiempo al aviso fuerte, y Suave ofrece un comienzo más tranquilo.

## Qué no incluye la calculadora

- Supone que ignoras todos los avisos. Hecho, Posponer o Detener paran la repetición en cualquiera de los dos modos.
- No aplica las horas de silencio, que pueden retener un aviso hasta que termina la ventana.
- No sabe si tu móvil entrega la alarma a tiempo. La app tiene una pantalla de Fiabilidad para permisos, alarmas exactas y ajustes de batería, y el editor dibuja los pasos de cada recordatorio antes de guardar.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/es/gentle-or-strong-escalating-reminder-calculator/
