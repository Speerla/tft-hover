# TFT Hover

**Read a Teamfight Tactics stream with your mouse.**

TFT Hover is a free Twitch extension. Move the mouse over the stream and the card of whatever is under it opens: a unit and its items, a trait, an augment, the shop, the items waiting next to the board, the bench. It helps most when the set is new, or when you join in the middle of a game.

![TFT Hover on a real game](media/exemple-5-1.gif)

<sub>A real game (stage 5-1, 1st place), shown on two still images: the mouse and the cards are the extension itself. Player names are hidden.</sub>

**[Try it with your mouse](https://speerlastudio.com/en/tft-hover)**: the extension itself, running on one round of a real game. Nothing to install.

[Version française](README.fr.md)

## What you can hover

| | |
|---|---|
| <img src="media/fiche-en.webp" alt="Full unit card" width="260"> | ![Unit card in combat](media/combat-en.webp) |
| **Units, full card.** One click opens the stats, the active traits, each item and the ability. | **Units, in combat too.** Name, stars, traits and ability. The card follows the unit as it moves. |
| ![Trait card](media/trait-en.webp) | ![Augment card](media/augment-en.webp) |
| **Traits.** What the trait does and every tier. The champions already on the board are in colour. | **Augments.** The ones picked so far, with their text. No win rate. |
| ![Item card](media/objet-en.webp) | ![Shop card](media/boutique-en.webp) |
| **Items.** The ones waiting on the left. A component lists the ten items it can make. | **Shop.** The five cards on offer, with their ability and stats. |
| ![Bench card](media/banc-en.webp) | ![Last board during the carousel](media/carrousel-en.webp) |
| **Bench.** The nine slots, with stars and items. | **Carousel.** The streamer's last board stays readable. |

- Click a card to pin it with the full details, Escape to close it. A small **TFT** button shows every zone at once.
- Labels follow each viewer's Twitch language, English or French. Ability, trait, augment and item texts are in English for now.
- Each card waits for that viewer's stream delay, so it matches the picture on their screen.
- For viewers on a computer. Twitch does not show overlay extensions in its mobile app, and they don't appear on past broadcasts.

## The little things

**In the cards**

- **The numbers are for that unit.** Where an ability reads 190/285/440, a 2-star unit shows 285.
- **Items are already counted.** HP, AD, AP, attack speed, armor and MR are worked out with the star level and the items on the unit. What the items add shows in green.
- **Traits know the board.** The tier reached is highlighted, and so are the champions in play.

**On the stream**

- **Invisible until needed.** Nothing is drawn over the game. The zones only show for a viewer who turns them on with the TFT button, and the choice is remembered.
- **Zones that fit the game.** The highlight takes the shape of the hex, the bench slot or the shop card it sits on.
- **It makes room.** Zones stay clear of the Twitch player controls, and everything goes away on loading screens.
- **Fewer animations on request.** It respects the "reduce motion" setting of the viewer's computer.

**On the streamer's PC**

- **The game comes first.** The app runs at a lower Windows priority than TFT and the stream encoder.
- **Off means off.** After `!hover off`, the app stops reading the screen until it is turned back on.
- **No cards in the wrong place.** If TFT is not in 16:9, it says so and shows nothing.
- **It cleans up after itself.** If the app stops, the zones disappear within about thirty seconds.
- **It keeps up with patches.** My tools check for a new TFT patch every six hours and rebuild the cards. They come with the next version of the extension and the app.

## What it never does

- **No scouting.** Opponents' boards never get a card, even when the streamer goes to look at them.
- **No win rates, no tier lists, no advice.** Nothing that isn't already on the stream.
- **No account linking, no chat bot.** The app reads chat anonymously to catch `!hover on` and `!hover off`, and never writes in it.
- **No database.** The relay passes the current state on and keeps nothing.

Viewers see what is already on the streamer's screen, in a form they can read. That is the line Riot draws for TFT tools, and TFT Hover stays on it.

## Setting it up on a channel

1. Install TFT Hover on the channel and set it as an overlay.
2. Open its configuration page. It shows a key.
3. Install the TFT Hover app on the streaming PC and paste the key, once. The app is not signed, so Windows may show a warning the first time: "More info", then "Run anyway".
4. Play.

`!hover off` in chat hides it for everyone, `!hover on` brings it back. Mods can do it too.

If the game doesn't fill the whole stream (camera, custom layout), the configuration page takes its position in percent, the same way a source is placed in OBS.

Needs Windows and TFT in 16:9.

## How it works

```
Streamer's PC                    Relay                      Twitch
TFTHover.exe   -- state -->      checks the key     -->    the extension on the stream
reads the game screen            one small message         cards delayed to match
and the game's own files         a second, keeps nothing   each viewer's stream
```

Units are named from the picture, by a small neural network trained on set 19 games, then checked against the round record the game writes on the PC. The app only reads the streamer's own line in that record, nothing about the other players.

## Where it stands

It is a beta, and its mistakes are counted. On 24 December 2026 I replayed six of my games that the recognition had never seen and compared the result with the real board:

| | |
|---|---|
| **98.8 %** | of 15,941 units had the right name |
| **13** | had a wrong name. The others were left without a card: when in doubt, it says nothing |
| **99.2 %** | had exactly the right items in combat, 98.1 % between fights |

So in a big late-game fight, a few units can stay without a card.

The extension is in testing on Twitch: for now, only accounts on its test list can see it. Before sending it to Twitch review, I am looking for a few TFT streamers to try it on their own channel and tell me what is wrong.

**Want it on a channel?** Message **[speerlarob](https://www.twitch.tv/speerlarob)** on Twitch, or [open an issue](../../issues/new). I add the channel and its mods to the test list and send the app.

This repository is the project's front page: the code itself is not published here.

## Who made it

Robin, a solo developer who plays a lot of TFT. I build it under my studio name, [Speerla](https://speerlastudio.com). Free, no ads, no account.

[Privacy](https://tft-hover-relay.vercel.app/privacy.html) · [Terms](https://tft-hover-relay.vercel.app/terms.html)

---

<sub>TFT Hover isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
