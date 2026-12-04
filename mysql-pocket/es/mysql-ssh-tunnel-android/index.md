# Conexión SSH MySQL en Android: guía de configuración

> Conecta MySQL o MariaDB por SSH desde el móvil Android: campos del host, claves, saltos, TLS y los errores más habituales con su solución.

- Web: https://apps.schimpf.es/mysql-pocket/es/mysql-ssh-tunnel-android/
- App: MySQL Pocket: Cliente MySQL, https://apps.schimpf.es/mysql-pocket/es/index.md
Una conexión SSH MySQL te permite llegar a una base de datos cerrada a internet. Tu móvil inicia sesión en un servidor SSH, y ese servidor abre la conexión con MySQL por ti. Esta guía muestra cómo configurar con MySQL Pocket un cliente MySQL por SSH en Android, qué significa cada campo y cómo resolver los errores habituales. Para un cliente MariaDB funciona igual.

## Cómo funciona el túnel

1. La app abre una conexión SSH con tu host SSH (puerto 22, salvo que lo cambies).
2. La app abre un puerto local en el propio móvil, ligado solo a 127.0.0.1, con un número que elige Android.
3. SSH reenvía ese puerto local al host y puerto de la base de datos que has indicado.
4. El acceso a MySQL pasa por el puerto reenviado.

Nada fuera del móvil puede usar ese puerto local, porque solo escucha en la dirección de bucle local. El puerto de la base de datos (3306 por defecto) nunca tiene que estar abierto a internet. Solo el puerto SSH.

## Qué necesitas

- Un servidor SSH al que llegues desde el móvil, con un usuario que pueda reenviar puertos.
- La dirección del servidor MySQL o MariaDB tal como la ve el servidor SSH.
- Un usuario y una contraseña de MySQL.
- Una contraseña SSH o una clave privada en formato OpenSSH o PEM (ed25519 o RSA, con o sin frase de paso).

El servidor SSH y la base de datos pueden ser la misma máquina. En ese caso el host de la base de datos suele ser `127.0.0.1`.

## Rellena la conexión

Abre el editor de conexiones, toca **New connection** y rellena las secciones en este orden.

### Server

| Campo | Qué escribir |
|---|---|
| Name | Cualquier etiqueta, por ejemplo "Shop DB" |
| Engine | MySQL o MariaDB |
| Host | La dirección de la base de datos desde el punto de vista del servidor SSH, como `127.0.0.1` o `10.0.0.5` |
| Port | 3306, salvo que tu servidor use otro puerto |
| User, Password | Tu acceso a la base de datos |
| Default database | Opcional. Déjalo vacío para elegir una base de datos después de conectar |

El error más común es escribir aquí la dirección pública del servidor SSH. Si la base de datos está en el propio servidor SSH, usa `127.0.0.1`. Si está en otra máquina de la red privada, usa la dirección privada de esa máquina.

El editor rechaza un host con URL, ruta o espacios, y un host con el puerto detrás (`db.example.com:3306`). Escribe el puerto en el campo Port.

### SSH tunnel

1. Activa **Use SSH tunnel**.
2. Escribe el host SSH, el puerto SSH (22 por defecto) y el usuario SSH.
3. Elige **Password** o **Private key**.
4. Con una clave, pega el texto de la clave en el campo de clave privada. Añade la frase de paso si la clave la tiene.

La app guarda la contraseña SSH, la clave y la frase de paso en el Android Keystore. Tras guardar, los campos muestran "Stored" y quedan vacíos. Déjalos vacíos al editar la conexión para conservar los valores guardados.

### Jump hosts

Si al servidor SSH solo se llega a través de otro servidor, toca **Add jump host**. Cada salto tiene su propia dirección, puerto, usuario y contraseña o clave. La app se conecta a los saltos en el orden mostrado y después al host SSH, y el editor muestra la cadena, por ejemplo `bastion → app-gateway → SSH host`. Un salto debe permitir el reenvío.

### Security

La sección Security ofrece **Off**, **TLS 1.3** y **TLS 1.2+**. Una conexión nueva empieza con TLS 1.2+. Cuando todo el trayecto va dentro de un túnel SSH, puedes desactivar TLS, porque SSH ya cifra el tráfico. El editor avisa de que sin TLS los datos viajan en texto claro si no los lleva un túnel SSH.

## Prueba y guarda

Toca **Test**. Una configuración correcta muestra "Connected" con el motor y la versión del servidor. Si algo falla, el mensaje indica la causa y la solución. Toca **Save** cuando la prueba pase. Si el guardado falla, la app conserva lo que escribiste y dice si falló el Keystore o el almacenamiento.

## Avisos de clave del host

La primera vez que la app se conecta a un servidor SSH, guarda la huella (SHA-256) de su clave. En las conexiones siguientes compara la clave con la guardada. Si difiere, la app se detiene con "SSH host key changed" y muestra la huella nueva. Confía en la clave nueva solo si sabes que el servidor se reinstaló o que se cambiaron sus claves.

## Errores y soluciones

| Mensaje | Causa | Solución |
|---|---|---|
| SSH login failed | El servidor SSH rechazó el usuario, la contraseña, la clave o la frase de paso | Revisa los cuatro. Una frase de paso incorrecta da el mismo mensaje |
| Jump host unreachable | Un servidor anterior de la cadena no respondió | Revisa su dirección y que permita el reenvío |
| Connection refused | Nada escucha en el host y puerto que escribiste, visto desde el servidor SSH | Revisa el campo Host, el puerto y que MySQL esté en marcha |
| Connection timed out | Un cortafuegos descarta el tráfico | Abre el puerto SSH para la red de tu móvil |
| Host not allowed | MySQL no acepta tu usuario desde la dirección de la que llega la conexión | Crea el usuario para `'%'` o para la dirección del servidor SSH |
| Login failed | Usuario o contraseña de la base de datos incorrectos | Revisa ambos |

Con "Host not allowed", la base de datos ve la dirección del servidor SSH como origen de la conexión. Un usuario creado como `'app'@'10.0.0.5'` funciona cuando 10.0.0.5 es el servidor SSH. MySQL informa de esto como error 1130, y de una contraseña incorrecta como error 1045 (MySQL 8.4 Reference Manual, "Error Messages Reference").

## Usa el túnel con widgets

Los widgets de la pantalla de inicio y la actualización en segundo plano usan los mismos ajustes de conexión, así que un widget sobre una base de datos tras un túnel funciona. La app abre el túnel cuando una actualización lo necesita. La app lee las credenciales SSH del Keystore sin pedirlas, incluso cuando la conexión tiene bloqueo biométrico.

MySQL Pocket incluye el túnel SSH en la versión básica, junto con 2 conexiones, 1 widget y 3 informes.
