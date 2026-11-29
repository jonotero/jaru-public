# Fury Circuit

Juego de lucha lateral original para JARU, inspirado en las recreativas de combate, con **pixel art a 320 × 240**, dos luchadores animados, rondas al mejor de tres, guardia, puñetazos encadenados, patadas, salto y rival controlado por la máquina.

Abre `FuryCircuit.jpr` en JARU IDE, selecciona Windows y pulsa **Run**.

| Acción | Windows | TTGO ESP32 |
|---|---|---|
| Moverse | Flechas izquierda/derecha | GPIO 39 / 38 |
| Puñetazo | Z o toque corto de Espacio | Toque corto de GPIO 37 |
| Patada | X o mantener Espacio y soltar | Mantener GPIO 37 y soltar |
| Guardia | C o mantener dirección contraria al rival cerca de él | Mantener dirección contraria al rival |
| Salto | Flecha arriba o izquierda y derecha juntas | GPIO 39 y 38 juntos |
| Empezar / revancha | Enter o Espacio | GPIO 37 |
| Salir | Escape | — |

Los puñetazos consecutivos forman combos de hasta tres golpes y aumentan la puntuación. La patada llega más lejos y hace más daño, pero tarda más en salir. La guardia reduce el daño a dos puntos. Cada asalto dura 60 segundos; gana quien consiga dos rondas.

La marcha de ambos luchadores usa ocho poses completas: contacto, bajada, cruce y avance con cada pierna. Cada fotograma se dibujó como una figura íntegra siguiendo una guía anatómica; no se invierten ni se pegan piernas o botas entre poses. El cambio de fotograma depende de la distancia recorrida, y al retroceder la secuencia se reproduce al revés.

## JARU y ESP32

`Scenes/Arena.scn` habilita la física nativa. Astra y Brim son cuerpos `DYNAMIC`: JARU resuelve gravedad, suelo, límites y empujones tras los impactos. Los golpes utilizan hitboxes de sprite y `Sprite.hits()` para que el motor de JARU decida el contacto. El juego no implementa un detector de solapamiento propio.

El escenario de la ciudad nocturna está en dos capas de tilemap de 8 píxeles (`Maps/ArenaSky.map` y `Maps/ArenaStreet.map`), editables desde el editor de escenas. Los luchadores y chispas están en `Sprites/*.spr` y `Images/*.bmp`. Hay tres temas originales editables en `Music/*.jms`.

Preparado para la **TTGO/LilyGo T4 V1.3 con ESP32 clásico e ILI9341 rotada a 320 × 240**, con GPIO 39/38/37. Windows carga los luchadores grandes y el ESP32 carga automáticamente versiones compactas de las mismas poses para ahorrar RAM; las dos variantes siguen siendo editables en el proyecto. El audio funciona en Windows y queda desactivado en ESP32 hasta configurar altavoz y `ESP32_AUDIO` en `Code/Hardware.aru`. El juego apunta a 30 FPS.
