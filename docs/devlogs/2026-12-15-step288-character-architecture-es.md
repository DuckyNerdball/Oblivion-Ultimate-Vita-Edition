# 15 de diciembre de 2026 — STEP288: el siguiente reto es el renderizado de personajes

**De un port nativo jugable a un motor progresivamente especializado para Vita.**

*Estado de desarrollo nocturno. Versión pública: v0.0.2 (p589). Prueba en consola: p610, PS Vita Slim. Última compilación interna confirmada: p620. No es una nueva versión.*

[English](2026-12-15-step288-character-architecture.md) · [Deutsch](2026-12-15-step288-character-architecture-de.md) · [Français](2026-12-15-step288-character-architecture-fr.md) · [Italiano](2026-12-15-step288-character-architecture-it.md) · [Español](2026-12-15-step288-character-architecture-es.md)

[Inicio](../languages/ES.md) · [Técnica y rendimiento](../languages/ES-TECHNICAL.md) · [Notas de versión](../languages/ES-RELEASE.md) · [Diario anterior (inglés)](2026-12-14-step286-engine-progress.md) · [Diario siguiente (inglés)](2026-12-16-step288-hardware-progress.md)

## ¿Qué significa esto para el jugador?

- **Qué ha mejorado:** La v0.0.2 incorporó cinco idiomas de juego y una nueva herramienta de preparación para PC. Algunas zonas ya iban fluidas en una Vita real.
- **Qué falta por mejorar:** Luchar contra los guardias o encontrarse con varios personajes podía ralentizar mucho el juego. Las pruebas internas de combate eran alentadoras, pero aún no se había confirmado que los fallos y bloqueos anteriores estuvieran resueltos.
- **Disponibilidad y pruebas:** Empezó el trabajo para mostrar los personajes de forma más rápida sin cambiar las misiones, los combates ni el mundo original. Estos cambios todavía no eran una actualización pública.

Hoy salió v0.0.2 con herramienta V3, cinco idiomas y mejoras ya probadas. ¡Gracias a la comunidad! Una visita inesperada a la cárcel se convirtió en una prueba especialmente útil. 🐇

## Qué muestran las pruebas en consola real

Algunas zonas alcanzan unos 30 FPS jugando y moviéndose. Los personajes y el combate siguen siendo un obstáculo importante: en la misma celda se pasó de 30 a unos 13–15 FPS cuando dos guardias atacaron al jugador.

<div align="center">
<img src="../images/v0.0.1/goblin%20fight.png" width="650" alt="Foto anterior de combate en Vita real">
<p><em>Foto histórica p513, no una captura de la prueba de hoy en la cárcel.</em></p>
</div>

| Sesión Slim (p610) | Resultado |
| --- | --- |
| 7, arresto natural | Tienda y salida correctas, sin cierre inesperado; sin recompensa por captura ni combate. Reproducción tras combate no válida. |
| 8, arrestos forzados | Tres combates y salidas, 87 ataques, cuatro adversarios muertos, sin cierre inesperado; intervención manual en diálogo exterior. |
| 9, antigua limpieza de memoria | 42 ataques, dos adversarios muertos, una salida sin cierre inesperado. Encarcelamiento imprevisto; comparación incompleta. |

p610 impide activar puertas de otra celda y conserva el interior recién abandonado durante la nueva limpieza de memoria. Sesión 7: heap 162 → 155 MB, cero interiores liberados. Sesión 9 con limpieza antigua: 177 → 160 MB, un interior liberado. No se ha demostrado la causa del fallo anterior; el bloqueo inicial y el cierre posterior siguen bajo investigación.

| Combate (sesión 8) | FPS | Draw calls/fotograma | Triángulos/fotograma |
| --- | ---: | ---: | ---: |
| 1 | 22,3 | 236 | 235.420 |
| 2 | 18,9 | 368 | 352.010 |
| 3 | 16,0 | 418 | 496.109 |

Escala interna adaptativa aproximada del 50–70%, ARM 444 MHz / GPU 222 MHz, límite de 30 FPS. Cambiaron la cámara, la actividad y los cuerpos presentes: no es una comparación A/B controlada.

## La cárcel revela el coste de los personajes

El script eligió por error el encarcelamiento. La comprobación de celda detuvo correctamente la prueba en The Bastion (0002C17C). Tras fallar manualmente un intento de ganzúa, dos guardias atacaron. El juego se cerró manualmente.

Con una escala observada del 70%, una ventana RHI durante combate registró 72,7 ms/fotograma (13,8 FPS), 62,7 ms de actividad del hilo de renderizado, 503 llamadas de dibujo y, según el análisis interno, 471 llamadas GXM nativas por fotograma. Unas 79 cargas de paletas de huesos por fotograma durante combate. La IA también cuesta más. El tiempo del hilo no es tiempo puro de GPU; los tiempos solapados no deben sumarse directamente.

En pocas palabras: reducir el trabajo para dibujar los mismos guardias, sin eliminarlos ni empeorar los gráficos.

## Desarrollo técnico y siguientes pasos

p615/p616 comprueba distancia, giro de cámara, cambios de celda y ataques. Vita3K rechazó correctamente la inmovilidad y validó caminar, girar y cruzar una puerta. La prueba larga p617 aún tiene un fallo en el ciclo 15. p620 compila con políticas de arresto y comprobaciones de celda explícitas; falta validación, también en otros idiomas.

Un guardia cercano añade unas 44 llamadas de dibujo y 57–78 mil triángulos en una mazmorra controlada en Vita3K. La fusión experimental AD3 + textura está implementada, pero quedan diferencias de color; desactivada por defecto. No hay mejora FPS en consola demostrada.

<details>
<summary><strong>Objetivos de arquitectura para desarrolladores</strong></summary>

Se desarrollará un renderizador nativo opcional de personajes junto al actual: geometría GXM persistente, paquetes de renderizado reutilizables, skinning GPU, reutilización de paletas de huesos, fusión de iluminación, cachés de materiales/shaders, preparación de recursos en PC, FaceGen y equipo, visibilidad temprana, ragdolls, NEON y procesamiento multinúcleo seguro. Estudio y adaptación de implementaciones pertinentes de OpenSK-Vita con atribución; no se afirma una integración completa. Comparaciones con 0, 1, 2, 4 y 8 personajes, cámara, iluminación y estado equivalentes. Vita3K para corrección, Vita física para rendimiento.

</details>

Si funciona esta estrategia modular, podrá aplicarse a otros cuellos de botella medidos: mundo, iluminación, streaming, memoria. Misiones, IA, combate, física, diálogos, partidas, audio, diez DLC y cinco idiomas deben conservarse. El renderizador actual queda como alternativa. Objetivo inicial: 30 FPS estables, después 40–60 donde sea posible; 960×544 nativo y calidad visual son objetivos, no garantías.

**La versión pública sigue siendo v0.0.2 (p589). No se anuncia un nuevo VPK ni fecha.** ❤️🐇

*Base técnica: informes STEP288 hasta p620 y sesiones Slim físicas 7–9 del 15/12/2026.*
