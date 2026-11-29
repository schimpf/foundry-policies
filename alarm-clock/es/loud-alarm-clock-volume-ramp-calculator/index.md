# Calculadora de volumen creciente de una alarma fuerte

> Mira qué volumen tiene tu alarma a los 5, 10 o 30 segundos. Elige una subida para una alarma fuerte que despierte a dormilones sin sobresalto.

- Web: https://apps.schimpf.es/alarm-clock/es/loud-alarm-clock-volume-ramp-calculator/
- App: Alarma para dormilones, https://apps.schimpf.es/alarm-clock/es/index.md
Una rampa hace que la alarma empiece baja y suba hasta el volumen máximo. Una rampa corta va bien para una alarma fuerte para dormilones. Una rampa larga despierta con más suavidad a quien tiene el sueño ligero. La calculadora muestra el volumen en cualquier segundo.

## Cómo se calcula el resultado

Alarm Clock usa esta regla, con el tiempo de la rampa en segundos:

- Progreso = segundos desde el inicio ÷ tiempo de la rampa, limitado entre 0 y 1.
- Nivel lineal = 0,1 + 0,9 × progreso.
- Volumen = nivel lineal al cuadrado.

El cuadrado hace que la subida coincida con cómo oye el oído la intensidad. El inicio es el 1 % (0,1 al cuadrado) y el final es el 100 % del canal de alarma. Con una rampa de 0, empieza al 100 %. La rampa puede ir de 0 a 120 segundos, y por defecto son 30.

Para saber cuándo se alcanza una parte del volumen, calcula la raíz cuadrada de esa parte, réstale 0,1, divide entre 0,9 y multiplica por el tiempo de la rampa.

## Ejemplo resuelto

Una rampa de 30 segundos, comprobada a los 10 segundos:

1. Progreso = 10 ÷ 30 = 0,33.
2. Nivel lineal = 0,1 + 0,9 × 0,33 = 0,4.
3. Volumen = 0,4 × 0,4 = 0,16, es decir, el 16 %.

| Segundos | Volumen |
| --- | --- |
| 0 | 1 % |
| 7,5 | 11 % |
| 15 | 30 % |
| 22,5 | 60 % |
| 30 | 100 % |

La mitad del volumen llega a los 20,2 segundos y el 90 % a los 28,3 segundos.

## Lo que la calculadora no incluye

Los porcentajes se refieren al canal de alarma. Lo fuerte que la oyes depende además del volumen que fijes en Android para ese canal, del altavoz y del tono.

Alarm Clock suena por el canal de alarma, así que suena en modo silencio. Puedes elegir un tono incluido, un tono del sistema o tu propio archivo de audio, y añadir vibración o estroboscopio con la linterna en cada alarma. Si aun así sigues dormido, añade una misión para despertar, como matemáticas o un código QR, que mantiene la alarma sonando hasta que la completes.

An interactive calculator is on the web page: https://apps.schimpf.es/alarm-clock/es/loud-alarm-clock-volume-ramp-calculator/
