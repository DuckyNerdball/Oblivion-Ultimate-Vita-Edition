# Installation — Oblivion Ultimate Vita Edition

[Accueil](FR.md) · [Installation](FR-INSTALLATION.md) · [FAQ](FR-FAQ.md) · [Problèmes connus](FR-KNOWN-ISSUES.md) · [Mise à jour / retour arrière](FR-UPGRADE.md) · [Notes de version et téléchargements](FR-RELEASE.md) · [Technique et performances](FR-TECHNICAL.md) · [Crédits et historique](FR-CREDITS.md)

[English](../../INSTALLATION.md) · [Deutsch](DE-INSTALLATION.md) · [Français](FR-INSTALLATION.md) · [Italiano](IT-INSTALLATION.md) · [Español](ES-INSTALLATION.md)

Documentation v0.0.3 (p983). L’interface GitHub, les vidéos externes et les rapports historiques originaux peuvent rester en anglais.

**Prérequis :** une Vita compatible homebrew (HENkaku/taiHEN), VitaShell, vos fichiers PC originaux, environ 6 Go de stockage plus de la place pour les sauvegardes et caches, et le compilateur de shaders extrait de votre propre console à l’emplacement `ur0:data/libshacccg.suprx`. Windows est nécessaire pour l’outil recommandé.

Référence testée : Steam GOTY Deluxe, version originale 1.2.0.416 (AppID 22330, BuildID 1510065). GOTY et le jeu de base sans DLC sont prévus mais pas validés séparément sur console. GOG GOTY fonctionne selon des joueurs, sans vérification indépendante ; DVD et PS TV non testés.  Les mods Windows DLL/OBSE ne sont pas pris en charge.

### Méthode Windows recommandée

- [Application Vita (.VPK)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Ultimate-Vita-Edition-v0.0.3.vpk)
- [Outil de préparation Windows 3.1 (.ZIP)](https://github.com/patrickrasmussen1996/Oblivion-Ultimate-Vita-Edition/releases/download/v0.0.3/Oblivion-Windows-Preparation-Tool-3.1.zip)

1. Sauvegardez vos parties, paramètres et succès, ainsi que le cache de shaders en cas de changement de langue.
2. Installez le jeu original sur PC. Choisissez la langue dans les propriétés Steam et attendez la fin du téléchargement.
3. Décompressez l’outil. Gardez `Prepare Oblivion for PS Vita.cmd` et `prepare.ps1`, `known-files.txt` ensemble, lancez le fichier CMD et suivez les instructions. Confirmez la langue détectée.
4. Copiez le dossier préparé `oblivion` dans `ux0:data/` avec VitaShell (USB ou FTP). Vérifiez que `ux0:data/oblivion/Data/Oblivion.esm` existe et évitez les dossiers imbriqués supplémentaires. `env.txt`, `Oblivion_default.ini` et `pc-setup-manifest.json` se trouvent à côté de `Data`.
5. Vérifiez le compilateur de shaders au chemin indiqué. Installez le VPK avec VitaShell et lancez le jeu. Le menu doit afficher p983 (LiveArea 09.83).
6. Dans le menu principal, appuyez sur Carré pour préparer les 132 shaders, attendez la fin, fermez complètement l’application puis relancez-la. Choisissez Nouvelle partie ou Continuer. Ce redémarrage est recommandé, pas établi comme obligatoire. La préparation est facultative.

Depuis v0.0.1 ou v0.0.2, sauvegardez vos données et installez le nouveau VPK par-dessus l’ancien. Si vous avez converti des vidéos avec V3, relancez l’outil 3.1 dans le même dossier de destination préparé. Il ne modifie pas les fichiers PC originaux. La mise à jour de v0.0.2 vers v0.0.3 a été vérifiée uniquement dans l’émulateur. [Mise à jour et retour arrière](FR-UPGRADE.md)

### Changer de langue

Un seul VPK pour l’anglais, le français, l’allemand, l’italien et l’espagnol. Anglais, français et italien testés sur console ; allemand et espagnol uniquement dans Vita3K. L’installation italienne a nécessité une seconde tentative de préparation des shaders. Les voix dépendent des fichiers PC originaux. Pour changer de langue, renommez l’ancien dossier `ux0:data/oblivion/` en sauvegarde, transférez les nouveaux fichiers et ne mélangez pas les archives de langues différentes. La migration des sauvegardes entre langues n’a pas été validée séparément.


## Installation manuelle (expérimentale)

La méthode manuelle est expérimentale et non vérifiée sur console avec p513/p589/p983. Sauvegardez vos données et renommez l’ancien dossier. Copiez le dossier PC original `Data` complet vers `ux0:data/oblivion/Data/`, avec `Oblivion_default.ini` à côté. Ne décompressez pas les BSA. Vérifiez `ur0:data/libshacccg.suprx`, installez le VPK, préparez facultativement les 132 shaders, relancez et testez nouvelle partie, sauvegarde et chargement. Sans l’outil Windows, `env.txt` et `pc-setup-manifest.json` peuvent manquer ; l’équivalence n’est pas démontrée. N’inventez pas de configuration ni ne téléchargez de fichiers non officiels. Windows reste recommandé.

## Réglages et dépannage

Options > Video : limite de 30 FPS, résolution 3D adaptative jusqu’à 50 %, menus nets ; HDR, reflets d’eau, herbe, terrain distant, ombres et anticrénelage désactivés par défaut. Le niveau de qualité du menu des succès s’applique au prochain lancement. `VITA_PROFILE=performance` recommandé ; `balanced` est plus détaillé mais plus lent. Si le jeu ne démarre pas, vérifiez chemins, espace et compilateur. Après un plantage, relancez et chargez une sauvegarde. Ne supprimez pas systématiquement le cache ; sauvegardez-le avant reconstruction.

[Mise à jour / retour arrière](FR-UPGRADE.md) · [Problèmes connus](FR-KNOWN-ISSUES.md)

[Vidéo communautaire](https://youtu.be/Qo_b254JDtw)

[Accueil](FR.md)
