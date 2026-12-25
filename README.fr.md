# TFT Hover

**Un stream Teamfight Tactics qui se lit à la souris.**

TFT Hover est une extension Twitch gratuite. On passe la souris sur le stream et la fiche de ce qu'on survole s'ouvre : une unité et ses objets, un trait, un augment, la boutique, les objets qui attendent à côté du plateau, le banc. C'est surtout pratique quand on découvre le set, ou qu'on arrive au milieu d'une partie.

![TFT Hover sur une vraie partie](media/exemple-5-1.gif)

<sub>Une vraie partie (étape 5-1, 1re place), montrée sur deux images fixes : la souris et les fiches, c'est l'extension elle-même. Les noms des joueurs sont masqués.</sub>

**[L'essayer à la souris](https://speerlastudio.com/tft-hover)** : l'extension elle-même, sur une manche d'une vraie partie. Rien à installer.

[English version](README.md)

## Ce qu'on peut survoler

| | |
|---|---|
| <img src="media/fiche-fr.webp" alt="Fiche complète d'une unité" width="260"> | ![Fiche d'unité en combat](media/combat-fr.webp) |
| **Les unités, fiche complète.** Un clic ouvre les stats, les traits actifs, chaque objet et le sort. | **Les unités, en combat aussi.** Nom, étoiles, traits et sort. La fiche suit l'unité quand elle bouge. |
| ![Fiche de trait](media/trait-fr.webp) | ![Fiche d'augment](media/augment-fr.webp) |
| **Les traits.** Ce que fait le trait et tous ses paliers. En couleur, les champions déjà sur le plateau. | **Les augments.** Ceux déjà choisis, avec leur texte. Pas de winrate. |
| ![Fiche d'objet](media/objet-fr.webp) | ![Fiche de boutique](media/boutique-fr.webp) |
| **Les objets.** Ceux qui attendent à gauche. Un composant liste les dix objets qu'il permet de faire. | **La boutique.** Les cinq cartes proposées, avec leur sort et leurs stats. |
| ![Fiche du banc](media/banc-fr.webp) | ![Le dernier plateau pendant le carrousel](media/carrousel-fr.webp) |
| **Le banc.** Les neuf cases, avec les étoiles et les objets. | **Le carrousel.** Le dernier plateau du streamer reste consultable. |

- Un clic épingle la fiche avec tous les détails, Échap la ferme. Un petit bouton **TFT** affiche toutes les zones d'un coup.
- Les libellés suivent la langue Twitch de chaque viewer, français ou anglais. Les textes des sorts, des traits, des augments et des objets sont en anglais pour l'instant.
- Chaque fiche attend le délai du stream de ce viewer : elle colle à l'image qu'il a sous les yeux.
- Pour les viewers sur ordinateur. L'appli mobile de Twitch n'affiche pas les extensions en overlay, et elles n'apparaissent pas sur les rediffusions.

## Les petits détails

**Dans les fiches**

- **Les chiffres sont ceux de l'unité.** Là où un sort affiche 190/285/440, une unité 2 étoiles montre 285.
- **Les objets sont déjà comptés.** PV, AD, AP, vitesse d'attaque, armure et RM sont calculés avec les étoiles et les objets de l'unité. Ce que les objets ajoutent est en vert.
- **Les traits connaissent le plateau.** Le palier atteint est mis en avant, les champions joués aussi.

**Sur le stream**

- **Invisible tant qu'on n'en a pas besoin.** Rien n'est dessiné sur la partie. Les zones ne se voient que chez le viewer qui les allume avec le bouton TFT, et son choix est retenu.
- **Des zones à la forme du jeu.** La surbrillance épouse l'hexagone, la case du banc ou la carte de la boutique.
- **Elle laisse la place.** Les zones évitent les commandes du lecteur Twitch, et tout s'efface pendant les chargements.
- **Moins d'animations sur demande.** Elle respecte le réglage « réduire les animations » de l'ordinateur du viewer.

**Sur le PC du streamer**

- **Le jeu passe d'abord.** L'appli tourne avec une priorité Windows plus basse que TFT et que l'encodeur du stream.
- **Éteinte, c'est éteinte.** Après `!hover off`, l'appli arrête de lire l'écran jusqu'à ce qu'on la rallume.
- **Pas de fiches décalées.** Si TFT n'est pas en 16:9, elle le dit et n'affiche rien.
- **Elle fait le ménage.** Si l'appli s'arrête, les zones disparaissent en une trentaine de secondes.
- **Elle suit les patchs.** Mes outils vérifient toutes les six heures s'il y a un nouveau patch TFT et refont les fiches. Elles arrivent avec la version suivante de l'extension et de l'appli.

## Ce qu'elle ne fait jamais

- **Pas de scout.** Les plateaux adverses n'ont jamais de fiche, même quand le streamer va les regarder.
- **Pas de winrate, pas de tier list, pas de conseil.** Rien qui ne soit pas déjà sur le stream.
- **Pas de compte à lier, pas de bot.** L'appli lit le chat en anonyme pour repérer `!hover on` et `!hover off`, et n'y écrit jamais.
- **Pas de base de données.** Le relais transmet l'état du moment et ne garde rien.

Le viewer voit ce qui est déjà sur l'écran du streamer, sous une forme qu'il peut lire. C'est la limite que Riot fixe aux outils TFT, et TFT Hover reste dedans.

## L'installer sur une chaîne

1. Installer TFT Hover sur la chaîne et la mettre en overlay.
2. Ouvrir sa page de configuration : elle affiche une clé.
3. Installer l'appli TFT Hover sur le PC du stream et coller la clé, une seule fois. L'appli n'est pas signée, donc Windows peut afficher un avertissement la première fois : « Informations complémentaires », puis « Exécuter quand même ».
4. Jouer.

`!hover off` dans le chat la cache pour tout le monde, `!hover on` la remet. Les modos peuvent le faire aussi.

Si le jeu ne prend pas tout le stream (caméra, mise en page perso), la page de configuration demande sa position en pourcentage, comme pour placer une source dans OBS.

Il faut Windows et TFT en 16:9.

## Comment ça marche

```
PC du streamer                   Relais                     Twitch
TFTHover.exe   -- état -->       vérifie la clé     -->    l'extension sur le stream
lit l'image du jeu               un petit message           fiches retardées pour coller
et les fichiers du jeu           par seconde, rien gardé    au stream de chaque viewer
```

Les unités sont nommées d'après l'image, par un petit réseau de neurones entraîné sur des parties du set 19, puis vérifiées avec le relevé de manche que le jeu écrit sur le PC. L'appli n'y lit que la ligne du streamer, rien sur les autres joueurs.

## Où on en est

C'est une bêta, et ses erreurs sont comptées. Le 24 décembre 2026, j'ai rejoué six de mes parties que la reconnaissance n'avait jamais vues, puis comparé le résultat au vrai plateau :

| | |
|---|---|
| **98,8 %** | des 15 941 unités avaient le bon nom |
| **13** | avaient un mauvais nom. Les autres sont restées sans fiche : dans le doute, elle ne dit rien |
| **99,2 %** | avaient exactement les bons objets en combat, 98,1 % entre les combats |

Dans un gros combat de fin de partie, quelques unités peuvent donc rester sans fiche.

L'extension est en test chez Twitch : pour l'instant, seuls les comptes de sa liste de test la voient. Avant de l'envoyer en revue chez Twitch, je cherche quelques streamers TFT pour l'essayer sur leur chaîne et me dire ce qui cloche.

**Pour l'avoir sur une chaîne :** un message à **[speerlarob](https://www.twitch.tv/speerlarob)** sur Twitch, ou [une issue ici](../../issues/new). J'ajoute la chaîne et ses modos à la liste de test et j'envoie l'appli.

Ce dépôt est la vitrine du projet : le code n'est pas publié ici.

## Qui l'a faite

Robin, développeur indépendant qui joue beaucoup à TFT. Je la fais sous mon nom de studio, [Speerla](https://speerlastudio.com). Gratuit, sans pub, sans compte.

[Confidentialité](https://tft-hover-relay.vercel.app/privacy.html) · [Conditions](https://tft-hover-relay.vercel.app/terms.html)

---

<sub>TFT Hover isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
