# 30 de diciembre de 2026 — Oblivion: Ultimate Vita Edition — Diario de fin de diciembre

*Desarrollo interno · No es una nueva versión pública · Sin fecha anunciada*

[Volver al proyecto](../languages/ES.md) · [Diario anterior](2026-12-25-p1300-native-renderer-es.md)

[English](2026-12-30-end-of-december.md) · [Deutsch](2026-12-30-end-of-december-de.md) · [Français](2026-12-30-end-of-december-fr.md) · [Italiano](2026-12-30-end-of-december-it.md) · [Español](2026-12-30-end-of-december-es.md)

## ¿Qué significa esto para el jugador?

- El suelo de las ciudades está corregido; los bosques y el renderizado de personajes son más rápidos.
- Unos 25–38 FPS en interiores, diálogos y campo en escenas probadas. Los grandes combates y la multitud del distrito del mercado siguen en unos 11–20 FPS.
- Estas mejoras están en desarrollo y no forman parte de la versión pública v0.0.3 (p983).

Todavía no se puede jugar con una tasa de FPS estable en todas partes, pero ha sido una de las semanas más útiles hasta ahora. Las ciudades se ven mejor y los bosques van más fluidos. Las multitudes y los grandes combates siguen siendo lo más difícil.

Todas las mediciones de rendimiento proceden de mi PS Vita OLED física (PCH-1000), con la CPU a 444 MHz, no de un emulador. El hardware no está modificado. El objetivo sigue siendo 960×544 nativos, calidad visual completa y sin overclocking. Las cifras corresponden a escenas concretas, no a medias de todo el juego.

## Qué ha mejorado

- **Suelo urbano:** se ha corregido el suelo plano y pálido de la Ciudad Imperial y otras ciudades amuralladas. Los distritos vuelven a mostrar el terreno original con sus texturas; a mi parecer se ve tan bien como el original.
- **Bosques:** los árboles requieren aproximadamente un 22 % menos de superficie de hojas que sombrear, sin diferencias visibles en las vistas probadas. Algunas escenas de bosque ahorran hasta 3–4 ms por fotograma; los bosques rondan los 30 FPS en estas pruebas.
- **Renderizado de personajes:** la creación de datos GPU de las partes del cuerpo es más rápida, con un ahorro de unos 1,5–2 ms por fotograma en los combates probados.
- **Estabilidad:** si se supera el presupuesto de memoria gráfica durante el inicio, el juego ahora gestiona la situación sin cerrarse inesperadamente.
- **Pruebas de hardware:** uso la OLED para medir el rendimiento y la Slim para pruebas de estabilidad de varias horas, con cientos de transiciones de puertas en una sesión, para detectar fugas de memoria y fallos.

## Estado actual (con honestidad)

La lección clave de esta semana es que las escenas con multitud están limitadas por la CPU, no por la GPU. Reducir el coste gráfico apenas ayuda. Ahora toca trabajar en la IA de los PNJ, la física, el envío de comandos de dibujo y trasladar las tareas adecuadas fuera del núcleo principal de la CPU.

El objetivo sigue siendo **30 FPS estables o más en todas partes**, a resolución nativa y calidad completa, sin overclocking. Me gustaría llegar más alto si la Vita lo permite. Sin fecha de lanzamiento: las actualizaciones llegarán cuando estén listas. 🐇

## Capturas — OLED real

*Siete capturas originales del juego a 960×544 en la OLED física. Los FPS y tiempos medios de fotograma son las cifras visibles en cada imagen, no un rendimiento sostenido en toda la zona.*

| | |
| --- | --- |
| [![01 — Primer plano del diálogo con Rindir — 38,2 FPS (26,17 ms)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)<br>**01 — Primer plano del diálogo con Rindir — 38,2 FPS (26,17 ms)** | [![02 — Interior de la tienda de Rindir — 34,3 FPS (29,19 ms)](../images/2026-12-30-end-of-december/02-rindir-interior.png)](../images/2026-12-30-end-of-december/02-rindir-interior.png)<br>**02 — Interior de la tienda de Rindir — 34,3 FPS (29,19 ms)** |

| | |
| --- | --- |
| [![03 — Vista del bosque — 31,7 FPS (31,59 ms)](../images/2026-12-30-end-of-december/03-forest.png)](../images/2026-12-30-end-of-december/03-forest.png)<br>**03 — Vista del bosque — 31,7 FPS (31,59 ms)** | [![04 — Campo — aposentos de sirvientes — 32,0 FPS (31,21 ms)](../images/2026-12-30-end-of-december/04-countryside-house.png)](../images/2026-12-30-end-of-december/04-countryside-house.png)<br>**04 — Campo — aposentos de sirvientes — 32,0 FPS (31,21 ms)** |

| | |
| --- | --- |
| [![05 — Campo abierto junto al lago — 24,8 FPS (40,29 ms)](../images/2026-12-30-end-of-december/05-lake.png)](../images/2026-12-30-end-of-december/05-lake.png)<br>**05 — Campo abierto junto al lago — 24,8 FPS (40,29 ms)** | [![06 — Ciudad Imperial — suelo texturizado corregido — 36,3 FPS (27,58 ms)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)<br>**06 — Ciudad Imperial — suelo texturizado corregido — 36,3 FPS (27,58 ms)** |

[![07 — Distrito del mercado — multitud de PNJ — 11,2 FPS (89,29 ms)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)<br>**07 — Distrito del mercado — multitud de PNJ — 11,2 FPS (89,29 ms)**

> [!WARNING]
> Se requiere una copia del juego original de PC de 2006 obtenida legalmente. No se incluyen los datos originales del juego. No solicites ni compartas archivos del juego, datos preconvertidos ni enlaces de descarga no autorizados.
