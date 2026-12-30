# Técnica y rendimiento — Oblivion Ultimate Vita Edition

[Inicio](ES.md) · [Instalación](ES-INSTALLATION.md) · [FAQ](ES-FAQ.md) · [Problemas conocidos](ES-KNOWN-ISSUES.md) · [Actualización / reversión](ES-UPGRADE.md) · [Notas de versión y descargas](ES-RELEASE.md) · [Técnica y rendimiento](ES-TECHNICAL.md) · [Créditos e historial](ES-CREDITS.md)

[English](../technical/TECHNICAL-GLOSSARY.md) · [Deutsch](DE-TECHNICAL.md) · [Français](FR-TECHNICAL.md) · [Italiano](IT-TECHNICAL.md) · [Español](ES-TECHNICAL.md)

**Para jugadores:** queremos reducir tirones, tiempos de carga y cierres durante combate y exploración sin cambiar la experiencia original. Repartimos mejor el trabajo CPU/GPU, evitamos operaciones gráficas repetidas y preparamos recursos. No significa que todo el juego funcione ya a 30 FPS.

## Detalles técnicos para desarrolladores

| Término | Explicación sencilla | Explicación técnica |
| --- | --- | --- |
| ARMv7 / nativo | Funciona directamente en Vita, sin streaming. | Motor adaptado y compilado de TES4Decomp/Viblivion; no interpreta el ejecutable Windows. |
| GXM / vitaGL | Acceso más directo a la GPU. | Envío nativo SceGxm con alternativa vitaGL; traducción de shaders y caché persistente. |
| Draw call / pase de iluminación | Evita dibujar superficies innecesariamente varias veces. | Envío de comandos/estados por CPU; fusión de pases compatibles, limitación del área de luz; comprobar coste GPU y equivalencia visual. |
| Render thread / solapamiento CPU-GPU | Gráficos y simulación pueden avanzar en paralelo. | Registro/reproducción de comandos, snapshots de buffers, medición de sincronización, afinidad y contrapresión GPU. |
| GPU skinning / FaceGen | Animar y mostrar personajes con mayor eficiencia. | Skinning GPU como objetivo: transformaciones ponderadas por huesos en vértices; optimizar mallas, texturas y caché morph FaceGen conservando animaciones y materiales. |
| NEON / SIMD | Varios cálculos a la vez. | Instrucciones vectoriales ARM para transformaciones, memoria y rutas críticas; verificar alineación y equivalencia numérica. |
| Streaming / compilación offline | Carga en segundo plano y preparación en PC. | E/S asíncrona, descompresión, lecturas de plugins con búfer, paquetes preparados, cachés y vida útil de recursos; compilación offline como línea de desarrollo. |
| LOD / visibilidad | Menos detalle innecesario a distancia. | Culling, geometría simplificada, presupuestos de visibilidad y recursos; no eliminar actores del juego inadvertidamente. |
| Frame pacing / 1% lows | Menos tirones aunque los FPS medios sean iguales. | Distribución de tiempos de fotograma, p95/p99 y cola lenta; definición de 1% low en cada informe. |
| Caché shader / resolución adaptativa | Reutiliza shaders y reduce resolución si hace falta. | Programas persistentes; escala 3D interna separada de pantalla/UI. 50% lineal ≈ 25% de píxeles. |

## Benchmarks físicos — condiciones

PS Vita OLED física (p530), ARM 444 MHz / GPU 222 MHz, bus 222 MHz, crossbar 166 MHz, heap del motor 288 MB, pantalla 960×544. Escala interna 50% o 100%; 160 fotogramas de juego por segmento estático tras 2 s de calentamiento, menús/cargas excluidos. Ajustes experimentales, sombras y hierba desactivadas. Pruebas secuenciales, no aleatorias. Distinguir p513/p530 y A/B dentro de p530.

## Resultados seleccionados

