# Calculadora de tiempo de escaneo de puertos (TCP)

> Introduce puertos o un rango y obtén el tiempo máximo de un escaneo TCP connect. La lista se comprueba contra el límite de 1024 puertos.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/es/port-scan-time-calculator/
- App: Escáner WiFi y herramientas, https://apps.schimpf.es/wifi-manager-and-test-tool/es/index.md
## Cómo se calcula la respuesta

Un escaneo TCP connect intenta abrir una conexión con cada puerto. Pueden pasar tres cosas:

- Abierto: el dispositivo acepta la conexión.
- Rechazado: el dispositivo responde que nada escucha ahí. Es rápido.
- Sin respuesta: un cortafuegos descarta el paquete y el escaneo espera hasta el tiempo límite.

La app comprueba hasta 32 puertos a la vez y espera como máximo 500 ms por puerto. El peor caso es un equipo que no responde en ningún puerto. Entonces el escaneo avanza en tandas de 32 puertos, y cada tanda dura 500 ms:

tiempo máximo = redondeo hacia arriba(puertos / 32) x 0,5 segundos

La app acepta como máximo 1024 puertos por escaneo. Lee puertos sueltos (80), rangos (20-25) y listas (22,80,443), o una mezcla, de 1 a 65 535. Los duplicados cuentan una vez. Se rechaza una lista de más de 1024 puertos, un rango cuyo inicio es mayor que su final y un puerto fuera de 1 a 65 535.

## Ejemplo resuelto

Escaneas los puertos 1-1024 en un dispositivo que descarta todos los paquetes.

- 1024 puertos / 32 a la vez = 32 tandas.
- 32 tandas x 0,5 s = 16 segundos como máximo.

El ajuste Common tiene 24 puertos. Es una sola tanda, así que 0,5 segundos como máximo. Un dispositivo que rechaza los puertos cerrados termina antes que con cualquiera de las dos cifras.

## Lo que la calculadora no hace

- No escanea nada. La pantalla Herramientas de la app ejecuta el escaneo y lista los puertos abiertos.
- El tiempo real depende del dispositivo. Los puertos rechazados responden en milisegundos, y un teléfono lento o una señal WiFi débil añaden retraso.
- Indica el peor caso, así que un escaneo real suele ser más corto.
- Escanea solo tus propios dispositivos y redes. La app está pensada para eso y avisa cuando el destino no es una dirección local.
- En la lista de puertos de red comunes de este sitio verás qué significa cada puerto abierto.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/es/port-scan-time-calculator/
