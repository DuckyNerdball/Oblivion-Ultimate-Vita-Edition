# 22 décembre 2026 — Oblivion: Ultimate Vita Edition — Journal de développement (p1126 / p1143)

*Builds de développement internes p1126 / p1143 · Pas de version publique · Aucune date de sortie annoncée*

[Retour au projet](../languages/FR.md) · [Journal précédent](2026-12-21-p1067-development-update-fr.md) · [Journal suivant](2026-12-25-p1300-native-renderer-fr.md)

[English](2026-12-22-p1126-p1143-development-update.md) · [Deutsch](2026-12-22-p1126-p1143-development-update-de.md) · [Français](2026-12-22-p1126-p1143-development-update-fr.md) · [Italiano](2026-12-22-p1126-p1143-development-update-it.md) · [Español](2026-12-22-p1126-p1143-development-update-es.md)

## Qu'est-ce que cela change pour les joueurs ?

- **Ce qui s'améliore:** Les dialogues sont passés d'environ 10 à 24 FPS lors d'un test sur une vraie Vita, avec une image de résolution réduite. Certains combats sont aussi devenus plus fluides grâce à un affichage moins détaillé des personnages éloignés.
- **Ce qui reste à faire:** En extérieur et dans le marché, le jeu approche par endroits les 30 FPS. La création de personnage, les intérieurs peuplés, les foules et certaines pauses de chargement nécessitent encore beaucoup de travail.
- **Disponibilité et tests:** L'OLED a terminé les 23 sessions de test sans plantage. Le correctif d'un plantage distinct lors du chargement d'une sauvegarde était encore vérifié sur la Slim. Ce sont des versions de développement, pas un nouveau téléchargement public.

Aujourd'hui, deux tests matériels sans surveillance ont tourné sur ma véritable PS Vita OLED (PCH-1000) : 23 sessions au total, aucun plantage sur cette console. Les dix captures ci-dessous ont été prises automatiquement par le système de test, avec les builds p1126 / p1143, et non dans un émulateur. Le compteur en haut à droite indique les FPS en direct et le temps moyen par image pour chaque scénario de test. Le jeu est normalement limité à 30 FPS ; cette limite est désactivée pour ces mesures.

## Le goulot d'étranglement des personnages

On sait enfin pourquoi les personnages sont si coûteux : le GPU de la Vita stocke d'abord les commandes de rendu dans un tampon, que les personnages remplissent, obligeant le GPU à effectuer plusieurs passes. La plupart de nos gains viennent désormais de l'allègement de cette charge.

- **Dialogue :** ~99 → 41 ms de temps moyen par image (~10 → 24 FPS) à 60 % de résolution de rendu. C'est aussi rapide qu'à 50 % et plus joli, donc 60 % devient la nouvelle valeur par défaut en développement.
- **LOD des personnages :** modèles simplifiés à distance. Dans le même combat figé contre la garde impériale, la moyenne est passée de 57,2 à 47,9 ms (-16 %), et les pires images de ~119 à 49 ms. Beaucoup plus fluide. L'outil de préparation PC génère désormais ces modèles en 17 secondes, à l'octet près identiques à ceux que la Vita calculerait, ce qui lui épargne ce travail.
- Une modification distincte de shader a fait passer le combat de 64,5 à 56,5 ms. Prochain test : les deux ensemble.

Crédit à [OpenSK-Vita (j-w-i)](https://github.com/j-w-i/OpenSK-Vita) pour la technique de LOD adaptée.

Certaines idées prometteuses en émulation ont ralenti le matériel réel (un test en ville de 22 ms). Elles ont donc été abandonnées. C'est la vraie Vita qui tranche.

## Stabilité et performances réelles

Une Slim a planté après 54 minutes : le chargement d'une sauvegarde pouvait supprimer par erreur un objet caché partagé par les projectiles magiques. Le correctif a passé les tests en émulation (3/3 plantages sans lui, zéro avec). La confirmation sur la vraie Slim était encore en cours au moment d'écrire ces lignes.

En extérieur et dans le marché, on approche les 30 FPS (~26–30 ms par image). Les intérieurs peuplés à pleine résolution restent à ~64 ms, donc le jeu réduit automatiquement la résolution. La création de personnage reste très lente (~5–6 FPS) ; se retourner à Kvatch peut provoquer des saccades de chargement, et les foules restent trop lourdes. La capture avec 37 PNJ ? ~1–2 FPS. Un test de torture, pas du gameplay. 😅

## La suite

Combiner le LOD et la modification de shader, commencer à dessiner directement les personnages sur le GPU de la Vita (à la manière d'OpenSK) tout en conservant le moteur d'Oblivion pour les quêtes, scripts, IA et sauvegardes, déplacer davantage de préparation sur PC et mesurer la répartition du travail entre les cœurs CPU de la Vita.

## Captures — véritable PS Vita OLED

*Les valeurs affichées proviennent de scénarios de test individuels ; elles peuvent différer des résultats comparatifs résumés ci-dessus.*

| | |
| --- | --- |
| [![01 — Gros plan de Rindir : pleine résolution de rendu — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)](../images/2026-12-22-p1126-p1143/01-dialogue-full-res-before.png)<br>**01 — Gros plan de Rindir : pleine résolution de rendu** | [![02 — Même dialogue : résolution de rendu à 60 % — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)](../images/2026-12-22-p1126-p1143/02-dialogue-60pct-after.png)<br>**02 — Même dialogue : résolution de rendu à 60 %** |

| | |
| --- | --- |
| [![03 — Combat figé contre la garde impériale : LOD des personnages désactivé — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)](../images/2026-12-22-p1126-p1143/03-fight-actor-lod-off.png)<br>**03 — Combat figé contre la garde impériale : LOD des personnages désactivé** | [![04 — Même combat figé : LOD des personnages activé — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)](../images/2026-12-22-p1126-p1143/04-fight-actor-lod-on.png)<br>**04 — Même combat figé : LOD des personnages activé** |

| | |
| --- | --- |
| [![05 — Boutique de Rindir avec deux PNJ — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)](../images/2026-12-22-p1126-p1143/05-rindirs-shop.png)<br>**05 — Boutique de Rindir avec deux PNJ** | [![06 — Camp de réfugiés de Kvatch (Hirtel) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)](../images/2026-12-22-p1126-p1143/06-kvatch-camp-hirtel.png)<br>**06 — Camp de réfugiés de Kvatch (Hirtel)** |

| | |
| --- | --- |
| [![07 — Extérieur près de la Cité impériale — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/07-outdoors.png)](../images/2026-12-22-p1126-p1143/07-outdoors.png)<br>**07 — Extérieur près de la Cité impériale** | [![08 — Cheydinhal — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)](../images/2026-12-22-p1126-p1143/08-cheydinhal.png)<br>**08 — Cheydinhal** |

| | |
| --- | --- |
| [![09 — Création de personnage (toujours ~5–6 FPS) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/09-character-creation.png)](../images/2026-12-22-p1126-p1143/09-character-creation.png)<br>**09 — Création de personnage (toujours ~5–6 FPS)** | [![10 — Test de torture volontaire avec 37 PNJ (~1–2 FPS, pas du gameplay) — PS Vita OLED (PCH-1000), p1126 / p1143](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)](../images/2026-12-22-p1126-p1143/10-crowd-stress-test-37-npcs.png)<br>**10 — Test de torture volontaire avec 37 PNJ (~1–2 FPS, pas du gameplay)** |

Merci pour votre soutien, vos retours et votre patience. On continue ! 🐇
