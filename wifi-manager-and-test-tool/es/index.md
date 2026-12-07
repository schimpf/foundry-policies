# Escáner WiFi y herramientas

> Descubre quién está en tu WiFi. Ping, traceroute, DNS y puertos.

- app para Android, Gerrit Schimpf
- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/es/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.wifimanagerandtesttool&hl=es
- Privacidad: https://apps.schimpf.es/wifi-manager-and-test-tool/privacy/
- Tools
- Contacto: apps@schimpf.es
- EN: https://apps.schimpf.es/wifi-manager-and-test-tool/index.md
- DE: https://apps.schimpf.es/wifi-manager-and-test-tool/de/index.md

## Acerca de la app

¿Quién está en mi WiFi? ¿Por qué va lenta? Escáner WiFi y herramientas te ayuda a averiguarlo y guarda los resultados en tu teléfono.

## Funciones

### Dispositivos de tu red

- Escanea tu red doméstica y mira todos los dispositivos que responden
- Los nombres vienen de mDNS, UPnP/SSDP, NetBIOS y tu router, además de una base de datos de fabricantes integrada
- Pon tus propios nombres a los dispositivos y márcalos como de confianza o sospechosos
- Los dispositivos vistos por primera vez se señalan, para que los desconocidos destaquen
- Busca, filtra y ordena la lista

### Herramientas de red

- Ping con gráfico de latencia. Si se bloquea ICMP, la app usa una comprobación TCP
- Traceroute
- Consulta DNS: registros A, AAAA y PTR inverso
- Escaneo de puertos con ajustes predefinidos o tus propios puertos, hasta 1024 por ejecución
- Las herramientas apuntan por defecto a tu red local. Las direcciones públicas piden confirmación antes

### Información wifi

- Nombre de red, intensidad de señal, banda, canal, velocidad de enlace y estándar WiFi
- Tu dirección IP, puerta de enlace, servidor DNS y subred

### Widget de pantalla de inicio

- Número de dispositivos y hora del último escaneo de un vistazo

### Pro (UNA COMPRA DENTRO DE LA APP)

El escaneo, los nombres, las marcas de confianza, la información WiFi y todas las herramientas funcionan sin comprar nada. Puedes restaurar Pro en cualquier dispositivo con la misma cuenta de Google.

- Alertas de dispositivos nuevos al conectarte al WiFi y cada 15 minutos aproximadamente
- Historial de dispositivos: mira cuándo estuvo conectado cada uno
- Exporta informes en CSV o PDF, donde tú elijas

### Privacidad

- Sin cuenta, sin anuncios, sin analíticas, sin seguimiento
- Las listas de dispositivos se quedan en tu teléfono y no entran en la copia de seguridad en la nube
- No se sube nada. Solo se contacta con Google Play, para gestionar la compra de Pro
- Las exportaciones solo se hacen cuando las pides, en el lugar que elijas
- En Ajustes puedes borrar todos los datos

### Límites

Funciona en modo claro y oscuro, en teléfonos y tabletas, con TalkBack. Escanea solo redes y equipos que tengas permiso para probar.

- Escanea redes IPv4 /24, como 192.168.1.0/24. Sin IPv6. No está pensada para redes de trabajo
- Android 10 y posteriores ocultan las direcciones MAC a las apps, así que los dispositivos se reconocen por el nombre cuando es posible. Los que usan MAC aleatoria pueden aparecer como nuevos al reconectarse
- Las comprobaciones en segundo plano se hacen cada 15 minutos o más tarde. El ahorro de batería y algunos fabricantes pueden retrasarlas o detenerlas, y un dispositivo que entra y sale entre dos comprobaciones puede pasar desapercibido
- El nombre del WiFi requiere el permiso de ubicación. Es una norma de Android. La app no usa ni guarda tu ubicación

## Capturas

- [Devices](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-1.png)
- [Ping](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-2.png)
- [Ports](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-3.png)
- [WiFi](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-4.png)
- [Alerts](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-5.png)
- [Settings](https://apps.schimpf.es/wifi-manager-and-test-tool/screen-6.png)

## Calculadoras

- [¿Mi ping es bueno, regular o malo?](https://apps.schimpf.es/wifi-manager-and-test-tool/es/ping-test-results-calculator/index.md): Calculadora de ping: ¿es bueno mi ping? Resultados en ms
- [¿Cuánto tardará mi escaneo de puertos?](https://apps.schimpf.es/wifi-manager-and-test-tool/es/port-scan-time-calculator/index.md): Calculadora de tiempo de escaneo de puertos (TCP)
- [¿Cuántos dispositivos caben en mi subred y qué bloque se escanea?](https://apps.schimpf.es/wifi-manager-and-test-tool/es/subnet-mask-and-cidr-calculator/index.md): Calculadora de máscara de subred y CIDR para tu red

## Guías

- [Lista de puertos de red comunes y qué significan](https://apps.schimpf.es/wifi-manager-and-test-tool/es/common-network-ports-list/index.md): Lista de puertos TCP comunes en redes domésticas, para qué sirve cada servicio y cómo ver qué puertos tiene abiertos un dispositivo de tu red.
- [Canales WiFi y frecuencias: tabla (2,4, 5 y 6 GHz)](https://apps.schimpf.es/wifi-manager-and-test-tool/es/wifi-channel-and-frequency-chart/index.md): Convierte una frecuencia WiFi en MHz a su número de canal, con tabla para 2,4, 5 y 6 GHz y consejos para elegir el mejor canal.
- [Tabla de intensidad de señal WiFi (dBm y calidad)](https://apps.schimpf.es/wifi-manager-and-test-tool/es/wifi-signal-strength-chart/index.md): Qué significan los valores dBm del WiFi, de -30 a -100 dBm. Tabla, consulta rápida y qué hacer cuando la señal es débil.

## Preguntas frecuentes

### ¿Qué hace la app?

Escanea tu red doméstica y lista cada dispositivo que responde, con nombres y fabricantes cuando los encuentra. También incluye ping, traceroute, consulta DNS, un escaneo de hasta 1024 puertos por ejecución y una pantalla de información WiFi con señal, banda, canal y velocidad de enlace.

### ¿Qué no hace la app?

Escanea redes IPv4 /24, como 192.168.1.0/24, y no admite IPv6. No está pensada para redes de trabajo, no bloquea dispositivos y no cambia nada en tu router.

### ¿Dónde se quedan mis datos?

Las listas de dispositivos, los nombres y el historial se quedan en tu teléfono y no entran en la copia de seguridad en la nube. No hay cuenta, anuncios ni analíticas. Solo se contacta con Google Play, para gestionar la compra de Pro, y en Ajustes puedes borrar todos los datos.

### ¿Qué requiere una compra?

El escaneo, los nombres, las marcas de confianza, la información WiFi y todas las herramientas son gratis. Las alertas de dispositivos nuevos, el historial y la exportación en CSV o PDF forman parte de Pro, una única compra dentro de la app que puedes restaurar con la misma cuenta de Google.

### ¿Qué versiones de Android admite?

Android 8 (API 26) y posteriores. Android 10 y posteriores ocultan las direcciones MAC a las apps, así que la app reconoce los dispositivos por el nombre cuando es posible, y uno con MAC aleatoria puede aparecer como nuevo al reconectarse.

### ¿Por qué pide el permiso de ubicación?

Android lo exige para que una app pueda leer el nombre del WiFi. La app no usa ni guarda tu ubicación y funciona sin el permiso, solo que sin el nombre de la red.
