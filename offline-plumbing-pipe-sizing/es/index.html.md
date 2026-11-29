# Dimensionar tuberías agua

> Dimensionar tuberías agua: WSFU a GPM, curva de Hunter y pérdida por fricción

- app para Android, Gerrit Schimpf
- Web: https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/
- Google Play: https://play.google.com/store/apps/details?id=es.schimpf.offlineplumbingpipesizing&hl=es
- Privacidad: https://apps.schimpf.es/offline-plumbing-pipe-sizing/privacy/
- Tools
- Contacto: apps@schimpf.es
- EN: https://apps.schimpf.es/offline-plumbing-pipe-sizing/index.md
- DE: https://apps.schimpf.es/offline-plumbing-pipe-sizing/de/index.md

## Acerca de la app

Fontaneros, aprendices y presupuestadores pueden dimensionar tuberías de agua con esta app. Introduce el total de WSFU o el caudal en GPM, elige el material y lee el diámetro más pequeño que mantiene la velocidad por debajo del límite.

Ejemplo: 24 WSFU con cisterna equivalen a 21,1 GPM. En cobre tipo L con un límite de 8 fps en agua fría, 1 pulgada circula a 8,20 fps y supera el límite. 1-1/4 pulgada circula a 5,39 fps con 4,96 psi de pérdida por fricción cada 100 ft. Con 60 ft de tubo recto, la pérdida es de 2,98 psi.

## Funciones

### Wsfu a gpm

La app pasa de WSFU a GPM con la curva de Hunter, de dominio público. Eliges cisterna o fluxómetro. Si ya conoces el caudal, introduce los GPM directamente.

### Dimensionar tuberías de agua con ipc y upc

- IPC y UPC, ediciones 2024 y 2021
- En cada resultado, los números de sección del método, la curva de Hunter, el límite de velocidad y el valor C
- El UPC se calcula con el método del Apéndice A (curva de Hunter más velocidad)
- Un aviso cuando el diámetro queda por debajo de un mínimo del código, como una acometida de 3/4 pulgada
- Unidades de fixture WSFU y diámetros de 1/2 a 4 pulgadas

### Pérdida por fricción

- Calculadora Hazen-Williams con valores C de 130 para cobre y 150 para plástico, en psi por cada 100 ft
- Una tabla con todos los diámetros, su velocidad en fps y su pérdida. Los que superan el límite llevan icono y texto
- Pérdida total en psi cuando introduces una longitud (tubo recto, sin accesorios)
- El límite de velocidad viene del código o de la guía del fabricante, que la app marca como no código
- Agua fría o caliente cambia el límite por defecto, por ejemplo 8 fps en frío y 5 fps en caliente para cobre
- Puedes cambiar el límite y volver al valor por defecto

### Materiales

- Incluidos: cobre tipo L y PEX (CTS, SDR 9)
- Con Pro: cobre tipo K y M, CPVC (CTS), PEX-AL-PEX y PE-RT
- Cada material usa sus diámetros interiores publicados

### Trabajos guardados (PRO)

Pon nombre a un trabajo y fija el código, la edición y el tipo de descarga una sola vez. Añade un tramo por cada recorrido de tubería, con su material, temperatura, límite de velocidad y longitud. La pérdida por fricción se muestra por tramo. No hay total del trabajo. Pro se compra en Google Play y después funciona sin conexión.

### Widget

Un widget en la pantalla de inicio muestra tu último cálculo: diámetro, material, GPM, velocidad, pérdida, código y edición. Nunca muestra nombres de trabajos.

### Privacidad

La app no tiene cuenta, ni analítica, ni permiso de internet. Tu último resultado y tus trabajos se quedan en el teléfono y no entran en la copia de seguridad en la nube.

### Conviene saber

- Solo unidades de EE. UU. (GPM, psi, pies, pulgadas). La app está en inglés
- Los valores se calculan con datos de dominio público y diámetros interiores publicados. Pueden diferir un poco de las tablas impresas del código
- No incluye accesorios, contadores, desnivel, presión de red ni enmiendas locales
- Es una herramienta de consulta. No sustituye al código vigente ni a la autoridad competente

## Capturas

- [result](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-1.png)
- [size-table](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-2.png)
- [calculator](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-3.png)
- [settings](https://apps.schimpf.es/offline-plumbing-pipe-sizing/screen-4.png)

## Guías

- [Dimensionar tuberías agua: tabla de cobre y PEX en GPM](https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/copper-and-pex-pipe-size-chart-gpm/index.md): Dimensionar tuberías de agua con cobre tipo L y PEX, de 1/2 a 4 pulgadas: GPM máximo a 5 y 8 fps, diámetros interiores y un ejemplo.
- [Calculadora Hazen-Williams: pérdida por fricción](https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/hazen-williams-friction-loss-formula/index.md): Calculadora Hazen-Williams para dimensionar tuberías de agua: fórmula en psi por 100 ft, valores C del cobre y el PEX y un ejemplo paso a paso.
- [WSFU a GPM: curva de Hunter y dimensionar tuberías](https://apps.schimpf.es/offline-plumbing-pipe-sizing/es/wsfu-to-gpm-conversion-chart/index.md): Tabla de WSFU a GPM para dimensionar tuberías de agua: valores de la curva de Hunter con cisterna y fluxómetro, y un ejemplo resuelto a mano.

## Preguntas frecuentes

### ¿Qué calcula la app?

Pasa de WSFU a GPM con la curva de Hunter (cisterna o fluxómetro) y calcula el diámetro de tuberías de agua de 1/2 a 4 pulgadas. Cada resultado muestra el diámetro más pequeño dentro del límite de velocidad, la velocidad en fps y la pérdida por fricción de Hazen-Williams en psi por 100 ft, con los números de sección del IPC o del UPC.

### ¿Qué no hace la app?

No incluye accesorios, contadores, desnivel, presión de red, enmiendas locales ni el dimensionado de desagües y ventilación. No impone los tamaños mínimos del código, como 3/4 de pulgada para una acometida, y muestra un aviso en su lugar.

### ¿Necesita internet y dónde se quedan mis datos?

La app no tiene permiso de internet, ni cuenta, ni analítica. Tu último resultado y tus trabajos guardados se quedan en el teléfono y no entran en la copia de seguridad en la nube.

### ¿Qué es gratis y qué requiere una compra?

La calculadora de un tramo, el cobre tipo L, el PEX, el IPC y el UPC (2024 y 2021) y el widget son gratis. La compra única de Pro en Google Play añade trabajos guardados con varios tramos y cinco materiales más: cobre tipo K y M, CPVC (CTS), PEX-AL-PEX y PE-RT.

### ¿Qué versiones de Android y qué unidades admite?

Funciona desde Android 8.0 (API 26) en teléfonos y tabletas. La app está en inglés y usa solo unidades de EE. UU. (GPM, psi, pies, pulgadas).
