# Neon Reactor

Pinball original para JARU, con mesa completa en **320 × 240**, pixel art de recreativa, música de tracker y físicas nativas de `Scene`/`Sprite`.

Abre `NeonReactor.jpr` en JARU IDE, selecciona Windows y pulsa **Run**.

| Acción | Windows | TTGO ESP32 |
|---|---|---|
| Flipper izquierdo | Flecha izquierda | GPIO 39 |
| Flipper derecho | Flecha derecha | GPIO 38 |
| Empezar / cargar lanzador / lanzar al soltar | Espacio | GPIO 37 |
| Lanzamiento rápido | Enter | — |
| Empujón, máximo dos por bola | Espacio durante el juego | GPIO 37 |
| Salir de la VM | Escape | — |

Tres bolas por partida. Los bumpers y dianas dan puntos. Cinco impactos en el reactor aumentan el multiplicador, dan un premio inmediato y activan unos segundos de jackpot. La mejor puntuación se conserva mientras se ejecuta el juego.

Un lanzamiento demasiado flojo vuelve al lanzador automáticamente sin gastar bola. También puedes pulsar de nuevo el botón de lanzamiento mientras la bola siga en el carril para recuperarla y volver a cargar el muelle. Una vez que entra en la mesa, ese botón se convierte en el empujón limitado.

## Física y recursos

`Scenes/Table.scn` habilita `physics` con gravedad. La bola es un `Sprite.DYNAMIC` con `bullet=true` para detección continua; carriles, paredes, bumpers y dianas son `STATIC`; los flippers son `KINEMATIC`. JARU resuelve movimiento, rebotes y contactos. `onCollision` alimenta la puntuación y las respuestas especiales; `applyImpulse` usa el propio motor físico para lanzamiento, bumpers, flippers y empujones. No hay un solucionador de colisiones paralelo.

La escena y el mapa de la mesa son editables desde JARU. El decorado, incluido el emblema central pintado sobre la mesa, está en `Maps/Table.map` y `Images/TableTiles.bmp`; los elementos interactivos están en `Sprites/*.spr` y se colocan desde `Code/NeonReactor.aru`. Los colliders de los recursos de sprites se exportan desde sus definiciones, y el código define formas específicas para los carriles y los objetos circulares. Los tres temas `Music/*.jms` se pueden editar en el tracker.

Preparado para la **TTGO/LilyGo T4 V1.3, ESP32 clásico e ILI9341 rotada a 320 × 240** con los tres botones indicados. El audio está activado en Windows y desactivado en ESP32 hasta configurar un altavoz (`ESP32_AUDIO` en `Code/Hardware.aru`). La mesa mantiene los gráficos activos por debajo de 90 KB en RGB565, sin contar framebuffer ni memoria de la VM. El bucle apunta a 30 FPS.
