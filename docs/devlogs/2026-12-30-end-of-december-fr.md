# 30 décembre 2026 — Oblivion: Ultimate Vita Edition — Journal de fin décembre

*Développement interne · Pas de nouvelle version publique · Aucune date annoncée*

[Retour au projet](../languages/FR.md) · [Journal précédent](2026-12-25-p1300-native-renderer-fr.md)

[English](2026-12-30-end-of-december.md) · [Deutsch](2026-12-30-end-of-december-de.md) · [Français](2026-12-30-end-of-december-fr.md) · [Italiano](2026-12-30-end-of-december-it.md) · [Español](2026-12-30-end-of-december-es.md)

## Qu’est-ce que cela change pour les joueurs ?

- Le sol des villes est corrigé ; les forêts et le rendu des personnages sont plus rapides.
- Environ 25–38 FPS dans les intérieurs, dialogues et paysages testés. Les gros combats et la foule du quartier du marché restent autour de 11–20 FPS.
- Ces améliorations sont en développement, pas dans la version publique v0.0.3 (p983).

Le jeu n’est toujours pas fluide partout, mais cette semaine a été l’une des plus utiles jusqu’ici. Les villes sont plus belles, les forêts plus fluides. Les foules et les gros combats restent difficiles.

Toutes les mesures ci-dessous proviennent de ma vraie PS Vita OLED (PCH-1000), CPU à 444 MHz, et non d’un émulateur. Le matériel n’est pas modifié. L’objectif reste la résolution native 960×544, la qualité visuelle intacte et sans overclocking. Les résultats sont propres aux scènes testées, pas des moyennes sur tout le jeu.

## Ce qui a progressé

- **Sol des villes :** le sol plat et pâle de la Cité impériale et des autres villes fortifiées est corrigé. Les quartiers affichent de nouveau le terrain texturé d’origine ; à mes yeux, le résultat est aussi beau que l’original.
- **Forêts :** environ 22 % de surface de feuillage en moins à traiter pour l’ombrage, sans différence visible dans les vues testées. Certaines vues gagnent jusqu’à 3–4 ms par image ; les forêts tournent autour de 30 FPS dans ces tests.
- **Rendu des personnages :** la construction des données GPU des parties du corps est plus rapide, avec un gain d’environ 1,5–2 ms par image lors des combats testés.
- **Stabilité :** si le budget de mémoire graphique est dépassé au démarrage, le jeu gère maintenant la situation proprement au lieu de planter.
- **Tests matériels :** l’OLED sert aux mesures de performance, la Slim aux tests de stabilité de plusieurs heures avec des centaines de passages de portes en une session, pour détecter les fuites mémoire et les plantages.

## Où en sommes-nous (honnêtement) ?

La leçon de la semaine : dans les scènes très peuplées, c’est le CPU qui limite les performances, pas le GPU. Alléger les graphismes aide à peine. Le travail va maintenant porter sur l’IA des PNJ, la physique, l’envoi des commandes de rendu et le déplacement du travail adapté hors du cœur CPU principal.

L’objectif reste **30 FPS stables ou plus partout**, en résolution native et pleine qualité, sans overclocking. J’aimerais aller plus haut si la Vita le permet. Pas de date de sortie : les mises à jour viendront quand elles seront prêtes. 🐇

## Captures — véritable OLED

*Sept captures originales en jeu de 960×544 sur une vraie OLED. Les FPS et temps d’image moyens sont les valeurs affichées sur chaque capture, pas une performance soutenue dans toute la zone.*

| | |
| --- | --- |
| [![01 — Gros plan du dialogue avec Rindir — 38,2 FPS (26,17 ms)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)](../images/2026-12-30-end-of-december/01-closeup-dialogue.png)<br>**01 — Gros plan du dialogue avec Rindir — 38,2 FPS (26,17 ms)** | [![02 — Intérieur de la boutique de Rindir — 34,3 FPS (29,19 ms)](../images/2026-12-30-end-of-december/02-rindir-interior.png)](../images/2026-12-30-end-of-december/02-rindir-interior.png)<br>**02 — Intérieur de la boutique de Rindir — 34,3 FPS (29,19 ms)** |

| | |
| --- | --- |
| [![03 — Vue en forêt — 31,7 FPS (31,59 ms)](../images/2026-12-30-end-of-december/03-forest.png)](../images/2026-12-30-end-of-december/03-forest.png)<br>**03 — Vue en forêt — 31,7 FPS (31,59 ms)** | [![04 — Campagne — quartiers des serviteurs — 32,0 FPS (31,21 ms)](../images/2026-12-30-end-of-december/04-countryside-house.png)](../images/2026-12-30-end-of-december/04-countryside-house.png)<br>**04 — Campagne — quartiers des serviteurs — 32,0 FPS (31,21 ms)** |

| | |
| --- | --- |
| [![05 — Campagne ouverte près du lac — 24,8 FPS (40,29 ms)](../images/2026-12-30-end-of-december/05-lake.png)](../images/2026-12-30-end-of-december/05-lake.png)<br>**05 — Campagne ouverte près du lac — 24,8 FPS (40,29 ms)** | [![06 — Cité impériale — sol texturé corrigé — 36,3 FPS (27,58 ms)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)](../images/2026-12-30-end-of-december/06-imperial-city-ground.png)<br>**06 — Cité impériale — sol texturé corrigé — 36,3 FPS (27,58 ms)** |

[![07 — Quartier du marché — foule de PNJ — 11,2 FPS (89,29 ms)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)](../images/2026-12-30-end-of-december/07-market-district-crowd.png)<br>**07 — Quartier du marché — foule de PNJ — 11,2 FPS (89,29 ms)**

> [!WARNING]
> Une copie du jeu PC original de 2006 acquise légalement est nécessaire. Aucune donnée du jeu original n’est incluse. Merci de ne pas demander ni partager les fichiers du jeu, données préconverties ou liens de téléchargement non autorisés.
