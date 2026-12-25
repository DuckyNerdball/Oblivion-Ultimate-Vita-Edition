<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Cyrodiil en tu PlayStation Vita.*

</div>

> [!WARNING]
> **Es necesario disponer de una copia del juego original de PC de 2006 obtenida legalmente.** Utiliza tus propios archivos del juego (por ejemplo, Steam, GOG o una copia física para PC). El port no incluye datos del juego original. Consulta la [guía de instalación y compatibilidad](ES-INSTALLATION.md) para conocer las ediciones probadas.
>
> No solicites ni compartas archivos del juego original, datos del juego ya convertidos ni enlaces de descarga no autorizados. Se eliminarán las incidencias y comentarios de este tipo. Las descargas oficiales del port y los enlaces a tiendas de juegos legítimas son bienvenidos.

<div align="center">

<img src="../images/v0.0.1/vita%20menu%20screen%20with%20cover.png" width="720" alt="Foto original de la PS Vita física con p513">

**v0.0.3 · p983 · Pre-Alpha · 20.12.2026**

[Descargar la versión v0.0.3](ES-RELEASE.md)

[Inicio](ES.md) · [Instalación](ES-INSTALLATION.md) · [FAQ](ES-FAQ.md) · [Problemas conocidos](ES-KNOWN-ISSUES.md) · [Actualización / reversión](ES-UPGRADE.md) · [Notas de versión y descargas](ES-RELEASE.md) · [Técnica y rendimiento](ES-TECHNICAL.md) · [Créditos e historial](ES-CREDITS.md)

[English](../../README.md) · [Deutsch](DE.md) · [Français](FR.md) · [Italiano](IT.md) · [Español](ES.md)

</div>

**📢 Última actualización de desarrollo — 25.12.2026**

[**Lee el diario p1300: renderizado nativo y capturas de una OLED real**](../devlogs/2026-12-25-p1300-native-renderer-es.md)

*Compilación de desarrollo p1300 · Misma vista interior a resolución nativa: ~24 → 58 FPS, sin personajes visibles · No es una nueva versión pública.*

[Diario anterior — p1126 / p1143](../devlogs/2026-12-22-p1126-p1143-development-update-es.md) · [p1067](../devlogs/2026-12-21-p1067-development-update-es.md)


**Actualización de estabilidad — 20.12.2026**

v0.0.3 (p983) es una actualización de estabilidad: corrige fugas de memoria, fallos en la puerta de Oblivion, errores gráficos, el fallo con vídeos y los controles. OLED: 56 minutos de juego libre y dos recorridos de Kvatch sin fallos con p983. Slim: 60 minutos con RC2 y comprobación de inicio con p983. No existe una comparación de FPS medida con v0.0.2. La herramienta 3.1 no convierte vídeos por defecto; 132 shaders, 2 simplificados.

[Nuevas capturas de OLED y Slim reales](../devlogs/2026-12-20-v0.0.3-stability-release.md) · [Notas completas y actualizadas (inglés)](../project/RELEASE-NOTES.md)

## Diario del 15 de diciembre — STEP288

Pruebas reales en Slim, tres ciclos combate/salida con p610, la cárcel como prueba de personajes (30 → unos 13–15 FPS) y la nueva iniciativa de arquitectura modular. Desarrollo interno, no una nueva versión.

[Diario del 15 de diciembre — STEP288](../devlogs/2026-12-15-step288-character-architecture-es.md)

Documentación v0.0.3 (p983). La interfaz de GitHub, los vídeos externos y los informes históricos originales pueden seguir en inglés.

> [!IMPORTANT]
> Proyecto de aficionados gratuito y no oficial, en prealfa inestable. Debes aportar tus propios archivos del juego original de PC de 2006, obtenidos legalmente. Puede haber cierres inesperados, cargas largas y rendimiento variable. Guarda con frecuencia en varias ranuras.

## Acerca del proyecto

Oblivion funciona de forma nativa en PS Vita (ARMv7), sin streaming, Remote Play ni emulación del ejecutable de Windows. Remastered y el prototipo cancelado de PSP no son compatibles. Es el primer proyecto de portabilidad de Patrick, desarrollado mientras estudia enfermería, sin compromiso de soporte ni fechas de publicación. 🐇

