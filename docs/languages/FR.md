<div align="center">

# THE ELDER SCROLLS IV: OBLIVION
### ULTIMATE VITA EDITION

*Cyrodiil sur votre PlayStation Vita.*

</div>

> [!WARNING]
> **Une copie du jeu PC original de 2006 acquise légalement est obligatoire.** Utilisez vos propres fichiers de jeu (par exemple Steam, GOG ou une édition physique PC). Le port ne contient aucune donnée du jeu original. Consultez le [guide d’installation et de compatibilité](FR-INSTALLATION.md) pour connaître les éditions testées.
>
> Ne demandez ni ne partagez de fichiers du jeu original, de données de jeu déjà converties ou de liens de téléchargement non autorisés. Les tickets et commentaires de ce type seront supprimés. Les téléchargements officiels du port et les liens vers les boutiques de jeux légitimes sont les bienvenus.

<div align="center">

<img src="../images/v0.0.1/vita%20menu%20screen%20with%20cover.png" width="720" alt="Photo originale de la PS Vita physique avec p513">

**v0.0.3 · p983 · Pre-Alpha · 20.12.2026**

[Télécharger la version v0.0.3](FR-RELEASE.md)

[Accueil](FR.md) · [Installation](FR-INSTALLATION.md) · [FAQ](FR-FAQ.md) · [Problèmes connus](FR-KNOWN-ISSUES.md) · [Mise à jour / retour arrière](FR-UPGRADE.md) · [Notes de version et téléchargements](FR-RELEASE.md) · [Technique et performances](FR-TECHNICAL.md) · [Crédits et historique](FR-CREDITS.md)

[English](../../README.md) · [Deutsch](DE.md) · [Français](FR.md) · [Italiano](IT.md) · [Español](ES.md)

</div>

**📢 Dernière mise à jour de développement — 25.12.2026**

[**Voir le journal p1300 : rendu natif et captures sur véritable OLED**](../devlogs/2026-12-25-p1300-native-renderer-fr.md)

*Build de développement p1300 · Même vue intérieure en résolution native : ~24 → 58 FPS, sans personnage visible · Pas de nouvelle version publique.*

[Journal précédent — p1126 / p1143](../devlogs/2026-12-22-p1126-p1143-development-update-fr.md) · [p1067](../devlogs/2026-12-21-p1067-development-update-fr.md)


**Mise à jour de stabilité — 20.12.2026**

v0.0.3 (p983) est une mise à jour de stabilité : fuites mémoire, plantages à la porte d’Oblivion, défauts visuels, plantage lié aux vidéos et commandes corrigés. OLED : 56 minutes de jeu libre et deux parcours de Kvatch sans plantage avec p983. Slim : 60 minutes avec RC2 et vérification du démarrage avec p983. Aucune comparaison FPS mesurée avec v0.0.2. L’outil 3.1 ne convertit plus les vidéos par défaut ; 132 shaders, dont 2 simplifiés.

[Nouvelles captures OLED et Slim réelles](../devlogs/2026-12-20-v0.0.3-stability-release.md) · [Notes de version complètes (anglais)](../project/RELEASE-NOTES.md)

## Journal du 15 décembre — STEP288

Tests sur Slim, trois cycles combat/sortie réussis avec p610, la prison comme test de performance des personnages (30 → environ 13–15 FPS) et la nouvelle architecture modulaire. Développement interne, pas de nouvelle version.

[Journal du 15 décembre — STEP288](../devlogs/2026-12-15-step288-character-architecture-fr.md)

Documentation v0.0.3 (p983). L’interface GitHub, les vidéos externes et les rapports historiques originaux peuvent rester en anglais.

> [!IMPORTANT]
> Projet de fans gratuit et non officiel, en pré-alpha instable. Vous devez fournir vos propres fichiers PC du jeu original de 2006, acquis légalement. Des plantages, des chargements longs et des performances variables sont possibles. Sauvegardez souvent dans plusieurs emplacements.

## À propos

Oblivion fonctionne nativement sur PS Vita (ARMv7), sans streaming, Remote Play ni émulation de l’exécutable Windows. Remastered et le prototype PSP annulé ne sont pas pris en charge. C’est le premier projet de portage de Patrick, développé parallèlement à ses études en soins infirmiers, sans promesse de support ni calendrier. 🐇

