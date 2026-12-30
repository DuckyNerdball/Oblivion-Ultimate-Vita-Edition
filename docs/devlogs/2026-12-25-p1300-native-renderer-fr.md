# 25 décembre 2026 — Oblivion: Ultimate Vita Edition — Les débuts du rendu natif (p1300)

*Build de développement interne p1300 · Pas de nouvelle version publique · Aucune date annoncée*

[Retour au projet](../languages/FR.md) · [Journal précédent](2026-12-22-p1126-p1143-development-update-fr.md) · [Journal suivant](2026-12-30-end-of-december-fr.md)

[English](2026-12-25-p1300-native-renderer.md) · [Deutsch](2026-12-25-p1300-native-renderer-de.md) · [Français](2026-12-25-p1300-native-renderer-fr.md) · [Italiano](2026-12-25-p1300-native-renderer-it.md) · [Español](2026-12-25-p1300-native-renderer-es.md)

## Qu'est-ce que cela change pour les joueurs ?

- **Ce qui s'améliore :** La même boutique sans personnages visibles est passée d'environ 24 à 58 FPS en pleine résolution sur une vraie Vita. Certaines pièces sont nettement plus fluides.
- **Ce qui reste à faire :** Les personnages ralentissent encore le jeu, certains angles en vue subjective donnent un écran noir et l'extérieur utilise toujours l'ancien moteur de rendu.
- **Disponibilité :** C'est un test de développement, pas un téléchargement. Les 60 FPS stables sont l'objectif, pas les performances actuelles en jeu.

Joyeux Noël ! 🎄 Aujourd'hui, la Vita reçoit un beau cadeau : un premier grand pas vers une nouvelle façon d'afficher le monde d'Oblivion.

Ces captures proviennent d'un test matériel automatique du build p1300, sur ma véritable PS Vita OLED (PCH-1000), le 25 décembre. Elles ne viennent pas d'un émulateur. Le compteur en haut à droite indique les FPS en direct et le temps moyen par image pour chaque test. Les mesures sont sans limite de FPS, en 960×544 natif ; le jeu normal reste limité à 30 FPS.

## Une nouvelle façon d'afficher le monde

Au lieu de faire passer le rendu du moteur PC par une couche de traduction, nous affichons les pièces directement sur le GPU de la Vita (GXM). Un outil PC fusionne la géométrie au format du GPU et précalcule l'éclairage.

Chez Rindir's Staffs, avec la même caméra fixe et sans personnage visible, le temps moyen par image est passé de **42,0 à 17,3 ms (environ 24 → 58 FPS)**. L'attente GPU est passée d'environ 36 ms par image à moins d'une demi-milliseconde ; le thread principal du CPU, autour de 17 ms, est désormais la limite de ce test.

Avec le temps qui s'écoule et une caméra subjective mobile, Rindir's Staffs a atteint environ 18 ms de moyenne (~55 FPS) et l'Office of Imperial Commerce environ 14 ms (~71 FPS).

Le moteur d'Oblivion reste le cerveau : quêtes, scripts, IA, sauvegardes et menus sont inchangés. Seul le rendu est remplacé, progressivement. L'outil PC a préparé les 1 916 intérieurs et 91 cellules extérieures ; la validation sur console suit. Les têtes précalculées ont réduit leur temps de construction d'environ 6,5 à 1,2 seconde dans l'émulateur (vérification fonctionnelle seulement ; mesure sur la console en cours).

Merci à [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita) : sa v1.1 a montré la voie en affichant nativement un monde Bethesda à 60 FPS sur Vita ; ses techniques de sélection des lumières et d'ombrage des personnages sont adaptées ici.

## En toute honnêteté

Près d'un PNJ, on tombe encore à environ 19–26 FPS contre 60–70 sans PNJ. Les personnages utilisent l'ancien rendu ; le rendu natif des personnages est en cours. Sous certains angles en vue subjective, la pièce devient noire (pas vraiment l'amélioration d'éclairage espérée 😅). Le bug est reproductible depuis une sauvegarde, deux causes ont été trouvées et le correctif est en test. Dehors, l'ancien rendu reste limité par le CPU. La capture des images provoquait certaines saccades mesurées ; ces photogrammes sont maintenant exclus.

## La suite

Corriger l'écran noir, afficher les personnages directement via GXM, puis s'attaquer aux extérieurs. L'objectif : **60 FPS stables en pleine résolution**, sans grandes variations, pas seulement une bonne moyenne.

## Captures — véritable PS Vita OLED

*00 est une comparaison côte à côte réalisée à partir des captures sur console. Les valeurs de l'overlay proviennent de tests individuels et peuvent différer des moyennes résumées.*

[![00 — Rindir's Staffs : même vue fixe, ancien rendu et rendu natif (sans personnage visible) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/00-before-after-rindir.png)](../images/2026-12-25-p1300/00-before-after-rindir.png)<br>**00 — Rindir's Staffs : même vue fixe, ancien rendu et rendu natif (sans personnage visible)**

| | |
| --- | --- |
| [![01 — Ancien rendu : ~24 FPS (42,0 ms) — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/01-rindir-old-renderer.png)](../images/2026-12-25-p1300/01-rindir-old-renderer.png)<br>**01 — Ancien rendu : ~24 FPS (42,0 ms)** | [![02 — Rendu natif : ~58 FPS (17,3 ms), même vue — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/02-rindir-native-renderer.png)](../images/2026-12-25-p1300/02-rindir-native-renderer.png)<br>**02 — Rendu natif : ~58 FPS (17,3 ms), même vue** |

| | |
| --- | --- |
| [![03 — Rindir's Staffs, test natif en vue subjective à caméra libre, temps actif — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/03-rindir-first-person-native.png)](../images/2026-12-25-p1300/03-rindir-first-person-native.png)<br>**03 — Rindir's Staffs, test natif en vue subjective à caméra libre, temps actif** | [![04 — Troisième personne : le joueur et Rindir utilisent encore l'ancien rendu — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/04-rindir-third-person-native.png)](../images/2026-12-25-p1300/04-rindir-third-person-native.png)<br>**04 — Troisième personne : le joueur et Rindir utilisent encore l'ancien rendu** |

| | |
| --- | --- |
| [![05 — Office of Imperial Commerce, vue subjective native ; moyenne ~71 FPS en caméra libre — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)](../images/2026-12-25-p1300/05-office-imperial-commerce-native.png)<br>**05 — Office of Imperial Commerce, vue subjective native ; moyenne ~71 FPS en caméra libre** | [![06 — Passage forcé par vitaGL : pièce noire, confirmant la nécessité du GXM direct — PS Vita OLED (PCH-1000), p1300](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)](../images/2026-12-25-p1300/06-bug-black-room-vitagl-route.png)<br>**06 — Passage forcé par vitaGL : pièce noire, confirmant la nécessité du GXM direct** |

Merci pour votre soutien et bonnes fêtes à tous ! On continue. 🐇
