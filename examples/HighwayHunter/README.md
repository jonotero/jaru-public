# Highway Hunter

Arcade de conducción y combate cenital, escrito en **JARU**, para una pantalla de **320 × 240**. Inspiración de recreativa de los 80: tres vidas, puntuación, adelantamientos, combustible, enemigos, mejoras y jefes. Pixel art original.

## Abrir y jugar

Abre **HighwayHunter.jpr** en JARU IDE. Selecciona **Windows** y pulsa **Run**.

| Acción | Windows | TTGO ESP32 |
|---|---|---|
| Comenzar / reintentar | Enter o Z | GPIO 37 |
| Izquierda / derecha | Flechas | GPIO 39 / 38 |
| Disparar | Mantener Z | Mantener GPIO 37 |
| Ajustar posición vertical | Arriba / abajo | Posición vertical fija |
| Saltar | Pasar sobre una rampa | Pasar sobre una rampa |
| Pausa | P | — |
| Activar/desactivar piloto de demostración | D | Demostración automática en la portada |
| Salir | Esc | — |

La portada inicia la demostración tras diez segundos. Pulsar un control durante la demo entrega el mando al jugador. No hay un botón de salto: las rampas lanzan el coche y durante el salto se pueden superar vehículos y obstáculos. El disparo se suspende mientras el coche está en el aire.

## La partida

Tres recorridos de 4.096 píxeles, con variaciones de anchura y posición de carretera:

1. **Coast Run**: costa, agua turquesa y palmeras.
2. **Desert Heat**: arena, rocas y mayor velocidad.
3. **Steel District**: zona industrial y pasos estrechos.

Los coches amarillo y rojo y la furgoneta azul son tráfico civil. Destruirlos resta 250 puntos. Los interceptores negros persiguen tu posición; los blindados verdes disparan. Adelantar suma puntos. Salirse del asfalto reduce la velocidad y termina dañando el coche si no se vuelve a la carretera.

Cada tramo termina con un camión blindado. Se mueve lateralmente, dispara hacia atrás y añade un tercer proyectil al perder la mitad de su resistencia. Los tres encuentros incrementan resistencia, cadencia y velocidad de disparo. Al superar cada tramo se recupera una vida, hasta cinco. Hay victoria final, derrota y reinicio; el récord se conserva durante la sesión.

| Recogible | Efecto |
|---|---|
| Bidón rojo | Recupera 38 puntos de combustible |
| Emblema de armas dorado | Mejora el disparo hasta nivel 3 |
| Escudo cian | Absorbe un impacto, con duración máxima de 10 segundos |

## Recursos nativos editables

| Carpeta | Contenido y editor |
|---|---|
| `Images` | Hoja `Vehicles.bmp` y atlas `RoadTiles.bmp` |
| `Sprites` | 15 recursos `.spr`; coches, enemigos, jefe, decorado, rampa, recogibles y explosión de dos fotogramas |
| `Maps` | Tres `.map` de 20 × 256 tiles de 16 × 16; incluyen valores de terreno para la conducción |
| `Scenes` | Tres `.scn`; cada escena referencia su tilemap, mapa de valores, límites de cámara y música |
| `Music` | Siete canciones `.jms` editables con el tracker: portada, tres tramos, jefe, tramo superado y derrota |
| `Code` | Juego, mapeo de controles y escenas `.gen.aru` producidas por el generador oficial del IDE |

Los mapas y escenas editados en el IDE son los que consume el juego. Los valores de celda definen qué es carretera. Los sprites se comparten como plantillas de dibujo para limitar memoria; el tráfico, las oleadas y los jefes se controlan desde `Code/HighwayHunter.aru`.

## Placa y audio

Preparado para la **TTGO/LilyGo T4 V1.3**: ESP32 clásico, 4 MB, ILI9341 de 240 × 320 con rotación 3 y botones en los GPIO 39, 38 y 37. Una placa CYD de otro fabricante puede tener un cableado diferente.

La música y los efectos se reproducen en Windows. En la TTGO el audio está desactivado. Para usar audio físico se configura el backend y sus pines en el IDE y se activa `ESP32_AUDIO` en `Code/Hardware.aru`. El tracker utiliza los canales de tono 0–2; los efectos usan el tono 3 y ráfagas cortas del canal de ruido.

## Rendimiento

- Área lógica fija de 320 × 240 y objetivo de 30 FPS. La velocidad de juego usa el tiempo transcurrido.
- Gráficos residentes: **40.888 bytes** como RGB565, sin contar las estructuras del motor.
- El framebuffer de 8 bits de ESP32 ocupa **76.800 bytes**. La salida de color de la placa es más limitada que la de las capturas de Windows.
- Una escena activa; se libera antes de cargar la siguiente. Dos cuadrículas de 20 × 256 celdas por tramo, para tiles y valores de terreno.
- Pools acotados: 9 vehículos, 14 disparos propios, 10 proyectiles enemigos, 5 obstáculos, 4 recogibles y 7 explosiones. No se crean sprites durante la partida y no se activa el simulador de físicas.
- Registro `PERF` cada cinco segundos con FPS y memoria para poder medir en la placa.
