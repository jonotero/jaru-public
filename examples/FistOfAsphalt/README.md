# Fist of Asphalt

Arcade original de peleas callejeras para JARU, inspirado en el avance lateral y el combate de las máquinas de los 80. Resolución lógica: 320 × 240.

Abre **FistOfAsphalt.jpr** en el IDE de JARU; para jugar, selecciona Windows y pulsa **Run**.

## Controles

| Acción | Windows | LilyGo T4 V1.3, tres botones |
|---|---|---|
| Caminar | Flechas izquierda / derecha | Botones izquierdo / derecho |
| Puñetazo | Mantener Z | Pulsación corta de acción y soltar |
| Patada | Mantener X | Mantener acción más de 0,24 s y soltar |
| Salto | Flecha arriba | Izquierda y derecha a la vez |
| Comenzar / reiniciar | Enter o Espacio | Acción |
| Salir | Esc | — |

Espacio también permite usar pulsación corta para puñetazo y larga para patada en Windows. Mantener Z o X repite el ataque al terminar la recuperación.

## Partida

Axel libera Barrio Luna, Avenida Cobre y Distrito Hierro. Cada zona tiene tres oleadas y un jefe, El Toro. Las oleadas bloquean el avance hasta derrotar a sus miembros. La señal GO permite seguir hacia la derecha. Después del jefe, llega al extremo derecho para pasar de zona. La dificultad aumenta con cada zona.

Hay tres vidas para toda la partida y 120 segundos por zona. Perder una vida devuelve a Axel al comienzo de la oleada con salud completa y dos segundos de invulnerabilidad. Los enemigos conservan el daño. El tiempo no se reinicia al perder una vida. El tercer jefe y la salida de su zona dan la victoria. Los puñetazos consecutivos forman una cadena de hasta tres golpes. La patada tiene más alcance y daño, con una recuperación mayor. El récord se conserva durante la sesión.

## Fuentes editables

- `Code`: lógica y controles en lenguaje ARU.
- `Images` y `Sprites`: BMP y sprites nativos, con seis poses por luchador. Versiones compactas para ESP32.
- `Maps`: mapa de pavimento editable; la decoración repetida se dibuja como tilemap.
- `Music`: tema original en el tracker de JARU.

Preparado para la LilyGo T4 V1.3. En la placa el audio está desactivado; Windows reproduce música y efectos.

El salto, la gravedad y el contacto con el suelo usan Scene y cuerpos físicos de JARU. Los ataques usan Sprite.hits durante sus intervalos de contacto. La cámara pertenece a Scene. El pool tiene un máximo de cuatro enemigos; las instancias comparten plantillas gráficas.

## Memoria

Presupuesto estimado de gráficos residentes RGB565: **201.224 bytes en Windows**, **119.496 bytes en la rama ESP32**. El framebuffer de 320 × 240 suma otros **153.600 bytes**; quedan fuera bytecode, VM, física, fuentes, audio y costes del asignador. Estas cifras no representan la memoria total del juego. Los botones corresponden a la LilyGo T4 V1.3; otras placas CYD/CYB pueden tener otro cableado.
