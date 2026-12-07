# Calculadora de máscara de subred y CIDR para tu red

> Introduce una dirección IPv4 y el prefijo y obtén la máscara, los hosts útiles y el bloque que cubre un escaneo de la LAN. Para redes de /16 a /30.

- Web: https://apps.schimpf.es/wifi-manager-and-test-tool/es/subnet-mask-and-cidr-calculator/
- App: Escáner WiFi y herramientas, https://apps.schimpf.es/wifi-manager-and-test-tool/es/index.md
## Cómo se calcula la respuesta

El prefijo es el número de bits fijos de la dirección. Un /24 fija 24 bits y deja 8 para hosts, así que el bloque tiene 2^8 = 256 direcciones. Dos están reservadas: la dirección de red (la primera) y la de difusión o broadcast (la última). Quedan 254 direcciones de host utilizables.

La máscara sale del prefijo. Un /24 es 255.255.255.0. Un /22 es 255.255.252.0. La dirección de red es la IP con los bits de host a cero.

La app escanea redes IPv4 de /16 a /30. Un prefijo fuera de ese rango se rechaza. Una red mayor que un /20 (4094 hosts) no se escanea entera. La app escanea el bloque /20 que contiene la dirección del teléfono, de modo que un escaneo dura menos de un minuto.

La calculadora aplica las mismas reglas. También indica si la dirección está en un rango privado: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, loopback o enlace local 169.254.0.0/16 (RFC 1918 y RFC 3927). Muchos routers de operador en España reparten direcciones de 192.168.1.0/24.

## Ejemplo resuelto

Tu teléfono tiene 10.0.20.5 en una red /16 (255.255.0.0).

- Un /16 tiene 65 536 direcciones, de las cuales 65 534 son utilizables.
- Es mayor que un /20, así que el prefijo de escaneo pasa a /20.
- Máscara del /20: 255.255.240.0. El tercer octeto 20 se enmascara a 16 (20 AND 240), así que el bloque es 10.0.16.0/20.
- El escaneo cubre 4094 hosts, de 10.0.16.1 a 10.0.31.254.

Un dispositivo en 10.0.40.9 de la misma red /16 queda fuera de ese bloque y no aparece.

## Lo que la calculadora no hace

- No mira tu red. La app descubre qué dispositivos responden con un barrido de ping, lee los nombres por mDNS, SSDP y NetBIOS y busca el fabricante en una lista integrada.
- Las redes domésticas casi siempre son un /24, así que la regla del bloque rara vez importa en casa.
- IPv6 y los prefijos fuera de /16 a /30 no los cubre ni la app ni esta página.
- No muestra qué direcciones están en uso. La lista de dispositivos de la app sí, con nombres y marcas de confianza o sospechoso.

An interactive calculator is on the web page: https://apps.schimpf.es/wifi-manager-and-test-tool/es/subnet-mask-and-cidr-calculator/
