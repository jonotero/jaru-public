# Hollow Beast

Juego original de acción y plataformas para JARU, inspirado en la fantasía oscura y el scroll lateral de finales de los 80. Pixel art original, resolución nativa 320 × 240, tres escenarios y combate cuerpo a cuerpo.

## Jugar

Abre `HollowBeast.jpr` en JARU IDE y selecciona Windows para probarlo.

| Acción | Windows | TTGO |
|---|---|---|
| Mover | Flechas izquierda/derecha | GPIO 39 / GPIO 38 |
| Golpear | Z, mantener para repetir | Pulsación del botón GPIO 37 |
| Saltar | Espacio | Mantener GPIO 37 más de 0,17 segundos |
| Empezar / volver a jugar | Enter o Z | GPIO 37 |
| Pausa | P | — |
| Activar/desactivar demostración | D | Automática desde la portada |
| Salir | Escape | — |

En TTGO, suelta el botón de acción entre saltos. La pulsación inicia un golpe y mantenerla añade el salto. La portada arranca una demostración a los 12 segundos; mover o atacar permite tomar el control.

Golpea a las criaturas, salta los pozos y las espinas, recoge runas y cristales de curación. Cada golpe sólo puede herir una vez a cada enemigo. Tienes seis unidades de energía y tres vidas; el suelo seguro activa puntos de retorno. Derrota al guardián de cada zona para romper los tres sellos. La puntuación máxima se conserva durante la sesión.

## Escenarios y profundidad

The Hollow Moor, The Sunken Crypt y The Eclipse Gate tienen paisaje, paleta y música propios. Cada escenario mide 2560 × 240 píxeles. Cinco velocidades de scroll separan nubes (0,07), torres lejanas (0,18), árboles o ruinas (0,48), terreno (1) y vegetación en primer plano (1,28). La luna también tiene un desplazamiento lento.

Las escenas `.scn` conservan las capas y sus velocidades en el editor. JARU genera sus funciones de dibujo; los personajes son sprites reales de la escena y la vegetación pasa por delante de ellos. Los mapas contienen suelo sólido, plataformas de paso ascendente y espinas.

La colisión de las plataformas tiene en cuenta los tres píxeles transparentes sobre su superficie visible (`PLATFORM_TOP_INSET` en el código). Los pies apoyan en esa superficie; el suelo sólido mantiene su altura original.
El dibujo del protagonista también compensa la fila transparente bajo las suelas cuando está apoyado en una plataforma.

## Recursos editables

- `Code/HollowBeast.aru`: juego, cámara, colisiones y enemigos; `Hardware.aru`: controles y audio.
- `Images`, `Sprites`: atlas, fondos y siete animaciones/objetos `.spr` con 21 fotogramas en total. El protagonista tiene 12: reposo, salto, dos de golpe y ocho de carrera.
- `Maps`: tres mapas de terreno y un mapa de primer plano.
- `Scenes`: tres escenas nativas; sus archivos `Code/*.gen.aru` se regeneran al construir.
- `Music`: siete pistas `.jms` de tracker, con flauta, bajo, arpegios y percusión sintetizados.

## ESP32

Preparado para la TTGO/LilyGo T4 V1.3: ESP32 clásico, flash de 4 MB, pantalla ILI9341 240 × 320 rotada a 320 × 240, botones 39/38/37. Comprueba que corresponde al cableado de tu placa.

El bucle apunta a 30 FPS. Se carga sólo el escenario actual; los personajes comparten texturas y los grupos tienen tamaño fijo: 8 enemigos, 8 proyectiles, 8 objetos y 5 efectos. Los gráficos del escenario activo ocupan 109.392 bytes en RGB565, además del framebuffer, mapas, código y memoria de la VM. Esa cifra no es el consumo total de RAM.

La música funciona en Windows. En ESP32 el audio está desactivado. Para activarlo, configura el dispositivo de audio en JARU y cambia `ESP32_AUDIO` en `Hardware.aru`.

## Ciclo de carrera

La carrera tiene ocho poses diferenciadas de contacto, compresión, paso y vuelo, alternando las piernas. La importación usa una escala y un encuadre comunes para conservar las proporciones y la altura de cada pose. La animación avanza según la distancia recorrida: una zancada completa cada 52 píxeles, aproximadamente 16 fotogramas de animación por segundo a velocidad normal. Al detenerse vuelve al reposo; salto y golpe mantienen sus poses propias. El editor de sprites muestra las poses de carrera en los índices 4 a 11.
