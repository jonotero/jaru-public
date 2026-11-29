# JaruChristmas — a Christmas game to give as a present

Santa flies his sleigh over a snowy village at night and drops a gift down
every chimney. A house that gets its gift lights up its windows. At the end, in
the village square, he drops the star on the big tree, the tree lights up and
the greeting comes out, with a name and a message.

It is meant to be given away: you change the name in one file and build it
again. It suits a child as well as an adult, because nobody can crash.

Made with the MCP server of JARU IDE.

## How to play

| Key (Windows) | I2C gamepad | What it does |
|---|---|---|
| Arrows | Stick | Fly: up, down, and a little forward and back |
| Space | A | Drop a gift. It also starts the game on the title screen |
| Esc | — | Quit (Windows only) |

- **The sleigh** goes forward by itself: the village scrolls by.
- **Gifts** fall forward, so drop them a little before the chimney. There are
  20 houses and the counter keeps track of the ones served. A gift that misses
  lands on the snow and nothing happens.
- **Stars** in the sky are there to be picked up. They are counted apart.
- **Roofs and storm clouds** only push the sleigh away: nobody crashes.
- **The end**: in the square the screen stops. Fly over the tree and drop the
  star on it.

## Giving it to someone else

Only `Code/Greeting.aru` has to change:

```
const GREET_NAME    = "ANNE"
const GREET_MESSAGE = "AND A HAPPY NEW YEAR!"
```

- Upper or lower case does not matter: on screen everything is upper case.
- Letters, digits, spaces, the Ñ and these signs are fine: `/ ! . , ? - : ¡ ¿`.
  Accented vowels are shown without the accent.
- The name can have up to 24 letters (if it does not fit in big letters, it is
  drawn in small ones). The message, up to 50.

## How it is made

- **Rooms** (Scene Editor): `Title`, `Level1` and `Ending`. The level is
  3664 × 240 and has no tilemap of its own: the houses are objects.
- **Houses**: each one is a sprite with two frames, dark and lit. Its props say
  where the mouth of its chimney is, and its code, `HouseAdd(spr, props)`,
  adds it to the list the game checks.
- **Room rules**: picking up a star. Everything else is code.
- **Code**:
  - `Screen.aru` opens the display (320 × 240).
  - `Greeting.aru` is the name and the message.
  - `Text.aru` draws text with the game's own letters (the `Font*` sprites), so
    that it looks the same on Windows and on a board, Ñ included.
  - `JaruChristmas.aru` is the loop: the flight and the camera, the falling
    gifts and the chimneys, the smoke, the snow, the counters and the texts.
- **Music**: `DeckTheHalls.jms` (title), `JingleBells.jms` (level) and
  `WeWishYou.jms` (ending). All three are traditional tunes.
