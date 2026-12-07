# Inventario del hogar: seguridad de la contraseña del ZIP

> Comprueba la contraseña de la exportación cifrada de tu inventario para seguro y mira qué valoración le da Home Inventory Claims.

- Web: https://apps.schimpf.es/home-inventory-claims/es/zip-password-strength-checker/
- App: Kept: Inventario para seguro, https://apps.schimpf.es/home-inventory-claims/es/index.md
## Cómo se valora la contraseña

La app protege la exportación en ZIP cifrado de tu inventario para reclamaciones con una contraseña que eliges tú. Aplica estas reglas:

- La contraseña necesita al menos 10 caracteres y se escribe dos veces, idéntica. Las más cortas se rechazan.
- Se empieza con 1 punto (débil).
- +1 si usa al menos 2 tipos de caracteres y al menos 6 caracteres distintos.
- +1 si usa al menos 3 tipos de caracteres, o tiene 16 caracteres o más.
- +1 si usa al menos 3 tipos de caracteres, tiene al menos 14 caracteres y al menos 10 caracteres distintos.

Los tipos de caracteres son minúsculas, mayúsculas, dígitos y símbolos. Los niveles son débil (1), aceptable (2), buena (3) y fuerte (4).

## Ejemplo resuelto

| Contraseña | Longitud | Tipos | Caracteres distintos | Valoración |
|---|---|---|---|---|
| kitchenbox | 10 | 1 | 10 | Débil |
| kitchen2024 | 11 | 2 | 10 | Aceptable |
| Maple#Tree2024 | 14 | 4 | 11 | Fuerte |

"kitchenbox" solo recibe el punto de partida. "kitchen2024" suma un punto por tener dos tipos y al menos 6 caracteres distintos. "Maple#Tree2024" cumple las tres condiciones.

## Lo que el comprobador no hace

- La valoración cuenta la longitud y los tipos de caracteres. No comprueba palabras ni nombres comunes, así que una frase larga de palabras del diccionario puede salir como fuerte. Una frase de paso aleatoria es más difícil de adivinar.
- Esta página funciona en tu navegador y no envía nada a ningún sitio. Aun así, prueba una contraseña parecida en vez de la real.
- Una contraseña perdida no se puede recuperar. La app te avisa al exportar. Apunta la contraseña y guárdala aparte del archivo.
- La app también te recuerda copiar la exportación fuera del dispositivo y la comparte con el menú de compartir de Android.

An interactive calculator is on the web page: https://apps.schimpf.es/home-inventory-claims/es/zip-password-strength-checker/
