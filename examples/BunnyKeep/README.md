# BunnyKeep

A gang of bunnies has taken over the keep and built a wooden fort in front of
it. You have a catapult and three stones: knock every bunny out of the fort.

The fort is not drawn falling: it falls. Every beam, post and bunny is a body of
the JARU physics engine, so each shot brings it down in a different way.

## How to play

Aim with the **angle** and the **power**, and fire. The white dots show the path
of the stone. A bunny that gets hit hard enough flies off; a beam that gets hit
hard enough breaks. You win when no bunny is left.

| | Windows | JaruCade / JaruGear | LilyGo T4 V1.3 |
|---|---|---|---|
| Angle | Left / Right | Stick left / right | GPIO 38 / 39 |
| Power | Up / Down | Stick up / down | Hold 37 + 38 / 39 |
| Fire | Space | A | Release 37 |
| Restart | R | START | 37 while the stone flies or at the end |
| Demo on / off | D | SELECT | — |

### Points

| | Points |
|---|---|
| A bunny | 1000 |
| The king (the white bunny with the crown, in the cage) | 2000 |
| A broken wooden piece | 150 |
| Each stone left when you win | 500 |

## The catapult

The catapult works like a real one, with two parts you can see:

- **The angle is the stop.** The arm swings forward until it hits the iron stop
  on the wooden quadrant, and the stone leaves the cup at that moment, at right
  angles to the arm. Changing the angle moves the stop along the quadrant.
- **The power is the winch.** More power means the winch pulls the arm further
  down, with the rope tight. The bar under the angle shows it too.

## The bunnies

They are not just targets:

- They blink and twitch an ear while they wait.
- When the stone flies close to them they get scared and shake.
- If a shot misses them, they laugh at you.
- When they are hit they fly off spinning, dizzy, with stars around the head.

## Demo mode

Like the other JARU example games, the level starts playing on its own and
`DEMO` blinks at the top. Touch any control and the game is yours; leave it
alone for ten seconds and the autopilot takes over again.

The autopilot presses the same buttons as you do. To choose a shot it looks at
the highest bunny left (it holds up the rest) and tries powers from high to low
until a parabola goes through it.

## How it is made

- **The level is a room of the Scene Editor:** `Scenes/Keep.scn`. Open it to
  see the fort as it starts: the catapult, every beam and post, the stone base
  and the three bunnies, each one a sprite with its body (`Dynamic`), its mass,
  friction and bounce. The game loads the room by its name with
  `SceneLoad("Keep", Spawn)`, as data, and draws it with `SceneDraw`.
- **What each piece is in the game:** its tag. `Spawn()` in
  `Code/BunnyKeep.aru` gets every object of the room before it is made: a
  `wood` or `stone` piece becomes something that breaks, a `bunny` or the
  `king` something to knock out, and the `catapult` says where the catapult
  stands. The impulse that breaks a piece is its property `breakImpulse`.
- **Physics:** the room has gravity and 60 physics steps a second; the code
  adds eight solver iterations and puts the fort to sleep, so it stands just
  where it was placed until something hits it. The stone rides in the cup as
  a `KINEMATIC` body and becomes `DYNAMIC` with `applyImpulse()` when the arm
  reaches the stop. `onCollision(callback, minImpulse)` decides what breaks.
- **The bunnies:** each one is a sprite with eight frames, its faces. The code
  picks the frame every moment: blinking, scared, laughing or dizzy.
- **Landscape:** two tile layers of the room that share one tileset,
  `Images/Landscape.bmp`. `Maps/Sky.map` is the sky, the far hills and the
  keep; `Maps/Land.map` is the green hills, the grass and the dirt, drawn on
  top. Black is the transparent colour of the tileset.
- **Colours:** every colour is one of the 256 that the double buffer has on the
  ESP32 boards, so the game looks the same on Windows and on a board.

## Changing it

- **The fort:** open `Scenes/Keep.scn` and move, add or remove pieces and
  bunnies. A new piece needs the tag `wood` and a `breakImpulse` property; a
  new bunny, the tag `bunny`. Pieces are placed half a pixel into what holds
  them, so the fort stands from the first frame: keep that when you stack
  a new floor.
- **The shot:** `MIN_ANGLE`, `MAX_ANGLE`, `MIN_POWER` and `MAX_POWER` at the top
  of `Code/BunnyKeep.aru`, and `STONES_PER_LEVEL` for the number of stones.
  Move the catapult in the room and the shot starts from there.
- **How hard things are:** the `breakImpulse` of each object of the room
  (0 never breaks). The bunnies have 105.