### Mon objectif à long terme

La pré-alpha actuelle est instable et peut souffrir de faibles fréquences d’images, de plantages et de longs chargements. Une preuve de faisabilité est une étape précieuse pour tout portage homebrew, mais je ne compte pas m’y arrêter. **Mon objectif à long terme est de terminer le portage et d’atteindre au minimum 30 FPS stables en jeu normal sur une véritable PS Vita, y compris dans les scènes exigeantes avec de nombreux PNJ et pendant les combats.**

Je poursuis des études en soins infirmiers en parallèle du projet, et le temps que je peux consacrer au développement varie. L’absence de garantie de support ou de mises à jour reflète simplement ma volonté d’être honnête quant à mes engagements, et non un manque d’ambition pour terminer le projet. Je ne peux garantir ni date d’achèvement, ni versions régulières, ni support continu, ni l’atteinte de cet objectif de performance. Je souhaite continuer à y travailler dans la mesure où mon temps et la faisabilité technique le permettent.

## Nouveautés

Le journal de succès comporte 660 définitions, dont 481 avec des déclencheurs implémentés, encore à valider individuellement. Les trophées natifs Vita sont expérimentaux et désactivés par défaut.

Le tutoriel original a été terminé sur une Slim physique avec p513. Exploration, combats, dialogues, voyage rapide et chargement des dix extensions officielles ont été démontrés. Le jeu complet et toutes les quêtes des DLC restent à valider.

<table><tr><td width="50%"><img src="../images/v0.0.1/entering%20cyrodill.png" width="100%" alt="Cyrodiil sur une vraie Vita (p513)"><br>Cyrodiil sur une vraie Vita (p513)</td><td width="50%"><img src="../images/v0.0.1/goblin%20fight.png" width="100%" alt="Combat sur une vraie Vita (p513)"><br>Combat sur une vraie Vita (p513)</td></tr></table>

## Installation – guide rapide

Ce guide localisé résume les étapes essentielles. Le [guide détaillé](FR-INSTALLATION.md) contient les détails d’installation et de compatibilité.

**Prérequis :** une Vita compatible homebrew (HENkaku/taiHEN), VitaShell, vos fichiers PC originaux, environ 6 Go de stockage plus de la place pour les sauvegardes et caches, et le compilateur de shaders extrait de votre propre console à l’emplacement `ur0:data/libshacccg.suprx`. Windows est nécessaire pour l’outil recommandé.

Référence testée : Steam GOTY Deluxe, version originale 1.2.0.416 (AppID 22330, BuildID 1510065). GOTY et le jeu de base sans DLC sont prévus mais pas validés séparément sur console. GOG GOTY fonctionne selon des joueurs, sans vérification indépendante ; DVD et PS TV non testés.  Les mods Windows DLL/OBSE ne sont pas pris en charge.

### Méthode Windows recommandée

