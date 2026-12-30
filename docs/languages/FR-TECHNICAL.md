# Technique et performances — Oblivion Ultimate Vita Edition

[Accueil](FR.md) · [Installation](FR-INSTALLATION.md) · [FAQ](FR-FAQ.md) · [Problèmes connus](FR-KNOWN-ISSUES.md) · [Mise à jour / retour arrière](FR-UPGRADE.md) · [Notes de version et téléchargements](FR-RELEASE.md) · [Technique et performances](FR-TECHNICAL.md) · [Crédits et historique](FR-CREDITS.md)

[English](../technical/TECHNICAL-GLOSSARY.md) · [Deutsch](DE-TECHNICAL.md) · [Français](FR-TECHNICAL.md) · [Italiano](IT-TECHNICAL.md) · [Español](ES-TECHNICAL.md)

**Pour les joueurs :** réduire les saccades, les chargements et les plantages pendant les combats et les déplacements, sans modifier l’expérience originale. Nous répartissons mieux le travail CPU/GPU, évitons les opérations graphiques répétées et préparons les ressources. Cela ne signifie pas que tout le jeu tourne déjà à 30 FPS.

## Détails techniques pour les développeurs

| Terme | Explication simple | Explication technique |
| --- | --- | --- |
| ARMv7 / natif | Fonctionne directement sur Vita, sans streaming. | Moteur adapté et compilé à partir de TES4Decomp/Viblivion ; pas d’interpréteur d’exécutable Windows. |
| GXM / vitaGL | Accès plus direct au processeur graphique. | Soumission native SceGxm avec repli vitaGL ; traduction des shaders et cache persistant. |
| Draw call / passe d’éclairage | Évite de redessiner inutilement des surfaces. | Soumission des commandes et états côté CPU ; fusion des passes compatibles, limitation des zones de lumière ; vérifier coût GPU et équivalence visuelle. |
| Render thread / recouvrement CPU-GPU | Graphismes et simulation peuvent avancer en parallèle. | Enregistrement/relecture des commandes, snapshots des buffers, mesure de la synchronisation, de l’affinité et de la contre-pression GPU. |
| GPU skinning / FaceGen | Animer et afficher les personnages plus efficacement. | Skinning GPU comme objectif : transformations pondérées par les os dans le pipeline vertex ; optimiser meshes, textures, morphs et durée de vie FaceGen ; préserver animations et matériaux. |
| NEON / SIMD | Plusieurs calculs à la fois. | Instructions vectorielles ARM pour transformations, mémoire et chemins critiques adaptés ; vérifier alignement et équivalence numérique. |
| Streaming / compilation hors ligne | Charger en arrière-plan et préparer sur PC. | I/O asynchrones, décompression, lectures de plugins tamponnées, ressources précompilées, caches et gestion de durée de vie ; compilation hors ligne comme orientation. |
| LOD / visibilité | Moins de détails inutiles au loin. | Culling, géométrie simplifiée, budgets de visibilité et de ressources ; ne pas supprimer silencieusement les acteurs du gameplay. |
| Frame pacing / 1% lows | Moins de saccades même à FPS moyen identique. | Distribution des temps d’image, p95/p99 et queue lente ; méthode des 1% lows définie dans chaque rapport. |
| Cache shader / résolution adaptative | Réutilise les shaders, baisse la résolution si nécessaire. | Programmes persistants ; échelle 3D interne distincte de l’écran/UI. 50% linéaire ≈ 25% des pixels. |

## Mesures physiques — conditions

PS Vita OLED physique (p530), ARM 444 MHz / GPU 222 MHz, bus 222 MHz, crossbar 166 MHz, heap moteur 288 Mo, écran 960×544. Échelle interne 50% ou 100% ; 160 images de jeu par segment stationnaire après 2 s de chauffe, menus/chargements exclus. Réglages expérimentaux, notamment ombres et herbe désactivées. Tests séquentiels, non randomisés. Distinguer p513/p530 et A/B au sein de p530.

## Résultats sélectionnés

