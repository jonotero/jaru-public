# JaruType II

Shoot'em up horizontal estilo **R-Type** en JARU — edición **pixel art clásico**.
Mismo juego que JaruType pero las naves, balas, power-ups, explosiones y el jefe
son sprites de bitmap (`.spr` + `Images/spritesheet.bmp`). El terreno, las
estrellas y el HUD siguen siendo primitivas.

## Plataformas

| Plataforma | Control | Audio |
|---|---|---|
| Windows (JaruVM) | Flechas mueven, **Z** dispara (mantener = cargar rayo), N salta nivel, R reinicia | SDL |
| ESP32 genérico | GPIO 39 arriba, 38 abajo, 37 disparo | según placa |
| ESP32S3 FNK0104A | sin botones → **modo auto-demo** | códec ES8311 vía I2C (SDA 16, SCL 15), PA en pin 1 **activo en LOW** (`configurePA(1, false)`) |

## Sprites

- `Images/spritesheet.bmp` — hoja única con todo el pixel art (transparencia
  por color clave `0x444444`, igual que xnom).
- `Sprites/*.spr` — metadatos del IDE: regiones (frames) dentro de la hoja.

Animaciones: nave 3 frames (recta/picado/subida, manual), drone/shooter/
torreta/dasher 2 frames en bucle, explosión 5 frames guiados por edad,
jefe 2 frames (normal/impacto).

## Juego

- 2 niveles con scroll horizontal, terreno letal procedural y oleadas
  definidas en `JaruTypeII_Levels.aru`.
- 4 tipos de enemigo + jefe final por nivel con barra de vida.
- Disparo cargado (rayo perforante), power-ups **P** (arma) y **S** (velocidad).
- Música en bucle (`Music/JaruGame.jmu`) y efectos con Sound.tone.

La velocidad se escala por plataforma en `SetupSpeed()` para ir al mismo ritmo
real en Windows (~40 FPS) y ESP32 (~21 FPS). Para probar el modo demo en
Windows: poner `forceDemo = true` en `JaruTypeII.aru`.
