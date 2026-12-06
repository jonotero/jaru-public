# Xenaris

A vertical scrolling shooter in the style of the 16-bit Amiga shooters: chrome
ships, big bosses, cash to pick up and a trader who sells you better guns.

Fly down a living spine of bone and flesh, through a steel foundry and into the
crystal heart of the reactor, and destroy the monster waiting at the end of each.

## How to play

Move the ship, hold fire and stay alive. The walls are solid: the rock and the
bones of the spine, the steel and the girders of the foundry stop your ship, and
push it down as they scroll past.

| | Keyboard | Gamepad |
|---|---|---|
| Move | Arrows | Stick |
| Fire (hold) | Space | A |
| Choose in the shop | Up / Down | Stick up / down |
| Buy in the shop | Space | A |
| Quit (Windows) | Esc | — |

You start with three ships and a shield of four blocks at the bottom right. Every
hit takes one block; with none left the ship blows up. The life icons are at the
bottom left.

## The three sectors

1. **The spine** — a cave of bone and purple flesh. Swooping ribwings, drifting
   spore mines, polyps, the Watcher, and at the end the **Marrow Hive**.
2. **The foundry** — steel walls, girders and molten metal. Spinning saw blades,
   crab robots that stop to fire, flak mines that burst into a ring of shots if
   you let them get low, a heavy gunship, and at the end the **Furnace Heart**.
3. **The core** — walls of crystal and **energy barriers** that cross from wall
   to wall. A barrier flickers first, then burns: a burning barrier pushes your
   ship down, and if it presses it against the bottom of the screen it takes a
   block of shield. Cross it while it is off. Energy darts, crystals that break
   into two shards, turrets fixed to the walls, the crystal Warden, and at the
   end the **Reactor Core**: break the ring of shield plates turning round it
   before you can hurt it — and watch out, the ring grows again once.

Each sector has two halves with the shop in between, and there is a shop again
after the first two bosses.

## Credits and the shop

Destroyed enemies drop green gems: each one is 25 credits. The trader takes them
— and laughs when you buy something.

| Item | Credits | What it does |
|---|---|---|
| Twin Cannon | 300 | Two shots instead of one |
| Plasma Core | 700 | A heavy shot in the middle as well (after the Twin Cannon) |
| Side Shots | 400 | Shots to both sides |
| Rear Gun | 300 | A shot backwards |
| Engine Boost | 250, then 500 | A faster ship (two steps) |
| Repair Shield | 100 | The shield full again |
| Armour Plate | 350 | One more block of shield (up to seven) |
| Extra Ship | 900 | One more ship (up to five) |

## Capsules

Now and then a steel capsule floats down. Shoot it open and it lets out a
power-up; fly over it to take it:

- **P** — the main gun one step up (or 1000 points if it is at the top).
- **S** — the shield repaired.
- **O** — overdrive: for ten seconds every gun at once, and faster.

## Points

| | Points |
|---|---|
| Each hit | 10 |
| Ribwing, saw blade, energy dart, shard | 50 |
| Spore mine, flak mine, shield plate | 100 |
| Polyp, crystal | 200 |
| Crab robot, wall turret | 250 |
| Capsule | 250 |
| Gem | 50 |
| Watcher | 1000 |
| Gunship | 1500 |
| Warden | 2000 |
| Marrow Hive | 5000 |
| Furnace Heart | 10000 |
| Reactor Core | 15000 |

## How it is made

- **The rooms are scenes of the Scene Editor:** `Title`, `Level1A`, `Shop`,
  `Level1B`, `Clear`, `Level2A`, `Level2B`, `Level3A`, `Level3B`, `Ending` and
  `GameOver`. Open a level
  to see its layers (the far background and the walls, both scrolling on their
  own), its templates and its rules: the waves are rules that create enemies at
  a given second, and the rules also say what happens when a shot touches an
  enemy or the ship touches a gem.
- **`Code/Xenaris.aru`** is the main loop: it runs the rooms one after another.
- **`Code/Play.aru`** is what the rules call: the guns of the ship, the hits and
  the points, what the enemies and the bosses fire, the shop and the HUD.
- **Solid walls:** the walls are tilemaps that scroll by themselves, so the code
  works out where the rock, the steel or the crystal is from the same numbers
  they were drawn with (`WallEdge`, `RIBS`, `EDGE2_L`, `EDGE2_R`, `GIRDERS`,
  `EDGE3_L` and `EDGE3_R` in `Play.aru`).
- **The energy barriers** of the core are drawn by the code between the two
  emitters of the walls (`GATES` in `Play.aru`: their row in the map and when
  they burn), and the turrets are moved along the wall edge every frame.
- **The trader:** his body is painted into the shop picture; the sprite on top
  is only the part that moves.

## Changing it

- **The waves:** the rules of the `Level` rooms. Each one is "every N seconds,
  once": change the second, the enemy or where it appears. The boss comes in at
  second 55 of the second half.
- **The templates of a level must stay in their order** (0 Shot to 15 Pickup,
  and in the core 16 Shard and 17 Plate): `Play.aru` creates shots, gems,
  explosions, capsules, power-ups, shards and shield plates by number.
- **The barriers:** `GATE_CYCLE`, `GATE_WARN` and `GATE_ON` in `Play.aru` say how
  long they rest, warn and burn.
- **A new enemy** needs a sprite of a size no other enemy has: `Kind()` in
  `Play.aru` tells them apart by the size of their frame.
- **Prices:** `TradePrice()` in `Play.aru`. **How hard the enemies are:** the
  `hp` of the health behaviour of each template.
