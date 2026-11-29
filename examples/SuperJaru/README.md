# SuperJaru

Plataformas con scroll lateral estilo Mario escrito en JARU. Todo el apartado
grafico esta dibujado con primitivas (rects/ellipses/text), por lo que no
necesita ningun asset bitmap ni sprite.

## Como jugar

| Tecla (Windows) | Accion |
|---|---|
| Flechas IZQ/DER | Mover |
| ESPACIO | Saltar |
| N | Saltar de nivel (debug) |
| R / Z / ESPACIO | Empezar / reiniciar |

## Mecanicas

- 2 niveles con tuberias, fosos, escaleras y banderin final con castillo.
- Bloques `?`: golpealos desde abajo para sacar una moneda (+200).
- Ladrillos: se rompen al golpearlos desde abajo (+50).
- Monedas sueltas: +100. Cada 100 monedas, vida extra.
- Goombas: pisalos para eliminarlos (+100); tocarlos de lado quita una vida.
- Caer a un foso quita una vida. 3 vidas; al perderlas, game over.

## Ficheros

- `Code/SuperJaru.aru` - juego principal (fisicas, jugador, enemigos, render, HUD).
- `Code/SuperJaru_Levels.aru` - construccion procedural de los niveles sobre un
  GridMap (helpers: Ground, Pipe, StairsUp/Down, Row, Goomba...). Para anadir un
  nivel: crea `BuildLevel3()` y amplia `TOTAL_LEVELS` y `BuildLevel()`.
