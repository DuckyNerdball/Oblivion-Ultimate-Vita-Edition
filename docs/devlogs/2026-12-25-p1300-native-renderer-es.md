# 25 de diciembre de 2026 — Oblivion: Ultimate Vita Edition — Comienza el renderizado nativo (p1300)

*Compilación de desarrollo interna p1300 · No es una nueva versión pública · Sin fecha anunciada*

[Volver al proyecto](../languages/ES.md) · [Diario anterior](2026-12-22-p1126-p1143-development-update-es.md) · [Diario siguiente](2026-12-30-end-of-december-es.md)

[English](2026-12-25-p1300-native-renderer.md) · [Deutsch](2026-12-25-p1300-native-renderer-de.md) · [Français](2026-12-25-p1300-native-renderer-fr.md) · [Italiano](2026-12-25-p1300-native-renderer-it.md) · [Español](2026-12-25-p1300-native-renderer-es.md)

## ¿Qué significa esto para el jugador?

- **Qué ha mejorado:** La misma tienda sin personajes visibles pasó de unos 24 a 58 FPS a resolución completa en una Vita real. Algunas habitaciones funcionan con mucha más fluidez.
- **Qué falta por mejorar:** Los personajes aún ralentizan el juego, algunos ángulos en primera persona dejan la habitación negra y los exteriores siguen usando el renderizador antiguo.
- **Disponibilidad:** Es una prueba de desarrollo, no una descarga. Los 60 FPS estables son el objetivo, no el rendimiento actual del juego.

¡Feliz Navidad! 🎄 Hoy la Vita recibe un buen regalo: el primer gran paso hacia una nueva manera de dibujar el mundo de Oblivion.

Estas capturas proceden de una prueba automática de hardware de p1300 en mi PS Vita OLED (PCH-1000) real, el 25 de diciembre. No son de un emulador. El contador de arriba a la derecha muestra los FPS en directo y el tiempo medio por fotograma de cada prueba. Las mediciones se hacen sin límite de FPS a 960×544 nativos; el juego normal sigue limitado a 30 FPS.

## Una nueva forma de dibujar el mundo

En vez de enviar el trabajo gráfico del motor de PC a través de una capa de traducción, dibujamos las habitaciones directamente en la GPU de Vita (GXM). Una herramienta de PC combina la geometría en el formato de la GPU y precalcula la iluminación.

En Rindir's Staffs, con la misma cámara fija y sin personas visibles, el tiempo medio por fotograma pasó de **42,0 a 17,3 ms (unos 24 → 58 FPS)**. La espera de la GPU pasó de unos 36 ms por fotograma a menos de medio milisegundo; ahora el hilo principal de la CPU, con unos 17 ms, limita esa prueba.

Con el tiempo activo y una cámara móvil en primera persona, Rindir's Staffs promedió unos 18 ms (~55 FPS) y la oficina Office of Imperial Commerce unos 14 ms (~71 FPS).

El motor de Oblivion sigue siendo el cerebro: misiones, scripts, IA, partidas guardadas y menús no cambian. Solo sustituimos el renderizado poco a poco. La herramienta de PC ha preparado los 1.916 interiores y 91 celdas exteriores; falta validarlos en la consola. Las cabezas precalculadas redujeron el tiempo de creación de unos 6,5 a 1,2 segundos en el emulador (solo comprobación funcional; medición en hardware en curso).

Créditos a [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita): su v1.1 mostró el camino al dibujar de forma nativa un mundo de Bethesda a 60 FPS en Vita; aquí se han adaptado sus técnicas de selección de luces y sombreado de personajes.

## La parte honesta

Cerca de un PNJ aún tenemos unos 19–26 FPS frente a 60–70 sin PNJ. Los personajes usan el renderizador antiguo; el trabajo en su renderizado nativo ya ha comenzado. Desde ciertos ángulos en primera persona, la habitación se queda negra (no era la mejora de iluminación que esperaba 😅). Reproducimos el fallo desde una partida guardada, encontramos dos causas y probamos la corrección. Los exteriores siguen limitados por la CPU con el renderizador antiguo. Algunas pausas medidas se debían a la captura de pantallas; esos fotogramas se excluyen ahora.

## Próximos pasos

Corregir la pantalla negra, dibujar los personajes directamente con GXM y después abordar los exteriores. El objetivo es **60 FPS estables a resolución completa**, sin grandes oscilaciones, no solo una buena media.

## Capturas — PS Vita OLED real

*00 es una comparación lado a lado hecha con las capturas reales de la consola. Las lecturas del indicador corresponden a pruebas individuales y pueden diferir de las medias resumidas.*

[![00 — Rindir's Staffs: misma vista fija, renderizador antiguo frente a nativo (sin personas visibles) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/00-before-after-rindir.png)](../images/2026-12-25-p1300/00-before-after-rindir.png)<br>**00 — Rindir's Staffs: misma vista fija, renderizador antiguo frente a nativo (sin personas visibles)**

| | |
| --- | --- |
| [![01 — Renderizador antiguo: ~24 FPS (42,0 ms) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/01-rindir-old-renderer.png)](../images/2026-12-25-p1300/01-rindir-old-renderer.png)<br>**01 — Renderizador antiguo: ~24 FPS (42,0 ms)** | [![02 — Renderizador nativo: ~58 FPS (17,3 ms), misma vista — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/02-rindir-native-renderer.png)](../images/2026-12-25-p1300/02-rindir-native-renderer.png)<br>**02 — Renderizador nativo: ~58 FPS (17,3 ms), misma vista** |

| | |
| --- | --- |
| [![03 — Rindir's Staffs, prueba nativa de cámara libre en primera persona, tiempo activo — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/03-rindir-first-person-native.png)](../images/2026-12-25-p1300/03-rindir-first-person-native.png)<br>**03 — Rindir's Staffs, prueba nativa de cámara libre en primera persona, tiempo activo** | [![04 — Tercera persona: el jugador y Rindir siguen usando el renderizador antiguo — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/04-rindir-third-person-native.png)](../images/2026-12-25-p1300/04-rindir-third-person-native.png)<br>**04 — Tercera persona: el jugador y Rindir siguen usando el renderizador antiguo** |

| | |
| --- | --- |
| [![05 — Office of Imperial Commerce, primera persona nativa; media ~71 FPS en cámara libre — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)<br>**05 — Office of Imperial Commerce, primera persona nativa; media ~71 FPS en cámara libre** | [![06 — Ruta vitaGL forzada: habitación negra, confirma la necesidad de GXM directo — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)<br>**06 — Ruta vitaGL forzada: habitación negra, confirma la necesidad de GXM directo** |

¡Gracias por el apoyo y felices fiestas a todos! Seguimos trabajando. 🐇
