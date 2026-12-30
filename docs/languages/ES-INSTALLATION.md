# Instalación — Oblivion Ultimate Vita Edition

[Inicio](ES.md) · [Instalación](ES-INSTALLATION.md) · [FAQ](ES-FAQ.md) · [Problemas conocidos](ES-KNOWN-ISSUES.md) · [Actualización / reversión](ES-UPGRADE.md) · [Notas de versión y descargas](ES-RELEASE.md) · [Técnica y rendimiento](ES-TECHNICAL.md) · [Créditos e historial](ES-CREDITS.md)

[English](../../INSTALLATION.md) · [Deutsch](DE-INSTALLATION.md) · [Français](FR-INSTALLATION.md) · [Italiano](IT-INSTALLATION.md) · [Español](ES-INSTALLATION.md)

Documentación v0.0.3 (p983). La interfaz de GitHub, los vídeos externos y los informes históricos originales pueden seguir en inglés.

**Requisitos:** Vita compatible con homebrew (HENkaku/taiHEN), VitaShell, tus archivos PC originales, aproximadamente 6 GB de almacenamiento más espacio para partidas y cachés, y el compilador de shaders extraído de tu propia consola en `ur0:data/libshacccg.suprx`. Windows es necesario para la herramienta recomendada.

Referencia probada: Steam GOTY Deluxe, versión original 1.2.0.416 (AppID 22330, BuildID 1510065). GOTY y el juego base sin DLC están previstos, pero no se han validado por separado en hardware. Usuarios indican que GOG GOTY funciona, pero no se ha verificado de forma independiente; DVD y PS TV sin probar.  Los mods Windows DLL/OBSE no son compatibles.

### Método Windows recomendado

- [Aplicación Vita (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk)
- [Herramienta de preparación Windows 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip)

1. Haz una copia de seguridad de partidas, ajustes y logros, y de la caché de shaders si cambias de idioma.
2. Instala el juego original en el PC. Selecciona el idioma en las propiedades de Steam y espera a que termine la descarga.
3. Extrae la herramienta. Mantén juntos `Prepare Oblivion for PS Vita.cmd` y `prepare.ps1`, `known-files.txt`, ejecuta el CMD y sigue las instrucciones. Confirma el idioma detectado.
4. Copia la carpeta preparada `oblivion` en `ux0:data/` con VitaShell (USB o FTP). Comprueba que exista `ux0:data/oblivion/Data/Oblivion.esm` y evita carpetas anidadas adicionales. `env.txt`, `Oblivion_default.ini` y `pc-setup-manifest.json` están junto a `Data`.
5. Comprueba el compilador de shaders en la ruta indicada. Instala el VPK con VitaShell y abre el juego. El menú debe indicar p983 (LiveArea 09.83).
6. En el menú principal pulsa Cuadrado para preparar los 132 shaders, espera a que termine, cierra completamente la aplicación y vuelve a abrirla. Selecciona Nueva partida o Continuar. El reinicio es recomendado, no se ha establecido como obligatorio. La preparación es opcional.

Al actualizar desde v0.0.1 o v0.0.2, haz copias de seguridad e instala el nuevo VPK encima del anterior. Si convertiste vídeos con V3, vuelve a ejecutar la herramienta 3.1 en la misma carpeta de destino preparada. No modifica los archivos originales del PC. La actualización de v0.0.2 a v0.0.3 solo se comprobó en emulador. [Actualización y reversión](ES-UPGRADE.md)

### Cambiar de idioma

Un solo VPK para inglés, francés, alemán, italiano y español. Inglés, francés e italiano se probaron en Vita física; alemán y español solo en Vita3K. La instalación italiana necesitó un segundo intento de preparación de shaders. Las voces dependen de los archivos PC originales. Al cambiar de idioma, renombra la carpeta antigua `ux0:data/oblivion/` como copia de seguridad, transfiere los nuevos archivos y no mezcles archivos de distintos idiomas. La migración de partidas entre idiomas no se ha validado por separado.


## Instalación manual (experimental)

El método manual es experimental y no se ha verificado en hardware con p513/p589/p983. Haz copias y renombra la carpeta anterior. Copia toda la carpeta PC original `Data` a `ux0:data/oblivion/Data/` y `Oblivion_default.ini` junto a Data. No extraigas los BSA. Comprueba `ur0:data/libshacccg.suprx`, instala el VPK, prepara opcionalmente 132 shaders, reinicia y prueba nueva partida, guardado y carga. Sin el programa Windows pueden faltar `env.txt` y `pc-setup-manifest.json`; no se ha demostrado equivalencia. No inventes configuraciones ni descargues archivos no oficiales. Windows sigue recomendado.

## Ajustes y solución de problemas

Options > Video: límite 30 FPS, resolución 3D adaptativa hasta el 50%, menús nítidos; HDR, reflejos del agua, hierba, terreno lejano, sombras y antialiasing desactivados por defecto. El nivel de calidad del menú de logros se aplica al siguiente arranque. `VITA_PROFILE=performance` recomendado; `balanced` ofrece más detalle a menor velocidad. Si no arranca, comprueba rutas, espacio y compilador. Tras un cierre, reinicia y carga una partida. No borres la caché habitualmente; haz copia antes de reconstruirla.

[Actualización / reversión](ES-UPGRADE.md) · [Problemas conocidos](ES-KNOWN-ISSUES.md)

[Vídeo de la comunidad](https://youtu.be/Qo_b254JDtw)

[Inicio](ES.md)
