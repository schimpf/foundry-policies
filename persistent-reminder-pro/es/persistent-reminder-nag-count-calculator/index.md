# Recordatorio persistente: cuántos avisos da, calculadora

> Calcula cuántas veces insiste un recordatorio persistente en la primera hora o en otro plazo, con escalada Constante, Suave y Fuerte.

- Web: https://apps.schimpf.es/persistent-reminder-pro/es/persistent-reminder-nag-count-calculator/
- App: Recordatorio Persistente App, https://apps.schimpf.es/persistent-reminder-pro/es/index.md
Un recordatorio persistente se repite hasta que pulsas Hecho, Posponer o Detener. Cuántas veces se repite depende del intervalo y del modo de escalada. La calculadora cuenta los avisos que suenan antes de un momento que eliges, por ejemplo los primeros 60 minutos.

## Cómo se cuenta

El primer aviso suena en el minuto 0. Después de cada aviso, la app espera un intervalo y hace sonar el siguiente. El intervalo sale del tiempo de repetición (el intervalo base):

- Constante: todos los intervalos son iguales al intervalo base.
- Suave: intervalo base para los avisos 1 a 3, la mitad del intervalo base para los avisos 4 a 6, un quinto del intervalo base desde el aviso 7.
- Fuerte: intervalo base tras el aviso 1, la mitad del intervalo base tras los avisos 2 y 3, un quinto del intervalo base desde el aviso 4.
- Ningún intervalo baja de 60 segundos.

La calculadora suma intervalos hasta pasar el tiempo que escribiste. Cuenta cada aviso que empieza antes de ese momento. Los avisos con el intervalo de un quinto son los fuertes.

## Ejemplo

Programas un recordatorio de medicación con un intervalo de 10 minutos y lo ignoras durante 60 minutos.

| Modo | Avisos antes del minuto 60 | Avisos fuertes |
|---|---|---|
| Constante | 6 | 0 |
| Suave | 14 | 8 |
| Fuerte | 23 | 20 |

Suave suena en los minutos 0, 10, 20, 30, 35, 40, 45, 47, 49 y así hasta el 59. Los seis primeros son suaves o normales, los otros ocho son fuertes. Fuerte suena en 0, 10 y 15, y luego cada 2 minutos del minuto 20 al 58.

## Qué no incluye la calculadora

- Supone que ignoras todos los avisos. Hecho, Posponer o Detener paran la repetición en la app.
- Ignora las horas de silencio. Un aviso que cae dentro de la ventana espera hasta que termina. La [calculadora de horas de silencio](../quiet-hours-persistent-reminder-calculator/) muestra ese caso.
- No sabe si tu móvil retrasa una alarma. La pantalla de Fiabilidad de la app revisa el permiso de notificaciones, las alarmas exactas, la optimización de batería y el canal de notificaciones, y el registro de avisos perdidos indica el motivo cuando un aviso llega tarde.

An interactive calculator is on the web page: https://apps.schimpf.es/persistent-reminder-pro/es/persistent-reminder-nag-count-calculator/
