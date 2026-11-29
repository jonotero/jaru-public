# Portside

**The last night of the ferry.** A top-down city to drive and walk, made with JARU.

Portside, 1996. The ferry company closes the line tonight. You are Dani, the
night-shift tow truck driver. Somebody has been charging for cars that "sailed"
on the ferry and never left town, and the proof is scattered among the cars of
the last shift. Six jobs, one night, two endings.

The city is one continuous map: the old town and the workshop on the west bank,
the fish market, the docks and the ferry terminal on the east bank. Two ways
across the canal:

- **The drawbridge**: short, but it goes up by the clock. A horn, amber lights
  and a barrier warn you; the counter at the top right of the screen says how
  long is left.
- **The ring road** in the south: it never closes. It is just longer.

Knowing the city is worth more than driving the fastest car.

## Controls

| Key | On foot | At the wheel |
|---|---|---|
| Arrows or WASD | Walk in eight directions | Up accelerates, Down brakes and then reverses, Left and Right steer |
| E | Talk, pick up, get in a car | Get out (with the car stopped) |
| SPACE | Run | Handbrake |
| CTRL | Shoot the way Dani looks, with a pistol | - |
| TAB or M | City map (pauses the game) | The same |
| ENTER | Accept, try again | The same |
| ESC | City map; from there, back to the title | The same |

The game is 320 x 240 pixels. In JARU IDE, the window scale of the Windows VM
(Windows configuration of the project) makes it bigger: 3 is a good size.

## How it plays

- The workshop phone rings when there is a job. Answer it with E.
- A yellow arrow points to the objective, and the top left of the screen says
  what to do and how far it is. Yellow corners on the ground mark where to stop.
- Most jobs pay a bonus for being fast or careful. The story can be finished
  without any bonus.
- Any car in the street can be taken, but taking one in front of a patrol is a
  theft: one star. A second offence while they chase you makes two, and a
  second patrol. Break their line of sight (buildings hide you, fences do not)
  and the search goes cold in twenty seconds. At the wheel, if a patrol stops
  next to you and you stand still for three seconds, you are arrested.
- When the patrol gets to Dani on foot its officer stops the car and gets out.
  He is faster than Dani walking and slower than Dani running. With one star
  he comes to make the arrest: if he gets to you and stays on you for a second
  and a half, you are arrested. Get in a car and he walks back to his; break
  his line of sight and he gives up after a few seconds. A fence or a wall
  does not stop him: he walks round it to the nearest way through, unless that
  way is very long, and then it is the patrol car that comes round.
- People step out of the way of a slow car. A fast one gives them no time: caught
  by the middle of the car they are run over, caught by a corner they are thrown
  aside. Running someone over in front of a patrol is two stars at once.
- Dani starts unarmed. Pistols lie at four spots (the gas station, the docks,
  the market and the car park of the terminal; the city map shows them): walk
  over one for twelve rounds, and it comes back after a minute. Bullets stop at
  walls and cars, not at fences or crates. People who are shot stay on the
  street; a car that is shot loses hull and stops for good at zero.
- A patrol that sees or hears a shot gives one star. Killing someone with a
  patrol near, or shooting at a patrol or at its officer, is two. In a two-star
  search the officer does not come to arrest: he stays at a distance and
  shoots at Dani on foot. Dani's health is at the bottom left, it comes back
  by itself once the search is over, and at zero he is shot down, which costs
  the same as an arrest.
- An officer on foot takes two bullets, or one car at speed. His patrol car
  stays where he left it, locked.
- Patrol cars cannot cross a raised bridge or the bollards of the market, but
  an officer on foot walks between the bollards.
- A wrecked engine smokes and will not start. At the workshop phone (with no
  call waiting) there are services: repairs for $50 and, after the second job,
  the keys of the sports car for $150. The tow truck and the courtesy car are
  always free.
- The game saves itself after every job.

## The jobs

1. **The car at the fish market** - tow a broken sedan back to the workshop.
2. **Shift change** - drive Nico to the ferry terminal before his shift.
3. **Tape B** - no cars past the bollards: cross the market on foot.
4. **Duplicate plate** - two blue sedans, one plate. Read it before you start the engine.
5. **The ledger** - two crates, one van, and a bridge that decides the order.
6. **Last departure** - the radio or the ferry: your call.

## The project

- `Code/Portside.aru` - the main loop, the title and the endings.
- `Code/Core.aru` - keys, angles, the map and the collision of a circle with its cells.
- `Code/Cars.aru` - vehicles and Dani: driving, walking, getting in and out.
- `Code/City.aru` - the drawbridge, the traffic, the people and the police.
- `Code/Guns.aru` - the pistol, the bullets, Dani's health and the pickups.
- `Code/Missions.aru` - the six jobs, the workshop services and the save file.
- `Code/Hud.aru`, `Code/Text.aru` - what is drawn over the street, and the game's own letters.
- `Code/CityData.aru` - the road graph and the places of the city, as data.
- `Maps/City.map` - the ground of the city: 128 x 96 cells of 16 pixels, with the
  light of the street lamps painted on it and cell values for the collisions
  (0 road, 1 solid, 2 water, 3 sidewalk, 4 bollard, 5 yard, 6 bridge deck,
  9 low obstacle). It has two tilesets that differ only in the water: the game
  swaps them to make it move.
- `Maps/CityTop.map` - what stands on the ground: buildings, trees, containers.
  It is drawn over the ground, and over the headlights and shadows of the cars.
