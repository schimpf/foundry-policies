# Registro de custodia: verificador de hash CSV (SHA-256)

> Comprueba si un CSV exportado de tu registro de custodia sigue coincidiendo con la línea SHA-256 impresa en él. Pega el archivo y compara el hash.

- Web: https://apps.schimpf.es/co-parent-exchange-log/es/custody-log-hash-checker/
- App: Exchange Log: Custodia, https://apps.schimpf.es/co-parent-exchange-log/es/index.md
## Cómo funciona la comprobación

Cada exportación CSV del registro de custodia de Exchange Log termina con líneas de comentario que empiezan por #. Una de ellas dice Body SHA-256 seguido de 64 caracteres hexadecimales. Ese valor es el hash SHA-256 de todo el texto que hay encima de la primera línea que empieza por # Range.

El verificador repite los mismos pasos en tu navegador:

- Corta el texto pegado en la primera línea que empieza por # Range.
- Calcula el hash de todo lo que hay encima de esa línea, con la fila de cabecera y el último salto de línea.
- Lee la línea Body SHA-256, o el hash que escribas en el segundo campo, y compara ambos.

El informe PDF imprime el mismo hash de los registros, así que puedes copiarlo del PDF para comprobar un CSV del mismo periodo.

Nada sale de la página. Un script de la página calcula el hash en local.

## Ejemplo resuelto

SHA-256 está definido en NIST FIPS 180-4 (Secure Hash Standard, 2015). El vector de prueba de ese documento son las tres letras abc, cuyo hash es:

ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad

Si cambias una letra, cambia todo el valor. En un CSV, si una fila pasa de 12 minutos de retraso a 21, el Body SHA-256 es otro y el verificador muestra una discrepancia.

El texto de ejemplo es una muestra corta sin línea Body SHA-256, así que el resultado muestra el hash calculado e indica que no se comparó nada. Pega una exportación real para obtener una coincidencia o una discrepancia.

## Qué significa una coincidencia

Una coincidencia muestra que el texto que hay encima de la línea # Range es el mismo que la app calculó al crear el archivo. Los programas de hojas de cálculo que vuelven a guardar un CSV suelen cambiar comillas, fechas o saltos de línea, y eso también produce una discrepancia. Comprueba el archivo antes de abrirlo en uno de ellos.

## Lo que la calculadora no incluye

La calculadora no comprueba el último eslabón de la cadena. En la app, cada revisión guardada de cada apunte está enlazada con la anterior, y la app puede verificar toda esa cadena contra los apuntes y las fotos guardados. La exportación incluye además ese último eslabón en una línea # Chain head, que el verificador no comprueba.

An interactive calculator is on the web page: https://apps.schimpf.es/co-parent-exchange-log/es/custody-log-hash-checker/
