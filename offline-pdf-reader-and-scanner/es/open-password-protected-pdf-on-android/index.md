# Abrir PDF con contraseña en Android: lector PDF privado

> Por qué un PDF pide contraseña, en qué versiones de Android lo abre este lector PDF privado y qué diferencia hay entre las dos contraseñas.

- Web: https://apps.schimpf.es/offline-pdf-reader-and-scanner/es/open-password-protected-pdf-on-android/
- App: Lector y escáner PDF, https://apps.schimpf.es/offline-pdf-reader-and-scanner/es/index.md
Tocas un PDF y te pide una contraseña, o no se abre. Que un lector PDF privado pueda abrirlo depende de la contraseña y de tu versión de Android. Esta página explica las dos cosas.

## Dos tipos de contraseña en un PDF

La especificación PDF (ISO 32000-1:2008, sección 7.6, e ISO 32000-2:2020 para PDF 2.0) define dos contraseñas:

| Contraseña | Qué hace |
| --- | --- |
| **Contraseña de usuario (apertura)** | Hace falta para abrir el archivo y leerlo. |
| **Contraseña de propietario (permisos)** | Pone límites, como no imprimir o no copiar. El archivo se abre sin ella. |

Un lector solo pide contraseña cuando el archivo tiene una contraseña de usuario. La eligió quien lo envió. No se puede leer desde el archivo, y la app no puede recuperar una contraseña perdida.

## Qué versiones de Android abren un PDF con contraseña

En Offline PDF reader and scanner, la respuesta depende del motor PDF del sistema:

| Versión de Android | PDF con contraseña |
| --- | --- |
| Android 15 (API 35) y posteriores | Se abre después de escribir la contraseña |
| Android 14 (API 34) y anteriores | No se admite. La app muestra un mensaje. |

En versiones anteriores la app muestra «Los PDF con contraseña requieren Android 15» y explica que el dispositivo no puede abrirlos.

## Cómo abrirlo en Android 15 o posterior

1. Abre el PDF desde tus archivos, un adjunto de correo o una app en la nube. Usa **Abrir con** y elige la app, o selecciónalo desde dentro de la app.
2. Un cuadro de diálogo dice **Se necesita contraseña**.
3. Escribe la contraseña y toca **Abrir**.
4. Si es incorrecta, la app dice **Contraseña incorrecta**. Inténtalo de nuevo.

Las contraseñas distinguen mayúsculas y minúsculas. Comprueba si hay un espacio al final cuando la hayas copiado de un mensaje.

## Si no tienes la contraseña

- Pregunta a quien lo envió. Los bancos, las empresas y las administraciones suelen usar una regla fija, como la fecha de nacimiento o el número de DNI. El correo o la carta normalmente dice cuál. En las nóminas en PDF, la contraseña suele ser el DNI o el NIF.
- No busques programas para descifrar contraseñas de archivos que no son tuyos. Muchos no son seguros, y abrir el archivo protegido de otra persona puede ser ilegal.
- Si el archivo es tuyo y perdiste la contraseña, la fuente original (por ejemplo la banca online de tu banco) normalmente puede darte una copia nueva.

## Si falla en una versión anterior de Android

Tienes tres opciones:

1. Actualiza el móvil a Android 15 si el fabricante lo ofrece.
2. Abre el archivo en un ordenador, donde la mayoría de los lectores PDF aceptan una contraseña.
3. Pide a quien lo envió una copia sin contraseña de usuario, si el contenido no es delicado.

## Qué más funciona con el archivo abierto

- Desplazamiento vertical continuo y continuar en la última página.
- El índice, si el archivo lo tiene.
- La búsqueda de texto, si el PDF tiene capa de texto. Si es un escaneo, el reconocimiento de texto (Pro) le añade una.
- Las páginas nocturnas, que invierten los colores de la página para leer a oscuras.

La app guarda dónde lo dejaste, así que puedes volver más tarde. La lista de recientes solo recuerda dónde está el PDF. La app no sube ni cambia el original, y puedes borrar la lista de recientes en Ajustes.

## Privacidad de los archivos protegidos

La apertura ocurre en el dispositivo. La app no tiene permiso de internet, así que ni el archivo ni la contraseña que escribes se envían a ningún sitio.

## Preguntas

### ¿Por qué el mismo PDF se abre en mi navegador pero no aquí?

Algunos navegadores y lectores de escritorio traen su propio motor PDF. En Android, la app usa el motor del sistema, que admite contraseñas desde Android 15.

### ¿La contraseña de propietario me impide leer?

No. Un archivo con solo contraseña de propietario se abre sin pedirla. Los límites afectan a acciones como imprimir.

### ¿La app quita la contraseña?

No. Solo abre el archivo para que puedas leerlo.

## Pruébalo

Offline PDF reader and scanner es un lector y escáner PDF privado. Abre un PDF protegido y escribe la contraseña.
