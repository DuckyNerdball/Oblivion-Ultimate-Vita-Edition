# 21 décembre 2026 — Oblivion: Ultimate Vita Edition — Journal de développement (p1067)

*Build de développement interne p1067 · Pas de version publique · Aucune date de sortie annoncée*

[Retour au projet](../languages/FR.md) · [Journal précédent (anglais)](2026-12-20-v0.0.3-stability-release.md) · [Journal suivant](2026-12-22-p1126-p1143-development-update-fr.md)

[English](2026-12-21-p1067-development-update.md) · [Deutsch](2026-12-21-p1067-development-update-de.md) · [Français](2026-12-21-p1067-development-update-fr.md) · [Italiano](2026-12-21-p1067-development-update-it.md) · [Español](2026-12-21-p1067-development-update-es.md)

## Qu'est-ce que cela change pour les joueurs ?

- **Ce qui s'améliore:** Dans cette version de développement, les portes se chargeaient plus vite lors d'un test dans le marché, les grosses saccades en extérieur étaient moins fréquentes et un problème de commandes sur la vraie console a été corrigé.
- **Ce qui reste à faire:** Une vraie session de jeu sur OLED était plus fluide par endroits, mais atteignait encore environ 24 images par seconde en moyenne. Les boutiques, dialogues, combats et chevaux pouvaient toujours ralentir le jeu.
- **Disponibilité et tests:** Les tests automatiques prolongés étaient encourageants, sans prouver une stabilité complète. C'était un aperçu interne, pas un nouveau téléchargement public.

Aujourd'hui, j'ai enfin pu vraiment jouer avec le nouveau build de développement : environ 26 minutes dans le marché, les boutiques, des dialogues avec les PNJ, un combat contre la garde impériale, du voyage rapide, les écuries et même un cheval volé. Aucun plantage, les chargements aux portes semblent très rapides et les commandes répondent bien.

Les neuf captures ci-dessous viennent de ma véritable PS Vita OLED (PCH-1000), avec le build p1067. Aucune capture d'émulateur. Le petit compteur en haut à droite affiche les FPS en direct. Le jeu est volontairement limité à 30 FPS pour une cadence d'affichage régulière sur l'écran 60 Hz de la Vita.

## Ce qui a été amélioré

Curieusement, les tests automatisés ont raté un bug assez sérieux : les boutons et sticks physiques étaient ignorés dans les builds de développement récents. Les entrées automatisées empruntent un autre chemin, donc c'est en prenant la Vita en main que j'ai découvert le problème. Il est corrigé, et une nouvelle vérification automatique du menu arrête la file de tests s'il réapparaît. Ni v0.0.2 ni v0.0.3 n'étaient concernées.

Voici les mesures d'aujourd'hui, propres à chaque scène, validées sur l'OLED avant d'activer les nouveaux réglages de développement par défaut :

- Boutique de Rindir (scène de test fixe) : 115 → 96 ms par image (19 ms gagnées).
- Marché, à l'arrêt : 33 → 27 ms par image (environ 30 → 37 FPS sans limite).
- Chargement d'une porte au marché : 5,3 → 2,5 secondes, grâce à la préconversion des textures sur PC par l'outil de préparation.
- Images les plus lentes en marchant à l'extérieur : environ 107 → 36 ms, les sons d'ambiance se chargeant désormais en arrière-plan.

Une véritable PS Vita Slim a également passé un test de stress automatisé de 2 heures et 57 minutes (chargements, portes et combats), sans plantage ni augmentation de la mémoire après la première heure. 23 autres sessions automatisées sur OLED se sont déroulées sans plantage.

Sur émulateur, 184 des 185 points de contrôle de quêtes — quête principale, guildes, Shivering Isles et Knights of the Nine — sont accessibles avec sauvegarde/chargement fonctionnels. Ils ont été atteints via des commandes de console, pas en jouant les quêtes.

## Où en sont réellement les performances ?

Ma session de jeu a tourné en moyenne à environ 24 FPS, avec près de 44 % du temps à la limite des 30 FPS. La résolution dynamique est souvent descendue sous la résolution maximale pour maintenir la fréquence d'images.

Les personnages restent coûteux à afficher : les gros plans en dialogue peuvent descendre à environ 12 FPS, les groupes de chevaux ou les combats contre des gardes à environ 8–13 FPS. Après l'entrée dans une nouvelle zone, la fréquence d'images démarre bas et remonte vers 30 en 1 à 2 minutes.

Quelques petits bugs subsistent : les chevaux marchent uniquement (pas encore de galop), le bord d'un tapis dans une boutique brille trop et le curseur de la carte clignote sur les marqueurs de voyage rapide.

## La suite

Réduire le coût du rendu des personnages — dialogues, foules, chevaux et création de personnage — pour utiliser les gains à améliorer la netteté plutôt qu'à accepter davantage de flou. L'objectif est 30 FPS à une résolution maximale ou presque. Les tests de stress nocturnes sur console continuent.

## Captures — véritable PS Vita OLED

[![Quartier du marché de la Cité impériale — dialogue avec sous-titres — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/01-market-dialogue.png)](../images/2026-12-21-p1067/01-market-dialogue.png)

*Quartier du marché de la Cité impériale — dialogue avec sous-titres*

| | |
| --- | --- |
| [![Gros plan d'un Khajiit — une des scènes les plus exigeantes — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)](../images/2026-12-21-p1067/02-dialogue-closeup-khajiit.png)<br>**Gros plan d'un Khajiit — une des scènes les plus exigeantes** | [![Combat contre la garde impériale — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/03-market-fight-guards.png)](../images/2026-12-21-p1067/03-market-fight-guards.png)<br>**Combat contre la garde impériale** |

| | |
| --- | --- |
| [![Rue du marché de nuit — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/04-market-street.png)](../images/2026-12-21-p1067/04-market-street.png)<br>**Rue du marché de nuit** | [![Boutique de Rindir — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/05-rindir-shop.png)](../images/2026-12-21-p1067/05-rindir-shop.png)<br>**Boutique de Rindir** |

| | |
| --- | --- |
| [![Intérieur de boutique avec bougies — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/06-shop-candles.png)](../images/2026-12-21-p1067/06-shop-candles.png)<br>**Intérieur de boutique avec bougies** | [![Un cheval volé à la porte de la Cité impériale — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)](../images/2026-12-21-p1067/07-horse-imperial-city-gate.png)<br>**Un cheval volé à la porte de la Cité impériale** |

| | |
| --- | --- |
| [![Promenade à cheval — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/08-horse-riding.png)](../images/2026-12-21-p1067/08-horse-riding.png)<br>**Promenade à cheval** | [![Pont impérial — PS Vita OLED physique, p1067](../images/2026-12-21-p1067/09-imperial-bridge.png)](../images/2026-12-21-p1067/09-imperial-bridge.png)<br>**Pont impérial** |

Merci pour votre soutien, vos retours et votre patience. Le travail continue ! 🐇
