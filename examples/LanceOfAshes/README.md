# Lance of Ashes

Arcade original de horror y plataformas inspirado en el ritmo de las recreativas de los 80. Juego nativo de JARU, a 320 × 240.

## Jugar

Abra `LanceOfAshes.jpr` en el IDE JARU y ejecute el proyecto.

| Acción | Windows |
|---|---|
| Empezar / reiniciar | Enter |
| Mover | Flechas izquierda / derecha |
| Saltar | Espacio |
| Lanzar | Z, mantener para lanzar repetidamente |
| Pausa | P |
| Salir | Esc |

En la TTGO T4 V1.3, los botones 39 y 38 mueven; pulsar el botón 37 lanza y mantenerlo salta. Otras placas CYD pueden tener otro cableado.

## La partida

Dos fases de 1920 píxeles: Cementerio de la Luna y Ciudadela de Ceniza. Hay plataformas unidireccionales, fosos, pinchos, zombis y murciélagos. El primer impacto rompe la armadura; el siguiente consume una de las tres vidas. Una armadura en una plataforma permite recuperar protección. Los puntos de control están en suelo seguro.

Cada fase tiene 150 segundos. Derrote al guardián, recoja su llave y alcance el portal. El segundo portal termina la campaña. Los enemigos, el guardián, la llave y el tiempo restante dan puntos; el récord se conserva durante la sesión.

## Editar en JARU

- `Maps/*Sky.map`, `Maps/*Distance.map` y `Maps/*Decor.map`: fondos decorativos hechos enteramente con tiles reutilizables, sin colisión.
- `Images/GothicTiles.bmp`: un único atlas compartido de 128 × 128, tiles de 16 × 16; cielo, luna, nubes, castillo, árboles, ruinas y lápidas.
- `Maps/Cemetery.map` y `Maps/Citadel.map`: terreno y valores de colisión. Valor 1 = sólido, 2 = plataforma de una dirección, 3 = pinchos.
- `Scenes/Cemetery.scn` y `Scenes/Citadel.scn`: tres capas de fondo con parallax (0,16 / 0,32 / 0,70), terreno (1,0), cámara y colocación de jugador, enemigos, armadura, jefe, llave y portal.
- `Sprites/*.spr` e `Images/*.bmp`: sprites, frames y tileset editables.
- `Music/Ashes.jms`: música original editable en el tracker.
- `Code/LanceOfAshes.aru`: lógica de partida. Los `.gen.aru` los genera JARU desde las escenas; edite las escenas para cambiar su contenido.

El juego usa física de `Scene`, resolución del terreno con `GridMap.hits` e impactos con `Sprite.hits`. Los cuatro proyectiles de jugador y cinco del jefe se reutilizan en pools acotados.

## Arte y memoria

Los recursos usados por JARU están en `Images` y `Sprites`; la composición de los dos mundos está en sus mapas y escenas.

Los gráficos del fondo cuestan aproximadamente **32 KiB en RGB565 por escena**. Las tres capas comparten el mismo atlas.

En ESP32 (TTGO T4 V1.3) el audio está desactivado: el juego solo inicializa audio en Windows.
