# JaruBuzz — a bumblebee, a ring-shaped garden and six wasp nests

Bizzy the bumblebee flies around a garden whose patches are shaped like a
ring: keep flying one way and you come back to where you started. Knock down
the wasp nests, pick up the nectar they leave and spend it at the Snail Cart.
With every nest down, the Hollow opens, and in it waits the boss of the patch.

It is a side-scrolling shooter where you choose which way to fly, in the
manner of the arcade classics of the eighties. Each patch is a different
corner of the garden, with a look of its own. There are three so far: Clover
Meadow, green under a blue sky, where Lady Scythe waits; Lily Pond, all water
under a jade sky, where Big Strider does; and Cactus Corner, a desert of sand
and cactus pots, the den of Hundred Legs. When Hundred Legs falls, the garden
starts again from the meadow.

Made with the MCP server of JARU IDE.

## How to play

| Key (Windows) | I2C gamepad | What it does |
|---|---|---|
| Arrows | Stick | Fly. Bizzy looks the way she flies, and the screen opens ahead of her |
| Z | A | Sting. Hold it down to keep firing. In the shop, buy. On the title, start; on the game over, carry on |
| X | B | Drop a seed, one for each press. In the shop, leave. On the game over, end the game |
| Esc | — | Quit (Windows only) |

The gamepad buttons are mapped, but the I2C gamepad is switched off in the game
settings: turn it on there to play on a board.

- **Nests**: six in each patch. Some sit on the grass and some hang from the
  canes; in the pond they are made of mud, and sit on lily pads.
  They take many stings, or a few seeds: a seed falls in an arc, so drop it a
  little before the nest.
- **Fruit Flies and Wasps**: a nest that feels Bizzy near sends them out in
  turn. The flies cross the screen in a row. The Wasps come as a wedge, high
  up and faster than Bizzy: when she is close ahead of them they dive to where
  she is, go past and climb back. A whole row or a whole wedge shot down
  leaves a big drop of nectar.
- **The radar** at the top shows the whole ring: where Bizzy is, the nests
  still standing and the cart.
- **Nectar**: every bug and every nest leaves drops. They do not last long.
- **The Snail Cart**: fly low over it to go in. Stings that last a few seconds,
  the Twin Seed, the Conker (a nest down in one hit), faster wings, the Beetle
  Shell (it takes one hit for you) and Royal Jelly (one more life). Everything
  costs more each time you buy it.
- **A hit** costs a life, and with it the bought sting and the Conker.
- **Game over**: with no lives left the game stops and counts down from nine.
  Carry on, and the patch starts again with three lives, half the nectar, no
  points, and without the wings and the Twin Seed. Say no, or let the count run
  out, and it is back to the title, which shows the best score since the game
  was switched on (it is not saved).
- **The Hollow**: with the six nests down it opens. There is no way back out.
- **Lady Scythe**: she hops close, lifts her scythes and cuts. Stay away from
  the cut, and sting her head while she is bowed catching her breath: it is
  the only moment she can be hurt. She cuts twice in a row once she is tired.
- **Lily Pond**: the ground is water. Everything flies a little faster there.
  Its nests send neither Fruit Flies nor Wasps, but rows of **Ladybugs**, which
  fly in loops: each one goes on, curls back over itself and goes on. Two more
  bugs live there:
  - **Bombardier Beetles** walk up and down the lily pads. When Bizzy comes
    near, one lifts its tail and sprays three balls that go up in an arc and
    come down near her. A seed is the way to get rid of one.
  - **Stink Bugs** fly in one at a time, stop a third of a screen from Bizzy
    and shoot three balls aimed at her, twice. Keep moving, or sting it first.
- **Big Strider**: it dashes across the water from one side of the screen to
  the other. Where it stamps on the way, bubbles come up, and a moment later
  a column of water. Then it brakes and rests with its wing cases up: drop
  seeds on its soft back, the only thing that hurts it. Stings bounce off.
- **Cactus Corner**: sand, dunes and cacti under a turquoise sky. Faster again.
  - **Tall cacti stand in the way**: each one is a wall from its tip down to
    the ground. Fly over it. It stops stings and seeds too.
  - **Locusts** are what its nests send: a row of five that comes down to the
    ground and crosses in long hops. Only one row is out at a time, and a few
    quiet seconds follow it: that is when to come down.
  - **Hornet Guards**: each nest has one flying round it. When Bizzy comes
    near, it stops and shakes for a moment, then darts at where she is; after
    that it goes back slowly, and that is the time to shoot it. Another one
    comes later, unless the nest is down.
- **Hundred Legs**: a centipede that goes round a figure of eight filling the
  screen, six rings behind its head. A few stings break a ring, and each ring
  it loses makes it faster. With no rings left, its head can be hurt.

## How it is made

- **Rooms** (Scene Editor): `Zone` is Clover Meadow, `Pond` is Lily Pond and
  `Veggie` is Cactus Corner (it keeps the name it had when it was a vegetable
  patch, and so do its maps, its tile sheet and its tune), each 1600 × 240 with
  the camera set to wrap around. A room only holds the
  scenery: three tile layers for the dithering of the sky, the far shore and
  the plants, each with its own parallax, and the map of the ground with its
  canes. Each patch has its own sheet of tiles.
- **One patch at a time**: going to another patch drops the room and the
  sprites of the one before and loads its own, and the same code runs both:
  where the nests, the cart and the Hollow are comes from a short list for
  each patch.
- **Everything that moves is code**: Bizzy, the stings, the seeds, the bugs,
  the nests and the drops keep their place in the ring in plain lists, and are
  drawn where the screen is. Each kind is one sprite drawn many times.
- **A boss is loaded when the fight starts**: flying into the Hollow drops the
  sprites that only live in the patch and then loads the sheets of its boss;
  leaving the fight does the opposite. The two are never in memory at once.
- **The title and the game over are painted by the code**, not rooms. The title
  is the meadow going by on its own, with the name of the game (the `Logo`
  sprite, only loaded while the title is up) on top. The game over is the game
  as it was when the last life went, still, with a box over it.
- **Code**:
  - `Screen.aru` opens the display (320 × 240).
  - `Text.aru` draws text with the game's own letters (the `Font` sprite), so
    that it looks the same on Windows and on a board.
  - `JaruBuzz.aru` is everything else: the flight and the camera, the pools,
    the nests, the bugs, the shop, the radar, the three fights, the title and
    the game over.
- **Music** (Music Editor): eight tunes. `Title` plays on the title screen,
  `CloverMeadow`, `LilyPond` and `VeggiePatch` in their patches, `Shop` in the
  Snail Cart, `LadyScythe` in the three fights, `Clear` when a boss falls and `GameOver` when
  the last life goes. Only
  one is loaded at a time. The music has three tone channels and
  the drums; the effects have the fourth tone channel and share the noise with
  the drums, with a priority so that a note of the music does not cut them.
- **The sky** is five flat bands painted by the code, under a tile layer that
  dithers one colour into the next: it costs far less on a board than a
  full-screen picture. Each patch has its own five colours, by day and at the
  dusk of its fight, and shares no piece of scenery with another.
