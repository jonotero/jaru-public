# Cave Hauler

A cave flyer for JARU, at 320 × 240. Fly a small ship into the caves, catch the
crystal crates with the tractor beam and haul them back to the base pad. Six
caves: Mossy Hollow, Frost Vein, Ember Deep, Sunken Vault, Tide Grotto and
Obsidian Forge.

It is an example of the JARU 2D physics engine. Everything that moves is a
body of the engine, and the game never moves one by hand:

| What | How the engine does it |
|---|---|
| The ship | A DYNAMIC body. The engine is `applyForce` along the nose, the turn is `applyTorque` |
| The cave | STATIC bodies built from the tilemap: its surface cells, merged into boxes |
| Crates and boulders | DYNAMIC bodies, with their own mass and friction |
| The tractor beam | A damped spring: two opposite forces, on the crate and on the ship |
| Sliding doors | KINEMATIC bodies, moved by their velocity |
| Hull damage | The impulse the solver reports in `onCollision` |
| Landing | `onGround()`, the speed and the tilt of the ship |

## Play

Open `CaveHauler.jpr` in JARU IDE, select Windows and press **Run**.

| Action | Windows |
|---|---|
| Turn | Left / Right arrows |
| Engine | Up arrow |
| Tractor beam (catch / let go) | Space |
| Start | Enter |
| Quit | Esc |

- A crate inside the reach of the beam is framed. Space catches it; Space again lets it go.
- A crate is delivered when it touches the base pad.
- With every crate delivered, land on the pad to finish the cave.
- Resting on the pad refuels and repairs the ship. Fuel cans add fuel.
- A sliding door waits three seconds at each wall: cross on the open side while it waits.
- After a game over, Enter goes on from the same cave: three ships again and the upgrades already won, but the score starts over.
- Hard knocks cost hull. Out of fuel away from the pad, the ship is lost.
- The arrow on the edge of the screen points to the nearest crate, or to the base when hauling.

## What each cave adds

| Cave | New |
|---|---|
| 1 Mossy Hollow | Crystal crates, a boulder, fuel cans |
| 2 Frost Vein | Sliding doors, and three other cargoes |
| 3 Ember Deep | All of that, and wind and gravity zones |
| 4 Sunken Vault | All of that, and a seesaw and a trapdoor |
| 5 Tide Grotto | Pressure plates that hold a door, and water |
| 6 Obsidian Forge | All of that, and lava |

The cargoes, all delivered the same way:

| Cargo | Tag | What is different | Points |
|---|---|---|---|
| Crystal crate | `crate` | - | 500 |
| Strongbox | `heavy` | Twice the mass: the ship can hardly lift it | 800 |
| Glass case | `fragile` | A hard knock breaks it, on the pad too: set it down gently | 1000 |
| Orb | `orb` | It is round and rolls away | 700 |

The zones, drawn as moving air:

| Zone | Tag | What it does to every body inside |
|---|---|---|
| Still air | `lowgrav` | Takes away most of the gravity |
| Draught | `wind_left`, `wind_right` | Pushes sideways |
| Vent | `wind_up` | Pushes up, harder than gravity pulls down |
| Water | `water` | Pushes every body up with the same force and slows it down: the light cargoes float, the strongbox, the boulders and the ship sink |
| Lava | `lava` | Denser: everything floats on it. It burns the hull of the ship and breaks a glass case |

The hinged planks of the last cave:

| Plank | Tag | What it does |
|---|---|---|
| Seesaw | `seesaw` | Turns on its middle under whatever rests on it, up to 20 degrees each way |
| Trapdoor | `trapdoor` | Hangs from its left end. Enough weight far from the hinge makes it give way, and it stays open |

Both are KINEMATIC bodies. The game weighs what rests on a plank (mass times
distance from the hinge) and gives the plank an angular velocity; the engine
turns it and moves what is on it. In Sunken Vault two cargoes are in a sealed
vault under the base: the ship alone does not open its trapdoor, the boulder
on the ledge beside it does. Push the boulder off the ledge.

The pressure plates of the last two caves: a sprite with the tag `plate` and,
in its props, `door` with the name of a sliding door. While a boulder, a cargo
or the ship rests on the plate, that door goes to its wall and stays there.
Those doors wait only one second at each wall (`dwell` in their props), so
they are hard to get past with a cargo: push the boulder onto the plate. A row of
lamps runs from each plate to its door, red while the door is free and green
while the plate holds it; the door shows green lamps too.

