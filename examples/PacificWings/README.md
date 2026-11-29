# Pacific Wings

Juego arcade de aviones con scroll vertical para **JARU y pantalla de 320 × 240**, inspirado en los clásicos como 1942. Pixel art original, mar e islas integrados en tilemaps, con nubes a otra velocidad, cazas en formación, bombarderos, destructores y un gran bombardero al final de cada sector.

## Abrir y jugar

Abre `PacificWings.jpr` en JARU IDE y ejecuta con destino Windows.

| Acción | Windows | TTGO |
|---|---|---|
| Mover a izquierda/derecha | Flechas izquierda/derecha | GPIO 39 / GPIO 38 |
| Mover arriba/abajo | Flechas arriba/abajo | Altura de vuelo fija |
| Disparar | Automático | Automático |
| Evasión con giro | Espacio | GPIO 37 |
| Empezar o volver a jugar | Enter o Espacio | GPIO 37 |
| Pausa | P | — |
| Activar/desactivar demostración | D | Automática desde la portada |
| Salir | Escape | — |

Dispones de **tres vidas** y **tres maniobras de evasión por sector**. El giro protege brevemente al avión y consume una carga. Tras perder una vida hay un breve periodo de protección; el avión parpadea durante él.

La medalla **P** aumenta el disparo hasta tres niveles. La **S** permite absorber un impacto. Destruir enemigos consecutivos aumenta la bonificación, y dejar escapar uno rompe la cadena. La puntuación máxima se conserva mientras el juego permanece abierto.

## Sectores

1. **Coral Patrol:** patrulla sobre el mar azul y los arrecifes.
2. **Island Strike:** archipiélago de aguas turquesas.
3. **Last Light:** última misión sobre el océano al atardecer.

Las oleadas combinan aviones rojos rápidos, cazas verdes que serpentean, bombarderos resistentes y barcos que disparan hacia el jugador. Tras las oleadas llega el jefe: tiene su propia música, barra de vida y abanicos de proyectiles. Al derrotarlo, el juego pasa al siguiente sector; vencer a los tres completa la partida.

La portada inicia una demostración después de nueve segundos. Pulsa una dirección o el botón de evasión para tomar el control. La demostración normal utiliza las mismas vidas y colisiones que el jugador.

## Colisiones nativas de JARU

**La detección de impactos utiliza exclusivamente `Sprite.hits()` de JARU.** El juego no implementa distancias de colisión, rectángulos de solapamiento ni SAT propio. Los colliders están definidos en los recursos `Sprites/*.spr`, se conservan al exportarlos y se pueden ajustar en el editor de sprites.

- Los disparos del jugador consultan `shot.hits(enemySprites)`.
- El avión consulta `player.hits(...)` para balas enemigas, otros aviones y mejoras.
- El juego aplica daño, puntuación o recogida únicamente tras un resultado positivo de JARU.

El collider del jugador ocupa el centro del avión para que esquivar sea razonable. Las islas forman parte de los tilemaps del decorado y las nubes son una capa visual a otra altitud: el avión vuela sobre ellas. Los barcos sí reciben impactos de los disparos.

## Recursos editables

- `Code/PacificWings.aru`: oleadas, estados, movimiento, puntuación y respuestas a las colisiones nativas.
- `Code/Hardware.aru`: controles y audio de Windows/ESP32.
- `Sprites/*.spr`, `Images/*.bmp`: avión con tres poses, enemigos, proyectiles, explosión de tres fotogramas, mejoras y nubes. `Images/Island.bmp` conserva el dibujo original usado para componer los tiles; no es un sprite del juego.
- `Maps/*.map`: mapas de océano e islas de 320 × 480, con wrap vertical. Los atlas contienen 77, 75 y 77 tiles únicos.
- `Scenes/*.scn`: una capa de tilemap **Ocean and islands** por sector, sin entidades de islas. El mar y las islas se desplazan juntos; puedes editar el decorado desde el editor de mapas.
- `Music/*.jms`: cuatro temas originales editables en el tracker: portada, vuelo, jefe y victoria.

Los recursos gráficos se comparten mediante clones de sprites. Hay reservas limitadas de 17 enemigos —incluido el jefe—, 24 disparos del jugador, 32 disparos enemigos, 12 explosiones y cuatro mejoras. Agotar una reserva no crea más objetos. Sólo se carga el terreno del sector activo.

## ESP32

Preparado para la **TTGO/LilyGo T4 V1.3 con ESP32 clásico, ILI9341 de 240 × 320 rotada a 320 × 240 y botones 39/38/37**. El disparo automático y la altura fija en TTGO permiten jugar con tres botones.

Los gráficos activos suman **70.848 bytes en RGB565**, sin contar framebuffer, código ni memoria de la VM. El bucle tiene un objetivo de 30 FPS.

El audio está habilitado en Windows. En ESP32 permanece desactivado hasta configurar el altavoz y activar `ESP32_AUDIO` en `Hardware.aru`.
