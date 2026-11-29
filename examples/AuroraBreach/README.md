# AURORA BREACH

Matamarcianos horizontal original para **JARU**, a **320 × 240**. Cuatro sectores de 2.880 píxeles, oleadas, nueve tipos de enemigos, mejoras de arma, cápsulas de reparación, pulso defensivo y jefe al final de cada sector.

## Fases

| Fase | Entorno | Jefe |
|---|---|---|
| 01 — Orbital Approach | Fortaleza orbital | Nemesis |
| 02 — The Iron Foundry | Fundición y corredores industriales | Nemesis reforzado |
| 03 — Crystal Rift | Cavernas cristalinas con corredores que cambian de altura | Borealis: tres lanzas y disparos dirigidos al perder media vida |
| 04 — Reactor Core | Reactor de hierro y cobre, pasos alternos entre techo y suelo | Helios: cañones cruzados, movimiento lateral y abanico en la segunda mitad |

**Cuatro enemigos nuevos:** Wasp frena y avisa antes de embestir; Prism dispara tres proyectiles en abanico; Leech persigue la altura de la nave; Aegis se detiene y dispara dos cañones paralelos. Las nuevas fases mezclan estas unidades con cazas originales en seis formaciones diferentes.

La victoria llega después de la cuarta fase.

## Abrir y jugar

1. Abre **AuroraBreach.jpr** con JARU IDE.
2. Selecciona Windows y ejecuta **Run**.

| Acción | Windows | TTGO CYD |
|---|---|---|
| Iniciar / reintentar | Enter o Z | Botón GPIO 37 |
| Mover | Flechas | GPIO 39 arriba, GPIO 38 abajo |
| Disparar | Mantener Z | Automático |
| Pulso defensivo | X | GPIO 37 |
| Pausa | P | — |
| Piloto de demostración | D | — |
| Salir | Esc | — |

La nave tiene un núcleo de colisión pequeño: las puntas de las alas pueden rozar los obstáculos. La cápsula **cian** mejora el arma hasta tres disparos. La **roja** recupera una vida, hasta un máximo de cinco. El pulso elimina las balas enemigas y daña las naves; se recarga con el tiempo y al destruir enemigos. Al pasar a cada nuevo sector recibes una vida y una recarga completa. El récord se conserva durante la sesión.

## Placas

- **TTGO CYD**: ESP32 clásico con 4 MB de flash, pantalla ILI9341 y tres botones. Sin audio.
- **Waveshare 2.8 S3**: ESP32-S3 con 16 MB, pantalla ST7789 y audio PCM5101 por I2S (BCLK 48, WS 38 y DOUT 47). No necesita inicialización de códec por I2C.

La Waveshare arranca en **demostración automática** porque no tiene botones externos. Para jugar con botones, indica sus conexiones en **Code/Hardware.aru** y activa `S3_EXTERNAL_INPUT`. La configuración de pantalla y audio está en el perfil de la placa del IDE.

En las dos placas el panel físico es de 240 × 320 con rotación 3; el juego abre el área lógica horizontal de **320 × 240**.

## Recursos editables de JARU

| Carpeta | Contenido |
|---|---|
| **Images** | `Fleet.bmp` y `ExpansionFleet.bmp`: hojas de sprites. `Fortress.bmp`, `Crystal.bmp` y `Reactor.bmp`: atlas de tiles de 16 × 16. |
| **Sprites** | 20 recursos `.spr` con recortes desde las imágenes; nave con dos posiciones y explosión de tres fotogramas. |
| **Maps** | Cuatro mapas `.map` de 180 × 15 tiles. El espacio son celdas vacías. |
| **Scenes** | `Orbit.scn`, `Foundry.scn`, `Rift.scn` y `Core.scn`: cámaras, capas de tiles y referencia a su música. |
| **Music** | Nueve composiciones `.jms`: Launch, Orbit, Foundry, Nemesis, Clear, Rift, Core, Borealis y Helios. |
| **Code** | Juego, controles y archivos de escena generados por el IDE. |

Los cuatro archivos **.gen.aru** salen del generador oficial del IDE. Modifica las escenas para cambiar sus mapas y música. El juego utiliza las escenas generadas y sus constantes de música. Las melodías no están escritas en el código del juego; únicamente los efectos se sintetizan mediante `Sound.tone` y `Sound.noise`.

El planeta y la estación son decorado sin colisión. Los tiles del borde sí dañan la nave. Las oleadas, los patrones del jefe y las reglas están en `Code/AuroraBreach.aru`.

## Memoria y rendimiento

- Resolución nativa fija: **320 × 240**. Sin escalado de sprites durante el juego.
- Gráficos activos: **54.834 bytes** como RGB565 en las fases originales y **55.738 bytes** en las nuevas, sin contar estructuras del motor. El aumento máximo de gráficos residentes es de **904 bytes**.
- En ESP32, el motor usa un búfer de **8 bits** en `Display.mode(2)`: **76.800 bytes** para esta resolución. Los colores en placa quedan limitados por ese búfer.
- Un solo mapa y tileset activos; se libera la escena anterior antes de cargar la siguiente. También se sustituyen los cinco tipos de enemigos activos y el jefe de cada sector, en vez de cargar todas las imágenes de la campaña.
- Pools fijos: 10 enemigos, 16 disparos del jugador, 18 balas enemigas, 6 explosiones y 3 cápsulas.
- Sprites compartidos, sin simulador de físicas. El ritmo objetivo es de 30 FPS; el movimiento usa tiempo transcurrido, con un máximo de 50 ms por paso.
