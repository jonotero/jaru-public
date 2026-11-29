# Pocket GP

Carreras arcade con vista cenital y el circuito completo en una sola pantalla de **320 × 240**. Cuatro coches, tres trazados originales, cinco vueltas por carrera, derrapes, choques, clasificación y campeonato por puntos. La cámara permanece fija durante toda la carrera.

Tu coche es el **rojo con franjas blancas**, señalado con una pequeña flecha. Acelera automáticamente. Gira antes de llegar a la curva y utiliza el freno para reducir velocidad; frenar mientras giras hace que el coche deslice más.

## Jugar

Abre `PocketGP.jpr` en JARU IDE. Para probarlo en el ordenador, selecciona Windows y ejecuta el proyecto.

| Acción | Windows | TTGO |
|---|---|---|
| Girar a izquierda/derecha del coche | Flechas izquierda/derecha | GPIO 39 / GPIO 38 |
| Frenar / provocar derrape al girar | Espacio | GPIO 37 |
| Empezar / siguiente carrera | Enter o Espacio | GPIO 37 |
| Recuperar coche | R | Mantener los tres botones durante un segundo |
| Pausa | P | — |
| Activar/desactivar conducción de demostración | D | Automática desde la portada |
| Salir | Escape | — |

Los giros son relativos al coche, como en los arcades de circuito completo. No hay que mantener un acelerador. Salir del asfalto reduce la velocidad; recuperar el coche añade dos segundos al cronómetro. La portada inicia una demostración a los diez segundos. Pulsa una dirección o freno para tomar el control durante ella.

## Campeonato

1. **Palm Park:** circuito amplio de parque, palmeras, césped y gradas.
2. **Copper Canyon:** circuito de desierto con un entrante que obliga a enlazar curvas.
3. **Midnight Docks:** trazado asimétrico entre contenedores y alumbrado de puerto.

Cada carrera empieza con una cuenta atrás de tres segundos y termina cuando cualquiera de los cuatro coches completa cinco vueltas. El primero en completar las cinco vueltas gana; los demás quedan clasificados por su avance en ese momento. La posición se calcula por el avance de los coches; se reparten **10, 6, 3 y 1 puntos**. La clasificación final muestra los puntos acumulados en las tres carreras. Se registran los tiempos de vuelta y se muestra la mejor vuelta al terminar cada carrera.

Las vueltas requieren cruzar en orden los puntos de control del circuito. Cruzar la meta en sentido contrario, omitir los controles o atravesarlos fuera de la pista no concede una vuelta. Los rivales utilizan la misma conducción, inercia y colisiones que el jugador. Todos los coches chocan entre sí usando como carrocería el collider de su sprite, el rectángulo ajustado al coche en el editor de sprites, que gira con ellos; se resuelven también los contactos con varios coches a la vez. Cada rival tiene una trazada y un ritmo propios: el azul corre más en recta y frena antes, el amarillo apura las curvas y el blanco prefiere una línea más exterior. Varían suavemente el ritmo y buscan un lado para adelantar al acercarse a otro coche.

## Recursos de JARU

- `Code/PocketGP.aru`: conducción, rivales, carreras, cronómetros e interfaz.
- `Code/Hardware.aru`: botones y sonido; `Tracks.aru`: geometría de la trayectoria.
- `Images/Cars.bmp` y `Sprites/*.spr`: cuatro coches de pixel art a 12 × 17 píxeles; JARU los rota al girar.
- `Images/*Tiles.bmp`, `Maps/*.map`: atlas y mapas de los tres circuitos, sólo con terreno, bordillos y parrilla.
- `Sprites/PalmTree*`, `Tree*`, `Parasol*`, `Flowerbed*`, `Garage*`, `Grandstand*`, `Rocks*`, `Cactus*`, `Container*`, `Floodlight*` y `Tyres*`: decoración independiente, con imágenes y colliders editables.
- `Scenes/*.scn`: escenas nativas de 320 × 240 y cámara fija. La capa **Solid scenery** coloca 12, 9 y 8 sprites estáticos en cada circuito.
- `Music/*.jms`: cinco temas editables en el tracker, para portada, circuitos y resultados. Incluye efectos de salida y motor sintetizado.

El terreno utiliza tilemaps de 108, 123 y 116 tiles únicos. La decoración está separada en 29 objetos colocados en las escenas, con 23 recursos de sprite reutilizables. Sólo se cargan el atlas y los objetos del circuito activo; los objetos repetidos comparten sus gráficos. El juego mantiene cuatro coches y 24 partículas.

Los árboles, sombrillas, parterres, edificios y el resto de objetos son cuerpos estáticos: todos los coches chocan con ellos, rebotan ligeramente y pueden deslizarse por el lateral. La geometría se lee de los sprites cargados por la escena, sin una segunda lista de posiciones en el código. Para mover un objeto, edítalo en **Solid scenery**. Su collider es el de su sprite: se cambia en el editor de sprites y todas las copias del objeto lo usan. Los colliders de la decoración pueden ser rectángulos o círculos y respetan el giro de la instancia. Los coches también chocan con el collider de su sprite. La detección la hace `sprite.contacts()` de JARU, que devuelve la normal y la profundidad de cada contacto; la respuesta al choque, empuje y pérdida de velocidad, sigue siendo del juego.

Puedes editar los gráficos y la decoración en JARU. Si cambias la forma de la carretera, ajusta también la geometría de `Tracks.aru`, utilizada por la conducción de los rivales y los puntos de control.

## ESP32

Preparado para la **TTGO/LilyGo T4 V1.3: ESP32 clásico, pantalla ILI9341 240 × 320 rotada a 320 × 240 y botones 39/38/37**. Comprueba que el cableado corresponde a tu placa.

El objetivo del bucle es 30 FPS. El peor caso de gráficos activos ocupa **78.238 bytes en RGB565**, incluidos coches y decoración, aparte del framebuffer, código, datos y memoria de la VM. La partición de datos del ESP32 de 4 MB tiene capacidad suficiente para los recursos del juego.

El audio funciona en Windows; en ESP32 está desactivado hasta configurar el altavoz o dispositivo de audio y activar `ESP32_AUDIO` en `Hardware.aru`.