| Scène | Échelle | Désactivé / Avant | Activé / Après | Comparaison |
| --- | --- | ---: | ---: | --- |
| Marché | 100% | 29.4 FPS | 31.9 FPS | p530 optimisations combinées A/B |
| Rindir | 50% | 21.7 FPS | 30.3 FPS | p530 optimisations combinées A/B |
| Glenroy | 50% | 9.8 FPS | 12.2 FPS | p530 optimisations combinées A/B |
| Cyrodiil | 100% | 19.0 FPS | 21.6 FPS | p530 optimisations combinées A/B |
| Petit donjon | 50% | 18.2 FPS | 20.5 FPS | p513 → p530 |
| Extérieur | 50% | 26.6 FPS | 31.6 FPS | p513 → p530 |
| Marché | 100% | 29.9 FPS | 31.8 FPS | p513 → p530 |
| Rindir étage | 100% | 80.3 ms | 72.6 ms | p546 GXM désactivé/activé |
| Glenroy, Slim | 50% | 68.7 ms | 63.9 ms | p589 reflets désactivés/auto |
| Glenroy, OLED | 50% | 57.8 ms | 54.4 ms | p589 reflets désactivés/auto |
| Rindir, Slim | 50% | 64.1 ms | 58.1 ms | p589 reflets désactivés/auto |
| Rindir, OLED | 50% | 51.2 ms | 48.6 ms | p589 reflets désactivés/auto |

## Interprétation et limites

Les gains A/B p530 sont combinés, pas uniquement GXM. Rindir à 50% : 46,1 → 33,0 ms/image (+39,6% FPS). Sur p530 (IA figée), l’attente GPU à Rindir est passée de 82,9 à 0,4 ms en passant de 100% à 50% : attente CPU dans GXM, pas temps d’exécution GPU direct. Marché à 50% : IA figée/active 28,1 → 39,9 ms. Extérieur à 50%, IA active : moyenne 32,1 FPS mais 1% low 8,7 FPS. Glenroy exclu du comparatif inter-build : p513 187 draws/62 832 triangles, p530 1 059/404 606, charges différentes. Vérifier caméra, acteurs, échelle et équivalence visuelle. 107/107 segments déclarés terminés ne valident pas tout le jeu. FPS émulateur ≠ console. 30 FPS = 33,3 ms, 40 FPS = 25 ms, 60 FPS = 16,7 ms.

**Nouveau test — 25 décembre (p1300) :** les pièces sont dessinées directement par la puce graphique de la Vita à partir de données préparées sur PC. Même vue d’une boutique sans personnage visible : 42,0 → 17,3 ms/image (environ 24 → 58 FPS) en pleine résolution, sans limite de FPS. Les personnages et les extérieurs utilisent encore l’ancien système. [Journal et images comparatives](../devlogs/2026-12-25-p1300-native-renderer-fr.md). Pas de nouvelle version publique.

**Développement — 30 décembre :** sur OLED réelle (CPU 444 MHz), environ 25–38 FPS dans les intérieurs, dialogues et paysages testés, et environ 11–20 FPS dans les foules et gros combats. Sol des villes corrigé, forêts plus rapides ; limite CPU dans les foules. [Journal et sept captures](../devlogs/2026-12-30-end-of-december-fr.md). Pas de nouvelle version publique.

## Orientations du développement

30 FPS stables d’abord ; à terme, 60 FPS stables en pleine résolution si le matériel le permet. Priorités : rendu correct, coût des personnages et animations, commandes redondantes, visibilité, mémoire, streaming, sauvegardes, quêtes, DLC et audio. Les tests statiques contrôlés et dynamiques se complètent. Validation sur console avant toute revendication de gain ; aucun calendrier ni garantie.

[Rapport original anglais (facultatif): BENCHMARK_RESULTS.md](../technical/BENCHMARK_RESULTS.md) · [Rapport original anglais (facultatif): TECHNICAL-GLOSSARY.md](../technical/TECHNICAL-GLOSSARY.md) · [Notes de version et téléchargements](FR-RELEASE.md)

[Accueil](FR.md)
