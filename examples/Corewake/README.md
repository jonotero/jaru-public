# COREWAKE

Matamarcianos horizontal original para **JARU**, a **320 × 240**. Cuatro sectores de 4.032 píxeles, oleadas, nueve tipos de enemigos, mejoras de arma, cápsulas de reparación, pulso defensivo y jefe al final de cada sector.

El suelo avanza a 60 píxeles por segundo, y cada sector dura algo más de un minuto hasta el jefe. A mitad de sector hay un **paso estrecho**, con su aviso (NARROW PASSAGE) y naves que llegan en fila por el centro:

- en la Fortaleza, un estrechamiento suave;
- en la Fundición, prensas que bajan del techo y suben del suelo;
- en las Cavernas cristalinas, un tubo de cristal que sube y baja;
- en el Reactor, una tubería que salta arriba y abajo.

Antes del paso estrecho sale **WARDEN**, el minijefe de cada sector. El suelo se detiene mientras lucha, y WARDEN alterna sus dos cañones con tres disparos de su ojo. A media vida llama a dos cazas y añade una corona de ocho disparos. Si no lo destruyes en 24 segundos, se retira. Al caer deja una cápsula de arma y otra de misiles.

En el suelo y el techo hay **unidades de superficie**, colocadas a mano en cada sector:

- **Torretas** de suelo y de techo: giran el cañón hacia la nave (cinco posiciones) y disparan cada 2,1 segundos. Aguantan tres impactos.
- **Tanques**: ruedan por el suelo y caen por los desniveles. Al llegar a un escalón que sube se paran, lanzan dos disparos hacia el lado de la nave y dan la vuelta. Mientras ruedan, disparan también cada 2,5 segundos. Aguantan cinco impactos.

Las oleadas se acercan a medida que avanza el sector, y en la segunda mitad cada una trae una nave más. Tres segundos antes del jefe dejan de salir enemigos, se para la música, suena una alarma y aparece en la parte baja de la pantalla una franja con **WARNING** y el nombre del jefe que llega.

**Crucible**, el jefe de la Fundición, es una fundición blindada con un crisol de metal fundido. Alterna tres bolas de metal fundido (una apuntada a la nave) con la pinza de sus dos martillos. Cuando le queda media vida, de vez en cuando tiembla, se le enciende el crisol, se alinea con tu nave y embiste hasta el otro lado de la pantalla.

## Fases

| Fase | Entorno | Jefe |
|---|---|---|
| 01 — Orbital Approach | Fortaleza orbital con búnkeres en el suelo, mamparas que cuelgan del techo y una pirámide escalonada | Nemesis |
| 02 — The Iron Foundry | Fundición y corredores industriales | Crucible: bolas de metal fundido y pinza de martillos; con media vida, embiste |
| 03 — Crystal Rift | Cavernas cristalinas con corredores que cambian de altura | Borealis: tres lanzas y disparos dirigidos al perder media vida |
| 04 — Reactor Core | Reactor de hierro y cobre, pasos alternos entre techo y suelo | Helios: cañones cruzados, movimiento lateral y abanico en la segunda mitad |

**Cuatro enemigos nuevos:** Wasp frena y avisa antes de embestir; Prism dispara tres proyectiles en abanico; Leech persigue la altura de la nave; Aegis se detiene y dispara dos cañones paralelos. Las nuevas fases mezclan estas unidades con cazas originales en nueve formaciones diferentes; las dos primeras fases tienen ocho.

Después de la cuarta fase llega el final: suena una fanfarria, hay fuegos artificiales y la nave se marcha por la derecha. Luego aparece un panel con los cuatro jefes derrotados, la puntuación y, si lo es, el aviso de nuevo récord.

## Abrir y jugar

1. Abre **Corewake.jpr** con JARU IDE.
2. Selecciona Windows y ejecuta **Run**.

| Acción | Windows | Mando de JaruCade y JaruGear |
|---|---|---|
| Iniciar / reintentar | Enter o Z | Start, A o B |
| Mover | Flechas | Joystick |
| Disparar | Mantener Z | Mantener A |
| Pulso defensivo | X | B |
| Pausa | P | Start |
| Piloto de demostración | D | Select |
| Salir | Esc | — |

Los controles son los del juego en el IDE (editor de escenas, **Game > Controls**): allí se cambian las teclas, los botones del mando y, si una placa tiene botones propios, sus GPIO. El mando I2C es un ajuste del juego, y el IDE lo arranca en las placas cuyo perfil tiene los pines del bus I2C.

Cada nave aguanta tres impactos (**HULL**); con el tercero explota, pierdes una nave y la siguiente aparece en el mismo sitio, lejos de los muros, después de un momento. Los muros son sólidos: chocar con ellos daña el casco, pero mientras sigas pegado al mismo muro solo te frena. La nave tiene un núcleo de colisión pequeño: las puntas de las alas pueden rozar los obstáculos. La cápsula **cian** mejora el arma hasta tres disparos; pierdes un nivel al perder una nave. La **roja** repara el casco; si ya estaba entero, solo da puntos. La **verde** añade un lanzador de misiles, hasta dos. Los misiles salen con el disparo, cada 0,9 segundos, buscan la nave o la unidad de superficie más cercana, a WARDEN o al jefe, y quitan dos impactos. Pierdes un lanzador al perder una nave. Las naves enemigas solo sueltan la cápsula cian o la verde si aún no tienes el arma o los lanzadores al máximo. El pulso elimina las balas enemigas y daña las naves y las unidades de superficie; se recarga con el tiempo y al destruir enemigos. Al pasar a cada nuevo sector recibes una nave, el casco entero y una recarga completa.

