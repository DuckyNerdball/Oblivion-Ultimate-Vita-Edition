# 22 de diciembre de 2026 — Oblivion: Ultimate Vita Edition — Diario de desarrollo (p1126 / p1143)

*Compilaciones internas de desarrollo p1126 / p1143 · No es una versión pública · Sin fecha de lanzamiento anunciada*

[Volver al proyecto](../languages/ES.md) · [Diario anterior](2026-12-21-p1067-development-update-es.md) · [Diario siguiente](2026-12-25-p1300-native-renderer-es.md)

[English](2026-12-22-p1126-p1143-development-update.md) · [Deutsch](2026-12-22-p1126-p1143-development-update-de.md) · [Français](2026-12-22-p1126-p1143-development-update-fr.md) · [Italiano](2026-12-22-p1126-p1143-development-update-it.md) · [Español](2026-12-22-p1126-p1143-development-update-es.md)

## ¿Qué significa esto para el jugador?

- **Qué ha mejorado:** Los diálogos pasaron de unos 10 a 24 FPS en una prueba en una Vita real, con una imagen de menor resolución. Algunos combates también se volvieron más fluidos al mostrar los personajes lejanos con menos detalle.
- **Qué falta por mejorar:** En exteriores y en el mercado, algunas zonas se acercan a 30 FPS. La creación del personaje, interiores llenos, grupos grandes y algunos tirones durante las cargas aún necesitan mucho trabajo.
- **Disponibilidad y pruebas:** La OLED completó las 23 sesiones de prueba sin fallos. La solución de un fallo distinto al cargar partidas seguía verificándose en la Slim. Son versiones de desarrollo, no una nueva descarga pública.

Hoy hemos realizado dos pruebas de hardware sin supervisión en mi PS Vita OLED real (PCH-1000): 23 sesiones en total, ningún fallo en esa consola. Las diez capturas de abajo fueron tomadas automáticamente por el sistema de pruebas en las compilaciones de desarrollo p1126 / p1143, no en un emulador. El contador de la esquina superior derecha indica los FPS en directo y el tiempo medio por fotograma de cada escenario de prueba. El juego normalmente está limitado a 30 FPS; estas mediciones se realizan sin límite.

## El cuello de botella de los personajes

Por fin sabemos por qué los personajes son tan costosos: la GPU de Vita acumula las instrucciones de renderizado en un búfer que los personajes llenan, obligándola a dibujar en varias pasadas. Casi todas nuestras mejoras para personajes provienen ahora de aligerar esa carga.

- **Diálogos:** tiempo medio por fotograma de ~99 a 41 ms (~10 → 24 FPS) al 60 % de resolución de renderizado. Igual de rápido que al 50 % y con mejor imagen, así que el 60 % es el nuevo valor predeterminado en desarrollo.
- **LOD de personajes:** modelos simplificados a distancia. En el mismo combate congelado contra la Guardia Imperial, la media bajó de 57,2 a 47,9 ms (-16 %) y los peores fotogramas de ~119 a 49 ms. Mucho más fluido. La herramienta de preparación para PC ahora genera estos modelos en 17 segundos, idénticos byte a byte a los que calcularía la Vita, ahorrándole ese trabajo adicional.
- Un cambio de shader independiente redujo el combate de 64,5 a 56,5 ms. Próxima prueba: ambos juntos.

Crédito a [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita) por la técnica de LOD adaptada.

Algunas ideas prometedoras en el emulador empeoraron el rendimiento en hardware real (una prueba urbana fue 22 ms más lenta), así que las descartamos. La Vita real tiene la última palabra.

## Estabilidad y rendimiento real

Una Slim falló tras 54 minutos: al cargar una partida se podía eliminar por error un objeto oculto compartido por los proyectiles mágicos. La solución superó las pruebas en emulador (3/3 fallos sin ella, cero con ella). La confirmación en una Slim real seguía en curso al escribir esto.

En exteriores y en el mercado estamos cerca de 30 FPS (~26–30 ms por fotograma). Los interiores con personajes a plena resolución siguen rondando los 64 ms, por lo que el juego reduce automáticamente la resolución. La creación del personaje sigue siendo muy lenta (~5–6 FPS); al girarse en Kvatch puede haber tirones de carga, y las multitudes siguen siendo demasiado pesadas. ¿La captura con 37 PNJ? ~1–2 FPS. Es una prueba de tortura, no gameplay. 😅

## Próximos pasos

Combinar LOD y cambio de shader, empezar a dibujar los personajes directamente en la GPU de Vita (al estilo OpenSK) conservando el motor de Oblivion para misiones, scripts, IA y partidas guardadas, trasladar más preparación al PC y medir cómo se reparte el trabajo entre los núcleos de CPU de Vita.

## Capturas — PS Vita OLED real

*Los valores del contador corresponden a escenarios de prueba individuales y pueden diferir de las mediciones comparativas resumidas arriba.*

| | |
| --- | --- |
| [![01 — Primer plano de Rindir: resolución de renderizado completa — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)<br>**01 — Primer plano de Rindir: resolución de renderizado completa** | [![02 — Mismo diálogo: resolución de renderizado al 60 % — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)<br>**02 — Mismo diálogo: resolución de renderizado al 60 %** |

| | |
| --- | --- |
| [![03 — Combate congelado contra la Guardia Imperial: LOD de personajes desactivado — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)<br>**03 — Combate congelado contra la Guardia Imperial: LOD de personajes desactivado** | [![04 — Mismo combate congelado: LOD de personajes activado — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)<br>**04 — Mismo combate congelado: LOD de personajes activado** |

| | |
| --- | --- |
| [![05 — Tienda de Rindir con dos PNJ — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)<br>**05 — Tienda de Rindir con dos PNJ** | [![06 — Campamento de refugiados de Kvatch (Hirtel) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)<br>**06 — Campamento de refugiados de Kvatch (Hirtel)** |

| | |
| --- | --- |
| [![07 — Exterior cerca de la Ciudad Imperial — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/07-outdoors.png)](../images/2026-12-22-p1126-p1143/07-outdoors.png)<br>**07 — Exterior cerca de la Ciudad Imperial** | [![08 — Cheydinhal — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)<br>**08 — Cheydinhal** |

| | |
| --- | --- |
| [![09 — Creación del personaje (todavía ~5–6 FPS) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/09-character-creation.png)](../images/2026-12-22-p1126-p1143/09-character-creation.png)<br>**09 — Creación del personaje (todavía ~5–6 FPS)** | [![10 — Prueba de tortura deliberada con 37 PNJ (~1–2 FPS, no gameplay) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)<br>**10 — Prueba de tortura deliberada con 37 PNJ (~1–2 FPS, no gameplay)** |

¡Gracias por el apoyo, los comentarios y la paciencia! Seguimos trabajando. 🐇
