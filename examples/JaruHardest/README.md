# JaruHardest

Homenaje a **Freddy Hardest** (Dinamic Software, 1987): la travesía a pie por la
superficie de la luna Ternat hasta la base enemiga KALDAR, y la base por dentro.
No es un remake: los gráficos y la música son propios, escritos desde cero. La
referencia visual es el mapa de la **versión de ZX Spectrum**: corteza amarilla
de cantos apiñados con mucho negro, franja verde debajo, cielo negro y cráteres
de ácido abiertos en el terreno.

**El juego arranca en modo demostración y se juega solo.** En Windows,
cualquier tecla de juego te da el mando y `D` se lo devuelve al piloto
automático. En placas sin botones cableados no hay forma de salir de la demo,
que es justo lo que se quiere en una consola de escaparate.

## Las dos armas se reparten por ALTURA, y eso es todo el juego

Es la única regla que hay que entender, y no está escrita en ningún sitio
dentro del juego: se deduce mirando.

| | alcance | mata a |
|---|---|---|
| **Patada** (`Z`) | la mitad ALTA de Freddy | koptos y ovoidoides |
| **Láser** (`C`) | a ras de suelo, y **sólo agachado** | hormigoides y snakkers |
| — | | los **robots vigía** no caen con ninguna de las dos |

Los bichos rasos le pasan por debajo a la patada, así que hay que pararse,
agacharse y disparar: agachado no se anda, y ése es el precio. Los altos caen
de una patada sin dejar de avanzar.

Los **robots vigía** vuelan por encima de las dos... **hasta que Freddy salta**.
La banda de la patada va pegada al centro del personaje, no a una altura fija
del mundo, así que en el aire sube con él y le alcanza. La patada voladora del
original no está programada aparte: sale sola de la geometría. La otra salida
es agacharse —al agacharse encoge la caja de golpes— y dejarlos pasar por
encima, que además no cuesta tiempo.

El **salto es de altura variable**: cuanto más se mantiene `X`, más sube.

## Los cinco bichos del manual original

| | alto | cómo se comporta | muere con |
|---|---|---|---|
| **Ovoidoide** | 18 px | mamífero ovalado que da botes | patada |
| **Kopto** | 26 px | mutante de un ojo, patrulla | patada |
| **Hormigoide** | 12 px | bicho de cráter, rápido y pegado al suelo | láser |
| **Snakker** | 12 px | serpiente que ondula a ras de suelo | láser |
| **Robot Vigía** | vuela | centinela aéreo con vaivén y cabeceo | patada en el aire |

**Las alturas no son decoración, son la mecánica.** Si un hormigoide creciera
hasta 14 px lo mataría la patada y el tramo del cráter dejaría de enseñar nada.

## Controles

| tecla | |
|---|---|
| Flechas | mover |
| `ABAJO` | agacharse (y encoger la caja de golpes) |
| `X` | saltar — más alto cuanto más se mantiene |
| `Z` | patada |
| `C` | láser, **sólo agachado** |
| `D` | demo on/off |
| `R` | reiniciar |

En placas sin botones no se mapea nada: los GPIO 34-39 no llevan pull-up
interno y sin botón cableado flotan, así que el juego se quedaría leyendo
"todo pulsado" para siempre. Se queda en demo permanente, que es lo que se
quiere.

## Los doce tramos

La superficie son 240 columnas (3840 px) en doce tramos de 20 columnas, y cada
uno tiene una idea propia:

| # | idea |
|---|---|
| 0 | El aterrizaje: llano y vacío, sólo se aprende a andar |
| 1 | El primer kopto — es alto, la patada le llega |
| 2 | El primer hormigoide — la patada le pasa por encima: **hay que agacharse** |
| 3 | El primer abismo (3 celdas, holgado) con un kopto esperando al otro lado |
| 4 | El cráter de lava (4 celdas): el primer salto que se falla de verdad |
| 5 | Repisas one-way escalonadas con ovoidoides botando debajo |
| 6 | El pasillo de los vigías: agacharse, o patada al vuelo |
| 7 | Doble abismo con isla en medio, sin tiempo para pensarse el segundo |
| 8 | La meseta alta: se sube por repisa y arriba patrullan dos koptos |
| 9 | El cráter grande, con hormigoides guardando las dos orillas |
| 10 | **El salto largo**: 5 celdas cayendo 64 px, el "imposible" del original |
| 11 | La base KALDAR |

