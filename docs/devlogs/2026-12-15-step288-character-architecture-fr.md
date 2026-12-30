# 15 décembre 2026 — STEP288 : le prochain défi est le rendu des personnages

**D’un portage natif jouable à un moteur progressivement spécialisé pour la Vita.**

*État du développement en soirée. Version publique : v0.0.2 (p589). Test sur console : p610, PS Vita Slim. Dernière compilation interne confirmée : p620. Pas de nouvelle version.*

[English](2026-12-15-step288-character-architecture.md) · [Deutsch](2026-12-15-step288-character-architecture-de.md) · [Français](2026-12-15-step288-character-architecture-fr.md) · [Italiano](2026-12-15-step288-character-architecture-it.md) · [Español](2026-12-15-step288-character-architecture-es.md)

[Accueil](../languages/FR.md) · [Technique et performances](../languages/FR-TECHNICAL.md) · [Notes de version](../languages/FR-RELEASE.md) · [Journal précédent (anglais)](2026-12-14-step286-engine-progress.md) · [Journal suivant (anglais)](2026-12-16-step288-hardware-progress.md)

## Qu'est-ce que cela change pour les joueurs ?

- **Ce qui s'améliore:** La v0.0.2 apportait cinq langues de jeu et un nouvel outil de préparation sur PC. Certaines zones étaient déjà fluides sur une vraie Vita.
- **Ce qui reste à faire:** Les combats contre les gardes ou les rencontres avec plusieurs personnages pouvaient encore ralentir fortement le jeu. Les tests de combat internes étaient encourageants, mais les anciens plantages et blocages n'étaient pas encore considérés comme résolus.
- **Disponibilité et tests:** Le travail a commencé pour afficher les personnages plus rapidement sans changer les quêtes, les combats ni le monde d'origine. Ces nouveautés n'étaient pas encore une mise à jour publique.

La v0.0.2 est sortie aujourd’hui avec l’outil V3, cinq langues et les améliorations déjà testées. Merci à la communauté ! Une visite imprévue en prison est devenue un excellent indice pour l’optimisation. 🐇

## Ce que les tests sur console ont montré

Certaines zones atteignent environ 30 FPS en jouant et en se déplaçant. Les personnages et le combat restent un obstacle majeur : dans la même cellule, les performances sont passées de 30 à environ 13–15 FPS lorsque deux gardes ont attaqué le joueur.

<div align="center">
<img src="../images/v0.0.1/goblin%20fight.png" width="650" alt="Ancienne photo de combat sur Vita réelle">
<p><em>Photo historique p513, pas une capture du test en prison d’aujourd’hui.</em></p>
</div>

| Session Slim (p610) | Résultat |
| --- | --- |
| 7, arrestation naturelle | Bonne boutique et sortie, aucun plantage ; aucune prime ni combat. Reproduction après combat invalide. |
| 8, arrestations forcées | Trois combats et sorties, 87 attaques, quatre adversaires tués, aucun plantage ; intervention manuelle nécessaire dans un dialogue extérieur. |
| 9, ancienne purge mémoire | 42 attaques, deux adversaires tués, une sortie sans plantage. Emprisonnement imprévu, comparaison incomplète. |

p610 refuse les portes d’une autre cellule et conserve l’intérieur qui vient d’être quitté lors de la nouvelle purge. Session 7 : tas mémoire 162 → 155 Mo, zéro intérieur libéré ; session 9 avec ancienne purge : 177 → 160 Mo, un intérieur libéré. La cause du plantage précédent n’est pas établie ; le blocage initial et le plantage ultérieur restent à étudier.

| Combat (session 8) | FPS | Draw calls/image | Triangles/image |
| --- | ---: | ---: | ---: |
| 1 | 22,3 | 236 | 235 420 |
| 2 | 18,9 | 368 | 352 010 |
| 3 | 16,0 | 418 | 496 109 |

Échelle interne adaptative d’environ 50–70 %, ARM 444 MHz / GPU 222 MHz, limite de 30 FPS. Caméra, combat et corps présents ont changé : ce n’est pas une comparaison A/B contrôlée.

## La prison révèle le coût des personnages

Le script a choisi l’emprisonnement par erreur. La vérification de cellule a correctement arrêté le test à The Bastion (0002C17C). Après un crochetage raté manuellement, deux gardes ont attaqué le joueur. Le jeu a été fermé manuellement.

À une échelle observée de 70 %, une fenêtre RHI en combat indique 72,7 ms/image (13,8 FPS), 62,7 ms d’activité du thread de rendu, 503 appels de dessin et, selon l’analyse interne, 471 appels GXM natifs par image. Environ 79 transferts de palettes d’os par image en combat. L’IA devient aussi plus coûteuse. Le temps du thread de rendu n’est pas une mesure pure du GPU ; les temps qui se chevauchent ne s’additionnent pas directement.

En clair : rendre les mêmes gardes moins coûteux, plutôt que les supprimer ou dégrader les graphismes.

## Développement technique et suite

p615/p616 vérifie distance, rotation de caméra, changements de cellule et attaques. Vita3K a correctement rejeté l’immobilité et validé marche, rotation et porte. Un problème à la boucle 15 du test long p617 est en cours d’analyse. p620 compile avec politiques explicites d’arrestation et contrôles de cellule ; validation, dont les autres langues, encore nécessaire.

Un garde proche ajoute environ 44 appels de dessin et 57–78 milliers de triangles dans un donjon contrôlé sur Vita3K. La fusion expérimentale AD3 + texture est implémentée, mais les différences de couleur restent à résoudre ; désactivée par défaut. Aucun gain FPS sur console n’est établi.

<details>
<summary><strong>Objectifs d’architecture pour les développeurs</strong></summary>

Un pipeline de rendu natif des personnages, optionnel, sera développé à côté de l’existant : géométrie GXM persistante, paquets de rendu réutilisables, skinning GPU, réutilisation des palettes d’os, fusion d’éclairages, caches de matériaux/shaders, préparation des ressources sur PC, FaceGen et équipement, visibilité précoce, ragdolls, NEON et traitement multicœur sûr. Étude et adaptation des implémentations pertinentes d’OpenSK-Vita avec attribution ; aucune intégration complète annoncée. Comparaisons avec 0, 1, 2, 4 et 8 personnages à caméra, éclairage et état équivalents. Vita3K pour la correction, console physique pour les performances.

</details>

Si cette méthode modulaire fonctionne, elle pourra s’appliquer aux autres goulets mesurés : monde, éclairage, streaming, mémoire. Quêtes, IA, combat, physique, dialogues, sauvegardes, audio, dix DLC et cinq langues doivent rester fidèles. Le rendu actuel reste un secours. Objectif initial : 30 FPS stables, puis 40–60 lorsque possible ; 960×544 natif et qualité visuelle sont des objectifs, pas des promesses.

**La version publique reste v0.0.2 (p589). Aucun nouveau VPK ni date annoncés.** ❤️🐇

*Base technique : rapports STEP288 jusqu’à p620 et sessions Slim physiques 7–9 du 15/12/2026.*
