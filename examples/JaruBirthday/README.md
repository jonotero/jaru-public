# JaruBirthday — a birthday game to give as a present

A scrolling platformer in which a fox in a party hat crosses a world made of
cake, in two levels (the second one at sunset, with slices of cake that move
and gumdrops in the way), picks up gifts, pops balloons, blows out candles and,
at the end, blows out the ones on the birthday cake. Every gift holds a note from someone who
loves the birthday person, and the cake has the age on its candles. Then the
greeting comes up, with the name, the age and a message.

It is meant to be given away: you change the name, the age and the notes in one
file and build it again. It suits a child as well as an adult, because nobody can die.

Made with the MCP server of JARU IDE.

## How to play

| Key (Windows) | I2C gamepad | What it does |
|---|---|---|
| Left and right arrows | Stick | Walk |
| Space | A | Jump. It also starts the game on the title screen |
| X | B | Blow the way the fox is facing |
| Esc | — | Quit (Windows only) |

- **Gifts**: there are 10 and the counter keeps track of them. Several are off
  the main path: on high platforms, or on ones you have to jump up to. Each
  gift opens a note at the bottom of the screen: "FROM MUM" and what she says.
  Finding all 10 shows "YOU FOUND ALL THE GIFTS!" at the end.
- **Jumping**: hold the button for a high jump, tap it for a hop. The jump
  still works for a moment after walking off an edge, and a press made just
  before landing jumps on landing.
- **Balloons**: they pop when touched. Landing on top of one throws the fox up,
  higher than a jump; a few hang low, over the pits and before the high
  platforms. No gift needs a balloon, so popping one by mistake never leaves a
  gift out of reach.
- **Candles**: they go out when you blow on them, and each one is a wish
  ("WISH!" floats up). There are 20 in the two levels; the counter next to the
  gifts keeps track of them, and making all of them shows "YOU MADE ALL 20
  WISHES!" at the end.
- **Two levels**: the sign with the arrow at the end of the first one leads to
  the second. The gifts, the notes and the wishes go on from one to the other.
- **Slices of cake that move**: some go back and forth over the pits and one
  goes up and down like a lift. The fox rides on them.
- **Gumdrops**: they wobble to and fro on the ground and push the fox back a
  little if it bumps into them. Nothing is lost: jump over them.
- **Falls**: nobody dies. If the fox falls into a pit, it comes back to where it
  was standing a moment before (on solid ground, never on a moving slice).
- **A secret**: somewhere in the second level, too high for a jump, there is a
  golden gift with a secret note. Only a bounce on a balloon reaches it. It is
  not one of the 10 gifts, and nothing is missed without it.
- **The end**: the cake is at the end of the second level. Reaching it is not
  enough: you have to blow out its candles, facing it. After the greeting,
  every note comes up again, one after another, in the order the gifts were
  found, like a book of signatures. The notes of the gifts not found come up
  as "FROM ?", an invitation to play again; the secret one, if found, is last.

## Giving it to someone else

Only `Code/Greeting.aru` has to change:

```
const GREET_NAME    = "ANNE"
const GREET_AGE     = 13
const GREET_MESSAGE = "MANY HAPPY RETURNS!"

var GREET_NOTES = [
    ["MUM", "I LOVE YOU TO THE MOON AND BACK!"],
    ["DAD", "PROUD OF YOU EVERY SINGLE DAY."],
    ...
]
```

- Upper or lower case does not matter: on screen everything is upper case.
- Letters, digits, spaces, the Ñ and these signs are fine: `/ ! . , ? - : ¡ ¿`.
  Accented vowels are shown without the accent. There is no apostrophe.
- The name can have up to 24 letters (if it does not fit in big letters, it is
  drawn in small ones). The message, up to 50.
- The age goes on the cake as number candles, one per digit (up to three).
  With the age set to 0 the age is not shown and the cake keeps its usual three
  candles.
- **The notes**: one per gift, as who it is from and what it says (up to 20 and
  50 letters). They come out in the order the gifts are picked up, wherever the
  gifts are, so the first note is always the first one read. With fewer than 10
  notes the last gifts have none; with `[]` there are no notes at all. A good
  way to fill them is to ask family and friends for one line each.
- **The secret note** (`GREET_SECRET`): the one inside the golden gift. With
  `""` the golden gift is not there.
- **The texts of the game** (`GREET_TXT_...`): every text the player reads,
  from "A GIFT FOR" to "YOU MADE ALL # WISHES!", is in the same file, so the
  game can be given in any language. A `#` is replaced by a number or a name:
  `"# YEARS OLD"` can be `"# AÑOS"`, and `"FROM #"` can be `"DE #"`.
- **The "HAPPY BIRTHDAY!" of the ending** is a picture. To say it in other
  words, give its two lines in `GREET_TXT_BANNER`, such as
  `["FELIZ", "CUMPLEAÑOS!"]`, and they are drawn in big letters instead.

The level does not depend on the age: nothing else needs touching.

## How it is made

- **Rooms** (Scene Editor): `Title`, `Level1`, `Level2` and `Ending`.
  `Level1` is 3840 × 240 (12 screens wide) on the map `Level1.map` and ends at
  the zone `exit`; `Level2` is 1920 × 240 (6 screens) on `Level2.map`, with the
  background `BackgroundDusk.bmp`, and ends at the cake. `Title` and `Ending`
  share `Stage.map`.
- **Room rules**: picking up a gift, popping a balloon, bumping into a gumdrop
  (it calls `GumdropBump`), picking up the golden gift in `Level2` (tag
  `secret`, it calls `SecretFound`) and, in `Level1`, going into `exit` (it
  asks for `Level2`). Everything else is code.
- **Objects that move**: the slices (`MovingCake.spr`, tag `mover`) are
  kinematic bodies with the Patrol behaviour; the gumdrops (`Gumdrop.spr`, tag
  `gumdrop`) have a Sine wave across. The room moves a slice but does not carry
  the fox on it: the code adds to the fox what the slice moved in that frame.
- **Code**:
  - `Screen.aru` opens the display (320 × 240).
  - `Greeting.aru` is the name, the age, the message, the notes, the secret
    note and every text of the game.
  - `Text.aru` draws text with the game's own letters (the `Font*` sprites), so
    that it looks the same on Windows and on a board, Ñ included.
  - `JaruBirthday.aru` is the loop: switching rooms, the animation of the fox,
    coming back after a fall, the jump (short hop, the moment after an edge,
    the press before landing), the bounce on balloons, riding the slices, the
    push of the gumdrops, the puff and the candles, the wishes, the counters,
    the notes of the gifts and the secret one, the book of notes of the
    ending, the age candles of the cake and the confetti.
- **The golden gift** (`GoldGift.spr`): the yellow gift with a cream ribbon
  and a twinkle, on a platform of `Level2.map` over two low balloons.
- **Graphics made for the age**: `Candle.spr` has, after its five frames, the
  number candles 0 to 9 (frames 5–14) and their flame and smoke alone (15–18);
  `Cake.spr` has a fifth frame, the cake without candles, for the code to put
  the age on it.
- **Music**: `Intro.jms` (title), `Party.jms` (the two levels) and
  `Birthday.jms` ("Happy Birthday", at the end).
