# Registro de mantenimiento de maquinaria: qué anotar

> Qué campos necesita un registro de mantenimiento de maquinaria, un ejemplo, cómo fijar intervalos y cómo llevar el historial de mantenimiento.

- Web: https://werkalio.com/equipment-maintenance-manager/es/equipment-maintenance-log/
- App: Mantenimiento de Maquinaria, https://werkalio.com/equipment-maintenance-manager/es/index.md
Un registro de mantenimiento de maquinaria es un historial por máquina que muestra qué se hizo, cuándo, con qué lectura del contador, quién lo hizo y cuánto costó. Puedes llevarlo en un cuaderno, en una hoja de cálculo o en una app. Los campos de abajo sirven en los tres.

## Anota la máquina una vez

Apunta estos datos cuando la máquina entre en tu parque, para no repetirlos en cada entrada:

- Un nombre que use tu gente, como «Cortacésped 2» o «Miniexcavadora»
- Tipo y número de serie
- Qué contador tiene: horómetro (horas), kilómetros o ninguno
- La lectura actual del contador
- Dónde está y quién es responsable de ella

## Qué necesita cada entrada

| Campo | Ejemplo | Para qué sirve |
|---|---|---|
| Fecha | 14 de abril de 2026 | Los intervalos por fecha cuentan desde aquí |
| Tipo | Mantenimiento, reparación o inspección | Separa el trabajo planificado de las averías |
| Trabajo hecho | Cambio de aceite de motor y filtro | La siguiente persona sabe qué se hizo |
| Lectura del contador | 438 h | Los intervalos por horas o kilómetros cuentan desde aquí |
| Piezas | 1 filtro de aceite, 2 l de aceite | Evita buscar otra vez las referencias |
| Coste | 46,50 € | Muestra qué máquina sale cara de mantener |
| Hecho por | Iniciales o nombre | Alguien a quien preguntar |
| Notas y fotos | «La correa izquierda está agrietada», recibo | Prueba y seguimiento |

Escribe la entrada junto a la máquina. A un cambio de aceite anotado de memoria el viernes le suele faltar la lectura, y entonces el siguiente mantenimiento por horas no tiene punto de partida.

## Fija un intervalo para cada tarea periódica

Toma los intervalos del manual del fabricante para tu modelo exacto. Cada tarea puede vencer por fecha, por contador o por lo que llegue primero. Un compresor que se usa poco puede llegar a su fecha mucho antes que a sus horas, y un cortacésped en temporada de siega llega antes a las horas.

De cada tarea, apunta el intervalo y cuándo se hizo por última vez. El siguiente vencimiento es:

- Próxima lectura = lectura en el último mantenimiento + intervalo en horas o kilómetros
- Próxima fecha = fecha del último mantenimiento + intervalo en días

Si el aceite se cambió a las 400 h y se repite cada 50 h, vence a las 450 h. A las 438 h te quedan 12 horas.

## Que el historial de mantenimiento siga siendo útil

- Lleva un historial por máquina. En una sola lista para todo el parque cuesta buscar cuando un comprador o la aseguradora pregunta por una excavadora concreta.
- Anota también las reparaciones, además del mantenimiento preventivo, para que se vea una avería que se repite.
- Cuando se cambie un contador o vuelva a cero, apúntalo, o las lecturas posteriores parecerán erróneas. La [guía del registro de horómetro](../hour-meter-log/) muestra las cuentas.
- Revisa los vencimientos un día fijo de la semana.

Algunas máquinas están además sujetas a inspecciones obligatorias, como la ITV de ciertos remolques, y las normas dependen del país y del tipo de equipo. Un registro de mantenimiento no las sustituye.

## El registro en la app Mantenimiento de Maquinaria

Mantenimiento de Maquinaria es una app para Android que lleva este registro para cada máquina. Escaneas una etiqueta QR o un código de barras que ya tenga, tocas «Anotar mantenimiento», marcas los trabajos hechos y escribes la lectura del contador. Las piezas, el coste, la foto del recibo y las notas son opcionales. Las entradas se guardan primero en el móvil, así que puedes anotar sin cobertura, y se suben al servidor de la app cuando hay conexión.

La pantalla de inicio cuenta las máquinas vencidas, las que vencen pronto y las que están al día. En cada plan eliges fecha, contador o lo que llegue primero. El contador puede contar horas o kilómetros (la app no tiene ajuste para millas).

Puedes crear el historial en PDF de una máquina con fecha, tipo, trabajo, contador, coste y quién lo hizo, exportar todos los mantenimientos en CSV e importar tu lista de máquinas desde un CSV con las columnas name, category, serial, location, meter_unit, meter_value y notes.

Sin la suscripción Pro, la app admite hasta 3 máquinas y una persona, y un plan termina cuando anotas su trabajo. Pro admite hasta 100 máquinas, planes que se repiten después de cada mantenimiento y la sincronización para tu equipo.

Los intervalos y las instrucciones los pones tú o el fabricante. La app no garantiza la seguridad ni el cumplimiento normativo.