Las bajas encadenadas, con menos de dos segundos entre una y la siguiente, multiplican su puntuación: x2 desde la cuarta, x3 desde la octava y hasta x5. El multiplicador se ve arriba a la izquierda, con el tiempo que queda; se pierde si se acaba ese tiempo o si te dan. El récord se guarda en el archivo `corewake.hi` al acabar la partida y al salir; en la placa va en la flash.

## Placas

- **JaruCade y JaruGear**: ESP32-S3 con pantalla ST7789, audio por I2S y el mando I2C (Adafruit Mini I2C Gamepad) en los pines 11 (SDA) y 10 (SCL).
- **TTGO CYD**: ESP32 clásico con 4 MB de flash y pantalla ILI9341. Sin audio.
- **Waveshare 2.8 S3**: ESP32-S3 con 16 MB, pantalla ST7789 y audio PCM5101 por I2S (BCLK 48, WS 38 y DOUT 47). No necesita inicialización de códec por I2C.

Una placa sin mando, como la TTGO o la Waveshare, arranca en **demostración automática**: el juego se juega solo. Lo mismo pasa en la JaruCade o la JaruGear si el mando no responde al arrancar. La configuración de pantalla, audio y bus I2C está en el perfil de la placa del IDE.

En las dos placas el panel físico es de 240 × 320 con rotación 3; el juego abre el área lógica horizontal de **320 × 240**.

## Recursos editables de JARU

| Carpeta | Contenido |
|---|---|
| **Images** | `Fleet.bmp` y `ExpansionFleet.bmp`: hojas de sprites. `Crucible.bmp`: el jefe de la Fundición. `Arsenal.bmp`: WARDEN, el misil y la cápsula verde. `Ground.bmp`: torretas de suelo y de techo y el tanque. `Fortress.bmp`, `Crystal.bmp` y `Reactor.bmp`: atlas de tiles de 16 × 16. `OrbitNebula.bmp`, `FoundryNebula.bmp`, `RiftNebula.bmp` y `CoreNebula.bmp`: la nebulosa del fondo de cada sector, de 256 × 96. |
| **Sprites** | 25 recursos `.spr` con recortes desde las imágenes; nave de una sola posición y explosión de tres fotogramas. |
| **Maps** | Cuatro mapas `.map` de 252 × 15 tiles. El espacio son celdas vacías. |
| **Scenes** | `Orbit.scn`, `Foundry.scn`, `Rift.scn` y `Core.scn`: cámaras, capas de tiles, la capa de imagen de la nebulosa y referencia a su música. |
| **Music** | Once composiciones `.jms`: Launch, Orbit, Foundry, Nemesis, Crucible, Clear, Rift, Core, Borealis, Helios y Victory, la fanfarria del final. |
| **Code** | Juego, arranque de la placa y archivos de escena generados por el IDE. |

Los cuatro archivos **.gen.aru** salen del generador oficial del IDE. Modifica las escenas para cambiar sus mapas y música. El juego utiliza las escenas generadas y sus constantes de música. Las melodías no están escritas en el código del juego; únicamente los efectos se sintetizan mediante `Sound.tone` y `Sound.noise`.

La nebulosa del fondo es decorado sin colisión: va detrás de todo y avanza a una décima parte de la velocidad del escenario. Los tiles del borde sí dañan la nave y detienen los disparos, los tuyos y los enemigos. Las oleadas, los patrones del jefe y las reglas están en `Code/Corewake.aru`.

## Memoria y rendimiento

- Resolución nativa fija: **320 × 240**. Sin escalado de sprites durante el juego.
- Gráficos activos: **38.154 bytes** como RGB565 en las fases originales y **39.058 bytes** en las nuevas, sin contar estructuras del motor. El aumento máximo de gráficos residentes es de **904 bytes**. WARDEN, el misil y la cápsula verde suman **6.740 bytes** más, y las torretas y el tanque, **12.224 bytes**; los dos grupos se cargan en todos los sectores. La nebulosa del sector suma **49.152 bytes**; solo está cargada la del sector en curso.
- En ESP32, el motor usa un búfer de **8 bits** en `Display.mode(2)`: **76.800 bytes** para esta resolución. Los colores en placa quedan limitados por ese búfer.
- Un solo mapa y tileset activos; se libera la escena anterior antes de cargar la siguiente. También se sustituyen los cinco tipos de enemigos activos y el jefe de cada sector, en vez de cargar todas las imágenes de la campaña.
- Pools fijos: 10 enemigos, 6 unidades de superficie, 16 disparos del jugador, 4 misiles, 18 balas enemigas, 10 explosiones, 3 cápsulas y 6 fuegos artificiales.
- Sprites compartidos, sin simulador de físicas. El ritmo objetivo es de 30 FPS; el movimiento usa tiempo transcurrido, con un máximo de 50 ms por paso.