| Escena | Escala | Desactivado / Antes | Activado / Después | Comparación |
| --- | --- | ---: | ---: | --- |
| Mercado | 100% | 29.4 FPS | 31.9 FPS | p530 optimizaciones combinadas A/B |
| Rindir | 50% | 21.7 FPS | 30.3 FPS | p530 optimizaciones combinadas A/B |
| Glenroy | 50% | 9.8 FPS | 12.2 FPS | p530 optimizaciones combinadas A/B |
| Cyrodiil | 100% | 19.0 FPS | 21.6 FPS | p530 optimizaciones combinadas A/B |
| Mazmorra pequeña | 50% | 18.2 FPS | 20.5 FPS | p513 → p530 |
| Exterior | 50% | 26.6 FPS | 31.6 FPS | p513 → p530 |
| Mercado | 100% | 29.9 FPS | 31.8 FPS | p513 → p530 |
| Rindir piso superior | 100% | 80.3 ms | 72.6 ms | p546 GXM off/on |
| Glenroy, Slim | 50% | 68.7 ms | 63.9 ms | p589 reflejos off/auto |
| Glenroy, OLED | 50% | 57.8 ms | 54.4 ms | p589 reflejos off/auto |
| Rindir, Slim | 50% | 64.1 ms | 58.1 ms | p589 reflejos off/auto |
| Rindir, OLED | 50% | 51.2 ms | 48.6 ms | p589 reflejos off/auto |

## Interpretación y límites

Las mejoras A/B p530 son combinadas, no solo GXM. Rindir al 50%: 46,1 → 33,0 ms/fotograma (+39,6% FPS). En p530 (IA congelada), la espera GPU en Rindir al pasar del 100% al 50% bajó de 82,9 a 0,4 ms: espera CPU en llamadas GXM, no tiempo directo de GPU. Mercado 50%: IA congelada/activa 28,1 → 39,9 ms. Exterior 50%, IA activa: 32,1 FPS medios pero 1% low 8,7 FPS. Glenroy excluido de comparación entre builds: p513 187 draws/62.832 triángulos, p530 1.059/404.606, cargas distintas. Verificar cámara, actores, escala y equivalencia visual. 107/107 segmentos terminados no validan todo el juego. FPS emulador ≠ consola. 30 FPS = 33,3 ms, 40 FPS = 25 ms, 60 FPS = 16,7 ms.

**Nueva prueba — 25 de diciembre (p1300):** las habitaciones se dibujan directamente en el chip gráfico de la Vita con datos preparados en el PC. Misma vista de una tienda sin personajes visibles: 42,0 → 17,3 ms por fotograma (unos 24 → 58 FPS), a resolución nativa y sin límite de FPS. Los personajes y exteriores siguen usando el sistema anterior. [Diario e imágenes comparativas](../devlogs/2026-12-25-p1300-native-renderer-es.md). No es una nueva versión pública.

**Desarrollo — 30 de diciembre:** en OLED real (CPU a 444 MHz), unos 25–38 FPS en interiores, diálogos y campo en escenas probadas, unos 11–20 FPS en multitudes y grandes combates. Suelo urbano corregido y bosques más rápidos; límite de CPU en multitudes. [Diario y siete capturas](../devlogs/2026-12-30-end-of-december-es.md). No es una nueva versión pública.

## Dirección del desarrollo

Primero 30 FPS estables; a largo plazo, 60 FPS estables a resolución nativa si el hardware lo permite. Prioridades: gráficos correctos, coste de personajes/animaciones, draws redundantes, visibilidad, memoria, streaming, guardado, misiones, DLC y audio. Las pruebas estáticas controladas y dinámicas se complementan. Validación física antes de afirmar mejoras; sin fechas ni garantías.

[Informe original inglés (opcional): BENCHMARK_RESULTS.md](../technical/BENCHMARK_RESULTS.md) · [Informe original inglés (opcional): TECHNICAL-GLOSSARY.md](../technical/TECHNICAL-GLOSSARY.md) · [Notas de versión y descargas](ES-RELEASE.md)

[Inicio](ES.md)