- [Application Vita (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk)
- [Outil de préparation Windows 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip)

1. Sauvegardez vos parties, paramètres et succès, ainsi que le cache de shaders en cas de changement de langue.
2. Installez le jeu original sur PC. Choisissez la langue dans les propriétés Steam et attendez la fin du téléchargement.
3. Décompressez l’outil. Gardez `Prepare Oblivion for PS Vita.cmd` et `prepare.ps1`, `known-files.txt` ensemble, lancez le fichier CMD et suivez les instructions. Confirmez la langue détectée.
4. Transférez le dossier préparé avec VitaShell (USB ou FTP) vers `ux0:data/oblivion/`. Évitez les dossiers imbriqués supplémentaires : `Data/Oblivion.esm` doit se trouver directement sous ce chemin, avec `env.txt`, `Oblivion_default.ini` et `pc-setup-manifest.json` à côté de Data.
5. Vérifiez le compilateur de shaders au chemin indiqué. Installez le VPK avec VitaShell et lancez le jeu. Le menu doit afficher p983 (LiveArea 09.83).
6. Dans le menu principal, appuyez sur Carré pour préparer les 132 shaders, attendez la fin, fermez complètement l’application puis relancez-la. Choisissez Nouvelle partie ou Continuer. Ce redémarrage est recommandé, pas établi comme obligatoire. La préparation est facultative.

Depuis v0.0.1 ou v0.0.2, sauvegardez vos données et installez le nouveau VPK par-dessus l’ancien. Si vous avez converti des vidéos avec V3, relancez l’outil 3.1 dans le même dossier de destination préparé. Il ne modifie pas les fichiers PC originaux. La mise à jour de v0.0.2 vers v0.0.3 a été vérifiée uniquement dans l’émulateur. [Mise à jour et retour arrière](FR-UPGRADE.md)

### Changer de langue

Un seul VPK pour l’anglais, le français, l’allemand, l’italien et l’espagnol. Anglais, français et italien testés sur console ; allemand et espagnol uniquement dans Vita3K. L’installation italienne a nécessité une seconde tentative de préparation des shaders. Les voix dépendent des fichiers PC originaux. Pour changer de langue, renommez l’ancien dossier `ux0:data/oblivion/` en sauvegarde, transférez les nouveaux fichiers et ne mélangez pas les archives de langues différentes. La migration des sauvegardes entre langues n’a pas été validée séparément.

### Sans Windows ?

La [méthode manuelle expérimentale](FR-INSTALLATION.md) n’a pas été vérifiée sur console avec p513/p589/p983. Elle exige vos propres fichiers originaux et peut ne pas générer toute la configuration de l’outil Windows. La méthode Windows reste recommandée.

[Tutoriel indépendant d’ALEX IS A DEAD MAN](https://youtu.be/Qo_b254JDtw) · [38 minutes de gameplay sur console (p513)](https://youtu.be/78SwY0XnNrE)

## FAQ et problèmes connus

| Question | Réponse |
| --- | --- |
| 30 FPS ? | Certaines scènes y arrivent, pas toutes. Les foules, les éclairages et les combats peuvent être beaucoup plus lents. 30 FPS stables restent un objectif. |
| GXM ? | Un accès plus direct à la puce graphique de la Vita. |
| Résolution adaptative ? | La résolution 3D diminue si nécessaire pour améliorer les performances, puis l’image est agrandie à la taille de l’écran. |
| Cache de shaders ? | Réutilise les programmes graphiques déjà préparés. |
| Préparation arrêtée avant 132 ? | Appuyez à nouveau sur Carré ; les résultats précédents sont conservés. |
| Plantage ou blocage ? | Relancez le jeu et chargez une sauvegarde. Un test automatisé avec des gardes a bloqué sur Slim ; le jeu manuel ne l’avait pas reproduit. Cause non résolue. |
| Chargements longs ? | Optimisation en cours. Les déplacements successifs peuvent entraîner des problèmes de mémoire. |
| Graphismes ou son manquants ? | Des shaders peuvent compiler pendant le jeu. Des défauts visuels et audio sont possibles ; les films BIK originaux ne sont pas lus. |
| Où sont mes sauvegardes ? | Dans `ux0:data/oblivion/My Games/Oblivion/` ; les succès sont stockés séparément. |
| Tous les DLC sont-ils requis ? | Non ; le jeu de base est prévu, mais la référence testée inclut les dix DLC. |

Les réglages graphiques sont modifiables dans le jeu. Par défaut : résolution adaptative jusqu’à 50 %, limite de 30 FPS et effets réduits. Les FPS de l’émulateur ne sont pas des mesures sur console.

[Tous les problèmes connus](FR-KNOWN-ISSUES.md) · [FAQ](FR-FAQ.md) · [Mesures](FR-TECHNICAL.md)

## Retours et crédits

[Signaler un bug](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/issues/new?template=bug_report.yml) : indiquez le modèle de Vita, la version, l’édition PC, la langue et les étapes pour reproduire le problème. Vérifiez les informations privées dans les logs ; ne publiez pas les fichiers du jeu original. Aucune réponse ni correction n’est garantie.

Merci aux développeurs en amont, à ALEX IS A DEAD MAN et à la communauté ! [Crédits et historique](FR-CREDITS.md) · [Historique et photos](FR-CREDITS.md).

Projet non officiel, sans affiliation à Bethesda ou PlayStation. Amusez-vous et sauvegardez souvent ! ❤️🐇
