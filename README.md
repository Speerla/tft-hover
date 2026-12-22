# TFT Hover

**Your viewers hover your stream and read your board.**

TFT Hover is a free Twitch extension for Teamfight Tactics streamers. Someone joins in the middle of a fight, moves the mouse over the stream, and gets the card of whatever is under it: your units and their items, your traits, your shop, the items waiting next to your board.

![TFT Hover on a real game](media/demo.gif)

<sub>A real game (stage 5-5, 1st place), replayed through the extension. Player names are blurred.</sub>

[Version française](README.fr.md)

## What a viewer gets

| | |
|---|---|
| ![Unit card](media/unit.jpg) | ![Trait card](media/trait.jpg) |
| **Your units, in combat too.** Name, stars, cost, traits, the ability at that star level, stats with the items on it. | **Your traits.** What the trait does, every tier, and which of your units count for it. |
| ![Shop card](media/shop.jpg) | ![Item card](media/item.jpg) |
| **Your shop.** The five cards you are looking at, with their ability and stats. | **Your items.** Components and finished items waiting on the left of your board. |

- Click a card to pin it with the full details. A small **TFT** button shows every zone at once.
- Labels follow each viewer's Twitch language, English or French. Ability, trait and item texts are in English for now.
- Each card waits for that viewer's stream delay, so it matches the picture they see, not your live screen.
- Works for viewers on a computer. Twitch does not show overlay extensions in its mobile app.

## The little things

**In the cards**

- **The numbers are for that unit.** Where an ability reads 190/285/440, a 2-star unit shows 285. You read the value that applies, not three to choose from.
- **Items are already counted.** HP, AD, AP, attack speed, armor and MR are worked out with the star level and the items on the unit. What the items add shows in green.
- **Short on hover, full on click.** Hovering gives a compact card. Clicking pins it and opens the rest: item texts, trait tiers, what is missing for the next tier. Escape closes it.
- **Traits know your board.** The tier you reached is highlighted, and in the list of champions the ones you are playing stand out.
- **The bench too.** Each of the nine bench slots has its own zone, with the unit's stars and items.

**On the stream**

- **Invisible until you need it.** No boxes drawn over your game. The zones only show if the viewer turns them on with the TFT button, and the choice is remembered.
- **Cards follow the fight.** When a unit walks, its zone moves with it, and the open card slides along instead of closing and opening again.
- **Small signals.** A trait that changes count or a unit that has just been recognized gets a short golden flash.
- **It makes room.** Zones stay clear of the Twitch player controls, and everything goes away on loading screens.
- **Fewer animations if you asked for it.** It respects the "reduce motion" setting of the viewer's computer.

**On your PC**

- **The game comes first.** The app runs at a lower Windows priority than TFT and your stream encoder.
- **Off means off.** After `!hover off`, the app stops reading your screen until you turn it back on.
- **No wrong screen format.** If TFT is not in 16:9, it says so and shows nothing, rather than cards in the wrong place.
- **It cleans up after itself.** If the app stops, the zones disappear for viewers within about thirty seconds.
- **It keeps up with patches.** My tools check for a new TFT patch every six hours and rebuild the cards. You then get them with the next version of the extension and the app.

## What it never does

- **No scouting.** Enemy boards are never shown.
- **No win rates, no tier lists, no advice.** Nothing that isn't already on your stream.
- **No account linking, no chat bot.** The app reads your chat anonymously to catch `!hover on` and `!hover off`, and never writes in it.
- **No database.** The relay passes the current state to your viewers and keeps nothing.

Viewers see what is already on your screen, in a form they can read. That is the line Riot draws for TFT tools, and TFT Hover stays on it.

## What you do as a streamer

1. Install TFT Hover from the Twitch extensions page and set it as an overlay.
2. Open its configuration page. It shows your key.
3. Run `TFTHover.exe` on your PC and paste the key, once.
4. Play.

`!hover off` in your chat hides it for everyone, `!hover on` brings it back. Your mods can do it too.

If the game doesn't fill your whole stream (camera, custom layout), you tell the configuration page where the game sits, in percent, the same way you place a source in OBS.

Needs Windows and TFT in 16:9.

## How it works

```
Your PC                          Relay                      Twitch
TFTHover.exe   -- state -->      checks your key    -->    the extension on your stream
reads the game screen            one small message         cards delayed to match
and the game's own files         a second, keeps nothing   each viewer's stream
```

The app only reads your own line in the files the game writes on your PC. Nothing about the other players.

## Where it stands

It is in beta, and I test it on my own games. Unit names come from the screen and from the round record the game writes on your PC. It is built to leave a unit blank rather than guess, so in a big late-game fight a few units can stay without a card.

The extension is in testing on Twitch: only accounts on its test list can see it. Before I send it to Twitch review, I am looking for a few TFT streamers to try it on their own stream and tell me what is wrong.

**Want it on your channel?** Message **speerlarob** on Twitch, or [open an issue](../../issues/new). I add you and your mods to the test list and send you the app.

## Who made it

Robin, a solo developer who plays a lot of TFT. I build it under my studio name, [Speerla](https://speerlastudio.com). Free, no ads, no account.

[Privacy](https://tft-hover-relay.vercel.app/privacy.html) · [Terms](https://tft-hover-relay.vercel.app/terms.html)

---

<sub>TFT Hover isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.</sub>