The three plates are three different puzzles. In Tide Grotto the first has its
boulder beside it; the second has none, and a cargo has to be left on it and
picked up again at the end. In Obsidian Forge the boulder is further away, and
the boulder beam drags it there.

A cargo is a sprite placed in the Scene Editor with its tag and its mass; a zone
is a zone placed there with its tag; a seesaw or a trapdoor is the Plank or
Trapdoor sprite, kinematic, with its tag. Nothing else is needed to add one.

## Upgrades

The ship gains one upgrade for each of the first five caves it finishes, and
keeps it for the rest of the game. The pips under the ships left count them.

| After | The ship gains | What changes |
|---|---|---|
| 1 Mossy Hollow | Big tank | The tank holds 150 instead of 100 |
| 2 Frost Vein | Strong engine | The engine pushes with 190 instead of 150 |
| 3 Ember Deep | Boulder beam | The tractor beam also catches boulders, to drag them |
| 4 Sunken Vault | Long beam | The beam reaches 78 pixels instead of 50, and stretches further before it breaks |
| 5 Tide Grotto | Tough hull | Knocks and lava cost half the hull |

Each one is a number of the physics: more fuel, a bigger force in
`applyForce`, the same spring on a heavier body, a longer spring, less damage
for the same impulse.

There is also one pickup, only in Obsidian Forge: the shield (tag `shield`).
For six seconds after the ship takes one, neither a knock nor lava costs any
hull, and a ring shows around the ship. It does not protect the cargo.

## How it is made

Each cave is a scene of the Scene Editor (`Scenes/Level1.scn` ...): a tile layer
with its tilemap, and the ship, the crates, the boulders, the sliding doors and
the fuel cans placed as objects. The body of each one (dynamic, kinematic,
visual), its mass, its friction and its bounce are set there, and so are the
gravity of the room and the camera that follows the ship. The controls are the
ones of the Game tab: left, right, thrust, beam and start.

The game loads its rooms by name, as data: `Code/CaveHauler.aru` calls
`SceneLoad("Level1", Spawn)`, and because the code names `SceneLoad` JARU IDE
writes every scene into one table, `Scenes/World.gmap`, with one loader for all
of them in `SceneRuntime.gen.aru`. `Spawn` receives every object placed in the
editor and sorts it by its tag ("ship", "crate", "boulder", "door", "fuel"...).

Two things are made by the code and not in the editor:

- The cave walls. The tilemap of a room has cell values (1 rock, 2 base pad).
  The game turns the rock cells that can be reached into STATIC bodies, so the
  cave is part of the physics engine; the room is not resolved against its
  collision map.
- The exhaust, the flame and the explosion, which come and go.

To change a level, move its objects in the Scene Editor, or draw in its tilemap
(tiles and cell values). A door crosses the shaft it is placed in.

## Memory, for a board

The game is written to run on an ESP32-S3, where memory is short.

- The title and the ending are pictures painted straight on the screen with
  `Display.loadTFT`. They are never kept in a variable.
- Only the cave being played is in memory. When a cave starts, the game loads
  its tile map, its tileset, its music and the sprite files of the objects
  placed in it, and nothing of the other caves.
- Before loading a cave, `LoadLevel` lets go of the one before: it empties
  the scene, drops the room, the lists of objects and the sprites of the cave,
  unloads the music and calls `GC.collect()`.
- What stays loaded all the time is what every cave needs and the game makes
  by itself: the flame, the exhaust, the explosion, the blank sprite of the
  walls, and the sprites of the labels and the numbers.

Loading the six caves twice in a row leaves the memory in use of each cave
exactly as it was the first time.

## Music and sound

Nine musics made in the Music Editor. `Fanfare` plays once when a cave is
finished, and `Ending` with the last picture of the game, `Images/Ending.bmp`.
The other seven are `Title` and one for each cave. `Moss`,
`Frost`, `Ember` and `Forge` are one tune with other instruments, speed and
accompaniment; `Vault` and `Tide` are another. Each cave
has its music set in the settings of its scene, and the room starts it when it
loads.

The musics use tone channels 0 (melody), 1 (bass) and 2 (arpeggio) only. Every
sound effect of the game goes to channel 3 or to the noise channel, so an
effect sounds over the tune but never cuts a note of it. The engine, which is
on most of the time, is a low dark noise well under the melody.
