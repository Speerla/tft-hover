# TFT Hover

**Tes viewers survolent ton stream et lisent ton plateau.**

TFT Hover est une extension Twitch gratuite pour les streamers Teamfight Tactics. Quelqu'un arrive en plein combat, passe la souris sur le stream, et lit la fiche de ce qu'il survole : tes unités et leurs objets, tes traits, ta boutique, les objets qui attendent à côté de ton plateau.

![TFT Hover sur une vraie partie](media/demo.gif)

<sub>Une vraie partie (étape 5-5, 1re place), rejouée dans l'extension. Les noms des joueurs sont floutés.</sub>

[English version](README.md)

## Ce que voit le viewer

| | |
|---|---|
| ![Fiche d'unité](media/unit.jpg) | ![Fiche de trait](media/trait.jpg) |
| **Tes unités, en combat aussi.** Nom, étoiles, coût, traits, le sort à son niveau d'étoile, les stats avec ses objets. | **Tes traits.** Ce que fait le trait, chaque palier, et lesquelles de tes unités comptent. |
| ![Fiche de boutique](media/shop.jpg) | ![Fiche d'objet](media/item.jpg) |
| **Ta boutique.** Les cinq cartes que tu regardes, avec leur sort et leurs stats. | **Tes objets.** Composants et objets finis qui attendent à gauche du plateau. |

- Un clic épingle la fiche avec tous les détails. Un petit bouton **TFT** affiche toutes les zones d'un coup.
- Les libellés suivent la langue Twitch de chaque viewer, français ou anglais. Les textes des sorts, des traits et des objets sont en anglais pour l'instant.
- Chaque fiche attend le délai du stream de ce viewer : elle colle à l'image qu'il voit, pas à ton écran en direct.
- Pour les viewers sur ordinateur. L'appli mobile de Twitch n'affiche pas les extensions en overlay.

## Les petits détails

**Dans les fiches**

- **Les chiffres sont ceux de l'unité.** Là où un sort affiche 190/285/440, une unité 2 étoiles montre 285. On lit la valeur qui compte, pas trois au choix.
- **Les objets sont déjà comptés.** PV, AD, AP, vitesse d'attaque, armure et RM sont calculés avec les étoiles et les objets de l'unité. Ce que les objets ajoutent est en vert.
- **Court au survol, complet au clic.** Le survol donne une fiche compacte. Le clic l'épingle et ouvre le reste : textes des objets, paliers des traits, ce qui manque pour le suivant. Échap la ferme.
- **Les traits connaissent ton plateau.** Le palier atteint est mis en avant, et dans la liste des champions, ceux que tu joues ressortent.
- **Le banc aussi.** Chacune des neuf cases du banc a sa zone, avec les étoiles et les objets de l'unité.

**Sur le stream**

- **Invisible tant qu'on n'en a pas besoin.** Aucun cadre dessiné sur ta partie. Les zones ne se voient que si le viewer les allume avec le bouton TFT, et son choix est retenu.
- **Les fiches suivent le combat.** Quand une unité marche, sa zone avance avec elle, et la fiche ouverte glisse au lieu de se fermer et de se rouvrir.
- **De petits signaux.** Un trait dont le compte change ou une unité qui vient d'être reconnue a un bref éclat doré.
- **Elle laisse la place.** Les zones évitent les commandes du lecteur Twitch, et tout s'efface pendant les chargements.
- **Moins d'animations pour ceux qui le demandent.** Elle respecte le réglage « réduire les animations » de l'ordinateur du viewer.

**Sur ton PC**

- **Le jeu passe d'abord.** L'appli tourne avec une priorité Windows plus basse que TFT et que l'encodeur de ton stream.
- **Éteinte, c'est éteinte.** Après `!hover off`, l'appli arrête de lire ton écran jusqu'à ce que tu la rallumes.
- **Pas de fiches décalées.** Si TFT n'est pas en 16:9, elle le dit et n'affiche rien, plutôt que des fiches au mauvais endroit.
- **Elle fait le ménage.** Si l'appli s'arrête, les zones disparaissent chez les viewers en une trentaine de secondes.
- **Elle suit les patchs.** Mes outils vérifient toutes les six heures s'il y a un nouveau patch TFT et refont les fiches. Tu les reçois ensuite avec la version suivante de l'extension et de l'appli.

## Ce qu'elle ne fait jamais

- **Pas de scout.** Les plateaux adverses ne sont jamais affichés.
- **Pas de winrate, pas de tier list, pas de conseil.** Rien qui ne soit pas déjà sur ton stream.
- **Pas de compte à lier, pas de bot.** L'appli lit ton chat en anonyme pour repérer `!hover on` et `!hover off`, et n'y écrit jamais.
- **Pas de base de données.** Le relais transmet l'état du moment à tes viewers et ne garde rien.

Le viewer voit ce qui est déjà sur ton écran, sous une forme qu'il peut lire. C'est la limite que Riot fixe aux outils TFT, et TFT Hover reste dedans.

## Ce que tu fais, côté streamer

1. Installe TFT Hover depuis la page des extensions Twitch et mets-la en overlay.
2. Ouvre sa page de configuration : elle affiche ta clé.
3. Lance `TFTHover.exe` sur ton PC et colle la clé, une seule fois.
4. Joue.

`!hover off` dans ton chat la cache pour tout le monde, `!hover on` la remet. Tes modos peuvent le faire aussi.

Si le jeu ne prend pas tout ton stream (caméra, mise en page perso), tu indiques à la page de configuration où il se trouve, en pourcentage, comme quand tu places une source dans OBS.

Il faut Windows et TFT en 16:9.

## Comment ça marche

```
Ton PC                           Relais                     Twitch
TFTHover.exe   -- état -->       vérifie ta clé     -->    l'extension sur ton stream
lit l'image du jeu               un petit message           fiches retardées pour coller
et les fichiers du jeu           par seconde, rien gardé    au stream de chaque viewer
```

L'appli ne lit que ta propre ligne dans les fichiers que le jeu écrit sur ton PC. Rien sur les autres joueurs.

## Où on en est

C'est une bêta, et je la teste sur mes propres parties. Les noms des unités viennent de l'image et du relevé de manche que le jeu écrit sur ton PC. Elle est faite pour laisser une unité sans fiche plutôt que deviner : dans un gros combat de fin de partie, quelques unités peuvent rester sans fiche.

L'extension est en test chez Twitch : seuls les comptes de sa liste de test la voient. Avant de l'envoyer en revue chez Twitch, je cherche quelques streamers TFT pour l'essayer sur leur propre stream et me dire ce qui cloche.

**Tu la veux sur ta chaîne ?** Écris à **speerlarob** sur Twitch, ou [ouvre une issue](../../issues/new). Je t'ajoute à la liste de test avec tes modos et je t'envoie l'appli.

## Qui l'a faite

Robin, développeur indépendant qui joue beaucoup à TFT. Je la fais sous mon nom de studio, [Speerla](https://speerlastudio.com). Gratuit, sans pub, sans compte.

[Confidentialité](https://tft-hover-relay.vercel.app/privacy.html) · [Conditions](https://tft-hover-relay.vercel.app/terms.html)

---

<sub>TFT Hover isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