### Mi objetivo a largo plazo

La prealfa actual es inestable y puede sufrir bajas tasas de fotogramas, cierres inesperados y tiempos de carga prolongados. Una prueba de concepto es un hito valioso para cualquier adaptación homebrew, pero no pretendo detenerme ahí. **Mi objetivo a largo plazo es completar la adaptación y alcanzar un mínimo de 30 FPS estables durante el juego normal en una PS Vita real, incluso en escenas exigentes con muchos PNJ y durante los combates.**

Estudio enfermería mientras desarrollo este proyecto, por lo que el tiempo que puedo dedicarle varía. El aviso sobre la ausencia de garantías de soporte y actualizaciones refleja mi deseo de ser honesto sobre los compromisos que puedo asumir de forma realista, no una falta de ambición por terminar el proyecto. No puedo garantizar una fecha de finalización, publicaciones periódicas, soporte continuo ni que se alcance el objetivo de rendimiento. Mi intención es seguir trabajando en ello en la medida en que mi tiempo y la viabilidad técnica lo permitan.

## Novedades

El diario de logros contiene 660 definiciones, 481 con activadores implementados, aún pendientes de validación individual. Los trofeos nativos de Vita son experimentales y están desactivados de forma predeterminada.

El tutorial original se completó en una Slim física con p513. Se han demostrado exploración, combate, diálogos, viaje rápido y carga de los diez complementos oficiales. El juego completo y todas las misiones de los DLC aún no se han validado.

<table><tr><td width="50%"><img src="../images/v0.0.1/entering%20cyrodill.png" width="100%" alt="Cyrodiil en una Vita real (p513)"><br>Cyrodiil en una Vita real (p513)</td><td width="50%"><img src="../images/v0.0.1/goblin%20fight.png" width="100%" alt="Combate en una Vita real (p513)"><br>Combate en una Vita real (p513)</td></tr></table>

## Instalación – guía rápida

Esta guía localizada resume los pasos esenciales. La [guía detallada](ES-INSTALLATION.md) contiene detalles de instalación y compatibilidad.

**Requisitos:** Vita compatible con homebrew (HENkaku/taiHEN), VitaShell, tus archivos PC originales, aproximadamente 6 GB de almacenamiento más espacio para partidas y cachés, y el compilador de shaders extraído de tu propia consola en `ur0:data/libshacccg.suprx`. Windows es necesario para la herramienta recomendada.

Referencia probada: Steam GOTY Deluxe, versión original 1.2.0.416 (AppID 22330, BuildID 1510065). GOTY y el juego base sin DLC están previstos, pero no se han validado por separado en hardware. Usuarios indican que GOG GOTY funciona, pero no se ha verificado de forma independiente; DVD y PS TV sin probar.  Los mods Windows DLL/OBSE no son compatibles.

### Método Windows recomendado

