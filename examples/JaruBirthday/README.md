# JaruBirthday — a birthday game to give as a present

A scrolling platformer in which a fox in a party hat crosses a world made of
cake, picks up gifts, pops balloons, blows out candles and, at the end, blows
out the ones on the birthday cake. Then the greeting comes up, with the name,
the age and a message.

It is meant to be given away: you change the name in one file and build it
again. It suits a child as well as an adult, because nobody can die.

Made with the MCP server of JARU IDE.

## How to play

| Key (Windows) | I2C gamepad | What it does |
|---|---|---|
| Left and right arrows | Stick | Walk |
| Space | A | Jump. It also starts the game on the title screen |
| X | B | Blow the way the fox is facing |
| Esc | — | Quit (Windows only) |

- **Gifts**: there are 10 and the counter keeps track of them. Several are off
  the main path: on high platforms, or on ones you have to jump up to.
- **Balloons**: they pop when touched. They do not count.
- **Candles**: they go out when you blow on them. They do not count.
- **Falls**: nobody dies. If the fox falls into a pit, it comes back to where it
  was standing a moment before.
- **The end**: reaching the cake is not enough: you have to blow out its
  candles, facing it.

## Giving it to someone else

Only `Code/Greeting.aru` has to change:

```
const GREET_NAME    = "ANNE"
const GREET_AGE     = 13
const GREET_MESSAGE = "MANY HAPPY RETURNS!"
```

- Upper or lower case does not matter: on screen everything is upper case.
- Letters, digits, spaces, the Ñ and these signs are fine: `/ ! . , ? - : ¡ ¿`.
  Accented vowels are shown without the accent.
- The name can have up to 24 letters (if it does not fit in big letters, it is
  drawn in small ones). The message, up to 50.
- With the age set to 0 the age is not shown.

The level does not depend on the age: nothing else needs touching.

## How it is made

- **Rooms** (Scene Editor): `Title`, `Level1` and `Ending`. The level is
  3840 × 240 (12 screens wide) on the map `Level1.map`; the other two share
  `Stage.map`.
- **Room rules**: picking up a gift and popping a balloon. Everything else is
  code.
- **Code**:
  - `Screen.aru` opens the display (320 × 240).
  - `Greeting.aru` is the name, the age and the message.
  - `Text.aru` draws text with the game's own letters (the `Font*` sprites), so
    that it looks the same on Windows and on a board, Ñ included.
  - `JaruBirthday.aru` is the loop: switching rooms, the animation of the fox,
    coming back after a fall, the puff and the candles, the counter and the
    confetti.
- **Music**: `Intro.jms` (title), `Party.jms` (level) and `Birthday.jms`
  ("Happy Birthday", at the end).
