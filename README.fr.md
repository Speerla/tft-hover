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
- Fiches en français ou en anglais, selon la langue Twitch de chaque viewer.
- Chaque fiche attend le délai du stream de ce viewer : elle colle à l'image qu'il voit, pas à ton écran en direct.
- Pour les viewers sur ordinateur. L'appli mobile de Twitch n'affiche pas les extensions en overlay.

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

Robin, développeur indépendant qui joue beaucoup à TFT. Gratuit, sans pub, sans compte.

[Confidentialité](https://tft-hover-relay.vercel.app/privacy.html) · [Conditions](https://tft-hover-relay.vercel.app/terms.html)

---

<sub>TFT Hover isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