- [Aplicación Vita (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk)
- [Herramienta de preparación Windows 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip)

1. Haz una copia de seguridad de partidas, ajustes y logros, y de la caché de shaders si cambias de idioma.
2. Instala el juego original en el PC. Selecciona el idioma en las propiedades de Steam y espera a que termine la descarga.
3. Extrae la herramienta. Mantén juntos `Prepare Oblivion for PS Vita.cmd` y `prepare.ps1`, `known-files.txt`, ejecuta el CMD y sigue las instrucciones. Confirma el idioma detectado.
4. Transfiere la carpeta preparada con VitaShell (USB o FTP) a `ux0:data/oblivion/`. Evita carpetas adicionales anidadas: `Data/Oblivion.esm` debe estar directamente bajo esa ruta, con `env.txt`, `Oblivion_default.ini` y `pc-setup-manifest.json` junto a Data.
5. Comprueba el compilador de shaders en la ruta indicada. Instala el VPK con VitaShell y abre el juego. El menú debe indicar p983 (LiveArea 09.83).
6. En el menú principal pulsa Cuadrado para preparar los 132 shaders, espera a que termine, cierra completamente la aplicación y vuelve a abrirla. Selecciona Nueva partida o Continuar. El reinicio es recomendado, no se ha establecido como obligatorio. La preparación es opcional.

Al actualizar desde v0.0.1 o v0.0.2, haz copias de seguridad e instala el nuevo VPK encima del anterior. Si convertiste vídeos con V3, vuelve a ejecutar la herramienta 3.1 en la misma carpeta de destino preparada. No modifica los archivos originales del PC. La actualización de v0.0.2 a v0.0.3 solo se comprobó en emulador. [Actualización y reversión](ES-UPGRADE.md)

### Cambiar de idioma

Un solo VPK para inglés, francés, alemán, italiano y español. Inglés, francés e italiano se probaron en Vita física; alemán y español solo en Vita3K. La instalación italiana necesitó un segundo intento de preparación de shaders. Las voces dependen de los archivos PC originales. Al cambiar de idioma, renombra la carpeta antigua `ux0:data/oblivion/` como copia de seguridad, transfiere los nuevos archivos y no mezcles archivos de distintos idiomas. La migración de partidas entre idiomas no se ha validado por separado.

### ¿Sin Windows?

El [método manual experimental](ES-INSTALLATION.md) no se ha verificado en hardware con p513/p589/p983. Requiere tus archivos originales y puede no generar toda la configuración de la herramienta Windows. El método Windows sigue siendo el recomendado.

[Tutorial independiente de ALEX IS A DEAD MAN](https://youtu.be/Qo_b254JDtw) · [38 minutos de gameplay en una Vita real (p513)](https://youtu.be/78SwY0XnNrE)

## FAQ y problemas conocidos

| Pregunta | Respuesta |
| --- | --- |
| ¿Funciona a 30 FPS? | Algunas escenas alcanzan unos 30 FPS, pero otras son mucho más lentas, especialmente con multitudes, luces y combates. 30 FPS estables son un objetivo. |
| ¿Qué es GXM? | Un acceso más directo al chip gráfico de Vita. |
| ¿Resolución adaptativa? | La resolución 3D puede reducirse para mejorar el rendimiento y luego la imagen se amplía al tamaño de la pantalla. |
| ¿Caché de shaders? | Reutiliza programas gráficos ya preparados. |
| ¿La preparación se detiene antes de 132? | Pulsa Cuadrado otra vez; se conservan los resultados anteriores. |
| ¿Cierre o bloqueo? | Reinicia y carga una partida. Una prueba automática con guardias se bloqueó en Slim; el juego manual no lo había reproducido. Causa sin resolver. |
| ¿Cargas largas? | Optimización en curso. Muchos cambios de zona pueden causar problemas de memoria. |
| ¿Gráficos o sonido ausentes? | Algunos shaders se compilan durante el juego. Puede haber errores gráficos y de audio; los vídeos BIK originales no se reproducen. |
| ¿Dónde están las partidas? | En `ux0:data/oblivion/My Games/Oblivion/`; los logros se guardan por separado en la carpeta de datos. |
| ¿Necesito todos los DLC? | No; el juego base está previsto, pero la referencia probada incluye los diez. |

Los ajustes gráficos se pueden cambiar en el juego. De forma predeterminada: resolución adaptativa hasta el 50%, límite de 30 FPS y efectos reducidos. Los FPS del emulador no son mediciones de una Vita física.

[Todos los problemas conocidos](ES-KNOWN-ISSUES.md) · [FAQ](ES-FAQ.md) · [Pruebas de rendimiento](ES-TECHNICAL.md)

## Comentarios y créditos

[Informar de un error](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml). Incluye modelo Vita, versión, edición PC, idioma y pasos para reproducirlo. Revisa los logs por información privada y no subas archivos originales del juego. No se garantizan respuestas ni correcciones.

¡Gracias a los desarrolladores de los proyectos originales, a ALEX IS A DEAD MAN y a la comunidad! [Créditos e historial](ES-CREDITS.md) · [Historial de desarrollo y fotos](ES-CREDITS.md).

Proyecto no oficial, sin afiliación con Bethesda ni PlayStation. ¡Diviértete y guarda a menudo! ❤️🐇
