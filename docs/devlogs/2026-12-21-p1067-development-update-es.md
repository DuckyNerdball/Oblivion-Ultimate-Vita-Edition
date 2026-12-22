# 21 de diciembre de 2026 — Oblivion: Ultimate Vita Edition — Diario de desarrollo (p1067)

*Compilación interna de desarrollo p1067 · No es una versión pública · Sin fecha de lanzamiento anunciada*

[Volver al proyecto](../languages/ES.md) · [Diario anterior (inglés)](2026-12-20-v0.0.3-stability-release.md) · [Diario siguiente](2026-12-22-p1126-p1143-development-update-es.md)

[English](2026-12-21-p1067-development-update.md) · [Deutsch](2026-12-21-p1067-development-update-de.md) · [Français](2026-12-21-p1067-development-update-fr.md) · [Italiano](2026-12-21-p1067-development-update-it.md) · [Español](2026-12-21-p1067-development-update-es.md)

## ¿Qué significa esto para el jugador?

- **Qué ha mejorado:** En esta versión de desarrollo, las puertas cargaban más rápido en una prueba del mercado, había menos tirones fuertes al caminar por exteriores y se corrigió un problema con los controles de la consola real.
- **Qué falta por mejorar:** Una sesión real en OLED se sentía más fluida en algunos momentos, pero aún promediaba unos 24 fotogramas por segundo. Las tiendas, diálogos, combates y caballos podían seguir ralentizando el juego.
- **Disponibilidad y pruebas:** Las pruebas automáticas más largas eran alentadoras, pero no demostraban una estabilidad total. Era un adelanto interno, no una nueva descarga pública.

Hoy por fin he podido echar una buena partida con la nueva compilación de desarrollo: unos 26 minutos en el mercado, visitando tiendas, hablando con PNJ, luchando contra la Guardia Imperial, haciendo viajes rápidos, visitando los establos y robando un caballo. Ningún fallo, las cargas al atravesar puertas se sienten muy rápidas y los controles responden bien.

Las nueve capturas de abajo son de mi PS Vita OLED real (PCH-1000), con la compilación p1067. Ninguna viene de un emulador. El pequeño contador de la esquina superior derecha muestra los FPS en directo. El juego está limitado a 30 FPS para mantener una cadencia uniforme de fotogramas en la pantalla de 60 Hz de la Vita.

## Qué ha mejorado

Curiosamente, las pruebas automáticas pasaron por alto un fallo bastante serio: las compilaciones de desarrollo recientes ignoraban los botones y sticks físicos. Las entradas automáticas siguen otra ruta, así que lo descubrí al jugar directamente en la Vita. Ya está corregido y una nueva comprobación automática del menú detiene la cola de pruebas si vuelve a ocurrir. Ni v0.0.2 ni v0.0.3 tenían este problema.

Estas son las mediciones de hoy, específicas de cada escena, verificadas en la OLED antes de activar los nuevos ajustes de desarrollo por defecto:

- Tienda de Rindir (escena de prueba fija): 115 → 96 ms por fotograma (19 ms de ahorro).
- Mercado, sin moverse: 33 → 27 ms por fotograma (unos 30 → 37 FPS sin límite).
- Carga de una puerta en el mercado: 5,3 → 2,5 segundos, gracias a la conversión previa de texturas en PC con la herramienta de preparación.
- Fotogramas más lentos al caminar al aire libre: aproximadamente 107 → 36 ms, ahora que los sonidos ambientales se cargan en segundo plano.

Una PS Vita Slim física también superó una prueba de estrés automática de 2 horas y 57 minutos (cargas, puertas y combates), sin fallos ni crecimiento de memoria después de la primera hora. Otras 23 sesiones automáticas en OLED terminaron sin fallos.

En el emulador se pueden alcanzar 184 de 185 puntos de control de misiones (misión principal, gremios, Shivering Isles y Knights of the Nine), con guardado/carga funcionales. Se alcanzaron mediante comandos de consola, no jugando las misiones.

## Cómo va realmente el rendimiento

Mi partida tuvo una media de unos 24 FPS y estuvo aproximadamente el 44 % del tiempo en el límite de 30 FPS. La resolución dinámica bajó a menudo de la resolución completa para ayudar a mantener los FPS.

Dibujar personajes sigue siendo costoso: los primeros planos de diálogo pueden caer a unos 12 FPS, y los grupos de caballos o las peleas con guardias a unos 8–13 FPS. Al entrar en una zona nueva, los FPS empiezan bajos y suben hacia 30 en 1–2 minutos.

Quedan algunos fallos menores: los caballos solo caminan (todavía no galopan), el borde de una alfombra en una tienda brilla demasiado y el cursor del mapa parpadea sobre los marcadores de viaje rápido.

## Qué viene después

Reducir el coste de renderizar personajes — diálogos, multitudes, caballos y creación de personajes — y aprovechar el tiempo ganado para conseguir imágenes más nítidas en lugar de más desenfoque. El objetivo es 30 FPS a resolución completa o casi completa. Las pruebas nocturnas de estrés en hardware continúan.

## Capturas — PS Vita OLED real

[![Distrito del mercado de la Ciudad Imperial — diálogo con subtítulos — PS Vita OLED física, p1067](../images/2026-12-21-p1067/01-market-dialogue.png)](../images/2026-12-21-p1067/01-market-dialogue.png)

*Distrito del mercado de la Ciudad Imperial — diálogo con subtítulos*

| | |
| --- | --- |
| [![Primer plano de un khajiita — una de las escenas más exigentes — PS Vita OLED física, p1067](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)<br>**Primer plano de un khajiita — una de las escenas más exigentes** | [![Combate contra la Guardia Imperial — PS Vita OLED física, p1067](../images/2026-12-21-p1067/03-market-fight-guards.png)](../images/2026-12-21-p1067/03-market-fight-guards.png)<br>**Combate contra la Guardia Imperial** |

| | |
| --- | --- |
| [![Calle del mercado de noche — PS Vita OLED física, p1067](../images/2026-12-21-p1067/04-market-street.png)](../images/2026-12-21-p1067/04-market-street.png)<br>**Calle del mercado de noche** | [![Tienda de Rindir — PS Vita OLED física, p1067](../images/2026-12-21-p1067/05-rindir-shop.png)](../images/2026-12-21-p1067/05-rindir-shop.png)<br>**Tienda de Rindir** |

| | |
| --- | --- |
| [![Interior de una tienda con velas — PS Vita OLED física, p1067](../images/2026-12-21-p1067/06-shop-candles.png)](../images/2026-12-21-p1067/06-shop-candles.png)<br>**Interior de una tienda con velas** | [![Un caballo robado en la puerta de la Ciudad Imperial — PS Vita OLED física, p1067](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)<br>**Un caballo robado en la puerta de la Ciudad Imperial** |

| | |
| --- | --- |
| [![Paseo a caballo — PS Vita OLED física, p1067](../images/2026-12-21-p1067/08-horse-riding.png)](../images/2026-12-21-p1067/08-horse-riding.png)<br>**Paseo a caballo** | [![Puente imperial — PS Vita OLED física, p1067](../images/2026-12-21-p1067/09-imperial-bridge.png)](../images/2026-12-21-p1067/09-imperial-bridge.png)<br>**Puente imperial** |

Gracias a todos por el apoyo, los comentarios y la paciencia. ¡Seguimos trabajando! 🐇