Con la gravedad y el impulso del `.aru`, el salto completo levanta **56,5 px**
(3,5 celdas) y alcanza **72,9 px** (4,5 celdas) en llano; cayendo desde una
meseta alcanza más, que es de donde sale el salto largo del tramo 10 (89,7 px).
**No hay ningún salto que pida a la vez subir y cruzar.** La altura se gana con
repisas y los abismos se cruzan siempre a nivel o cayendo.

## La segunda carga: la base KALDAR

Del manual: *"tres niveles más un cuarto donde se encuentra el hangar que
alberga 4 naves: ROJA (RO), VERDE (VE), AZUL (AZ) y BLANCA (BL)"*. Va recortado
—16 salas en vez del laberinto entero, 4 terminales en vez de 16— pero con las
mismas piezas y la misma cadena de tareas.

```
      c0            c1            c2            c3
 r0  ENTRADA ----- pasillo ----- terminal ---- pasillo      planta 1
       |asc                                     |cadena
 r1  pasillo ----- BATERÍA ----- pasillo ----- pasillo      planta 2
       |asc                                     |cadena
 r2  pasillo ----- terminal ---- pasillo ----- pasillo      planta 3
       |asc                                     |cadena
 r3  nave ROJA --- nave VERDE -- nave AZUL ---- nave BLANCA HANGAR
                   + [N]
```

Una sala es una pantalla fija; se cambia de sala por una escotilla lateral y de
**planta** por un ascensor o una cadena (`ARRIBA`/`ABAJO` estando en su
columna), así que "tres niveles más el hangar" son literalmente cuatro filas de
salas.

**La regla de combate se invierte.** En la superficie las armas se repartían por
altura; aquí manda de qué está hecho el bicho:

| | |
|---|---|
| **Morador** | reptil verde. **Inmune al láser**: sólo cae cuerpo a cuerpo |
| **Gabarda-Robot** | el láser lo revienta |
| **Microsonda** | el láser también, pero vuela |

El disparo contra un Morador se apaga igual pero no le hace nada: se ve el
impacto y se entiende la regla sin un solo rótulo. Y el **láser se gasta** —cada
disparo baja la carga y se recupera sola, como en el original—, así que la base
no se resuelve a tiros aunque no hubiera Moradores.

Movimientos nuevos: **puñetazo** (`A`), que llega menos lejos que la patada pero
se encadena mucho más rápido —contra un Morador que se te echa encima no da
tiempo a levantar la pierna—, y **protección** (`ABAJO` en el aire), que anula
el golpe que venga **de frente**.

La cadena de tareas del manual, con `S` para accionar lo que tengas delante:

1. leer el **código** del capitán en un terminal
2. conectar el **salto al hiperespacio** en otro
3. llevar la **batería nuclear** al montacargas **[N]**
4. entrar en la nave de ese color

Con la batería en brazos no se pega, no se salta y no se trepa. Al morir se
suelta donde estabas: si se perdiera, la partida quedaría sin solución y no
habría forma de saberlo. Los tres pilotos del panel son el mapa mental de la
misión en doce píxeles, sin gastar un rótulo por frame.

En algunas salas hay una **pasarela alta** unida al suelo por una **escalera
amarilla**. Mientras se trepa no hay gravedad ni colisión; soltar la tecla deja
colgado, no cae.

## La música

Tres piezas propias. Nada de transcribir el tema original de Freddy Hardest.

| tema | duración | |
|---|---|---|
| `Ternat` | 28,7 s | en bucle. Do menor: bajo obstinado de negras, arpegio seco a contratiempo y melodía de intervalos abiertos. Percusión mínima —bombo y charles, sin caja— porque una marcha militar aquí sonaría a otro juego |
| `Down` | 3,8 s | una vez. Melodía y bajo desplomándose por la escala y un golpe de ruido oscuro |
| `Kaldar` | 7,7 s | una vez. Fanfarria de metal en do mayor sobre la puerta abierta |

En la base suena de momento la de la superficie.

El juego **no levanta ningún códec de audio**: llama a `Sound.init()` y fija el
volumen, y de la salida se encarga el firmware según la sección `audio` del
perfil del dispositivo.
