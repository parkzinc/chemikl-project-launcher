# Cambios

## 2026.12.20-1523

- **Ahora es VODKA 0.8.1**, la ultima version oficial. Tu partida sigue igual (`%APPDATA%\VodkaChemikl`).
- **Muy importante, contra los cierres ("device removed")**: la primera vez que toques JUGAR te va a preguntar por el **ajuste de NVIDIA**. Decile que **Si** y acepta el permiso de administrador. Te lo pide de nuevo aunque ya lo hayas hecho, porque ahora el juego se llama `vodka.exe`. Sin esto la 0.8.1 se cierra sola cada media hora.
- **ViceCam: la camara del auto como quieras, con flechas 3D en el GPS.** Adentro de un auto: **Av Pag** la prende y apaga, **Re Pag** abre su menu, el mouse mira alrededor.
- **VISE 0.9.1**: lo que hace andar a ViceCam. Trae su propio menu de trucos y opciones.
- **TrueKeys 0.6.2**: arregla el mouse en la meditacion de Jason y otros minijuegos. Shift corre mientras apuntas, V apunta con la mira, R pega con el arma. Si nunca cambiaste teclas, se pasan solas a las nuevas (el `truekeys.ini` viejo queda guardado al lado).
- **Las casas (Homestead) se instalan aparte**: su autor pide que no se suba a otro lado. Baja el **Homestead Installer** de https://git.gtahub.st/seven/homestead-installer/releases/latest y elegi la carpeta `vodka\mods` de donde instalaste Chemikl Project. En el juego: pausa en mundo libre y entra a **Homestead** debajo de Ajustes (o **H** en la pausa). Guarda a mano despues de comprar una casa.
- La primera vez vuelve a compilar shaders ("Compiling pipelines") y puede tardar bastante. No lo cierres.
- Si el juego se cierra, manda el log a Chemikl: `%APPDATA%\VodkaChemikl\logs\play.log`.

## 2026.12.14-2138

- **TrueKeys: teclado y mouse de verdad.** Cada tecla hace la accion del juego segun lo que estes haciendo (a pie, apuntando, en auto, en avion, en menus). El mouse mueve la camara, el mapa y la rueda de armas, y los botones en pantalla muestran teclas. Se instala solo la primera vez que tocas JUGAR sin Joystick.
- Las teclas se cambian en `truekeys.ini`, en la carpeta del juego. Los cambios se aplican al toque, sin reiniciar. Mapa de controles: https://fivenine.github.io/truekeys/
- **Con Joystick marcado** se juega como siempre: TrueKeys se saca solo y vuelve la proxima vez que juegues con teclado.
- **Shaders mas rapido:** con 24 GB de RAM o mas, la compilacion de shaders usa mas nucleos del procesador.
- Algunos antivirus pueden avisar por TrueKeys (`truekeys.dll`), porque reemplaza un archivo del juego y lee el teclado. Es codigo abierto (`fuente-truekeys.zip` en esta repo).

## 2026.12.13-1708

- **Ahora es VODKA 0.7.0** en lugar de GIMZZY. VODKA es otra version de larp, con muchos arreglos de estabilidad, de reflejos, de sombras y del manejo con teclado.
- **Tu partida se copia sola** la primera vez que tocas JUGAR. Queda en `%APPDATA%\VodkaChemikl`. La de GIMZZY no se toca.
- Los ajustes arrancan de cero: DLSS en modo performance y frame generation x2. Se cambian en el juego con F10.
- Con **Joystick** marcado, los botones en pantalla quedan siempre los del joystick.
- La primera vez vuelve a compilar shaders ("Compiling pipelines") y puede tardar bastante. No lo cierres.
- Si el juego se cierra, manda el log a Chemikl: `%APPDATA%\VodkaChemikl\logs\play.log`.

## 2026.12.09-0514

- **GIMZZY V4:** la version nueva de GIMZZY. Anda bastante mas fluida y se cierra menos que la anterior.
- **Tu partida y tus ajustes se copian solos** la primera vez que tocas JUGAR (quedan en `%APPDATA%\GimzzyLarpV4`; la carpeta de la version anterior queda como estaba).
- La primera vez vuelve a compilar shaders ("Compiling pipelines") y puede tardar bastante. No lo cierres.
- Puede que algunos objetos se vean azulados cuando estan delante del agua. Es un detalle conocido de larp y todavia no tiene arreglo.
- Si el juego se cierra, manda el log a Chemikl: `%APPDATA%\GimzzyLarpV4\logs\play.log`.

## 2026.12.06-1423

- **Sonido que se entrecortaba despues de jugar un rato largo:** arreglos de audio que vienen de larp. El sonido ya no espera a que se terminen de preparar los demas sonidos, y queda fijo en la memoria RAM para que Windows no lo mande al disco.
- Arreglado el audio de las llamadas por telefono.
- Si el sonido se corta igual, avisale a Chemikl. Tambien podes probar `audio_gain = 1` en `options.ini` (carpeta `gimzzy`).

## 2026.12.06-0326

- **Menos cierres del juego despues de jugar un rato largo** ("device removed"): arreglos de la placa de video que vienen de larp (memoria que se liberaba mientras la placa la seguia usando, copias sin sincronizar y un shader que se podia trabar).
- Agua sin mosaicos raros en algunas zonas.
- Si el juego se cierra igual, el log ahora guarda exactamente en que se trabo la placa: mandaselo a Chemikl (`%APPDATA%\GimzzyLarp\logs\play.log`).
- La primera vez que abras esta version puede volver a compilar shaders un rato. No lo cierres.
- Si se corta el sonido: en la carpeta `gimzzy`, abri `options.ini` y poné `audio_gain = 1`.

## 2026.12.05-2350

- **Cambio grande: ahora el juego corre con GIMZZY** en vez de la version anterior. Se ve mucho mejor (1440p, mas distancia de dibujado, mas detalle) y se siente mas fluido.
- **Tu partida se pasa sola** la primera vez que tocas JUGAR.
- **La primera vez tarda mucho:** compila shaders ("Compiling pipelines", puede ser media hora o mas). No lo cierres. Despues arranca rapido.
- Si tenes placa NVIDIA, te pregunta una vez si queres hacer un ajuste del driver que evita que el juego se cierre solo a los pocos minutos. Recomendado: si.
- Nueva opcion en el launcher: **Juego con joystick** (muestra los botones de Xbox en vez de las teclas de la PC).
- En el juego, **F10** abre el menu (DLSS/FSR, frame generation y mas).
- Arreglado: el juego a veces dejaba de guardar la partida.
- Necesita unos 12 GB libres en la carpeta de instalacion (para los shaders).

## 2026.12.04-1928

- Se fueron los puntitos brillantes y el velo palido en los interiores (polvo y humo iluminados como si estuvieran al aire libre). Funciona con la luz ambiente del menu F1 activada.
- Un poco mas de fps: algunas texturas se copian en un paso en vez de dos.

## 2026.12.04-1901

- Mas fps reales en zonas pesadas: la imagen se manda a la pantalla en paralelo y la placa de video casi no espera entre tareas.
- Usa menos memoria RAM (hasta un par de GB menos).
- Menos parpadeo en arboles y objetos.
- La luz ambiente del menu F1 (para interiores oscuros) ahora cuesta menos a la placa.

## 2026.12.03-1755

- Arreglado un cierre del juego que podia pasar en cualquier momento (venia de una opcion de la version anterior).
- Mas fps en zonas pesadas (por ejemplo el capitulo 2): la placa espera menos por cuadro.
- Con pocos fps el juego ya no va en camara lenta: mantiene su velocidad real.
- Arreglos de shaders y de texturas que se veian viejas un instante.
- Si se cuelga la placa ("device removed") o se cierra el juego, el log ahora guarda mas datos para ver por que.

## 2026.12.01-1920

- Mas fps: el juego hace menos trabajo inutil por cuadro (menos carga para el procesador).
- Arreglada una fuga de memoria de la placa de video: se iba llenando con el tiempo, el juego se ponia cada vez mas lento y podia terminar en "device removed".
- Si se te cuelga la placa: apaga RAY TRACING en el menu F1 (es experimental y muy pesado).

## 2026.12.01-0025

- Mas fps: el juego tiene prioridad en la placa de video y en Windows, y se comparan menos datos por cuadro.
- Arreglado un error en las copias de memoria que podia colgar la placa de video ("device removed").
- La preparacion de shaders vuelve a tardar unos minutos la primera vez.

## 2026.11.30-2207
- Menos tirones y trabas mientras se carga la ciudad (al manejar y al girar la camara).
- Menos parpadeo de superficies: mantienen su textura hasta que llega la nueva, en vez de verse grises un instante.
- Las texturas pasan menos tiempo borrosas.
- Shaders con menos instrucciones para la placa. La primera vez que abras esta version, la preparacion de shaders tarda unos minutos.

## 2026.11.30-1948
- Las texturas grandes se preparan mas rapido antes de pasar a la placa (cargas un poco mas agiles).

## 2026.11.30-1848
- Las escenas llegan a su velocidad normal mucho antes despues de cargar (antes tardaba unos segundos en estabilizarse).
- Menos trabajo de CPU por frame revisando texturas.
- Sonido procesado mas rapido.
- Arreglo de algunas texturas que no se cargaban.

## 2026.11.30-1758
- Al tocar JUGAR, antes de abrir el juego se preparan los shaders que ya usaste en partidas anteriores. Despues de cada actualizacion (o de actualizar el driver de la placa) eso tarda unos minutos la primera vez; despues son segundos. Menos tirones en la carga y al empezar a jugar.

## 2026.11.30-1722
- Menos trabajo de CPU por frame: la memoria que no cambio ya no se vuelve a revisar entera.
- Las texturas cargan antes en PCs con bastante RAM (antes se frenaban aunque sobrara memoria).
- Colores corregidos en algunas texturas que se veian demasiado claras o con pocos tonos oscuros.
- Arreglo de sonidos que se cortaban o terminaban mal.

## 2026.11.30-1454
- Menos caida de fps al girar la camara: cuando el juego escribe memoria, solo se rehace lo que esa escritura toca.
- Descompresion de texturas con menos trabajo extra por textura.
- Pequenas mejoras de CPU al leer texturas y al ordenar copias a la placa.

## 2026.11.30-0518
- Texturas que tardan en cargar (reflejos de autos y otras) se ven grises en vez de negras o de colores raros.
- Con la placa llena, las texturas cargan en version chica en vez de quedar vacias o mostrar otra textura (caras blancas o verdes, autos verdes).
- Descompresion de texturas mas rapida (en Ryzen 7000/8000 y otros con AVX-512, hasta 3 veces) y con el orden correcto de detalles en algunas texturas.
- El mapa del menu ya no congela el juego unos 10 segundos por frame.
- Menos trabajo de la placa por frame para detectar cambios en memoria.
- Algunas particulas que antes no aparecian ahora se ven.

## 2026.11.30-0340
- Arreglo de texturas que se ponian verde fuerte o negras (autos y otras cosas).
- Partes de los autos que desaparecian un segundo despues de verse.
- DLSS con menos manchas al mover la camara.
- Recomendado: DLSS en Performance (en Balanced la cara de Jason se puede ver mal).

## 2026.11.30-0138
- Menos congelamientos: si la placa se traba esperando algo, el juego sigue en vez de quedarse colgado (sobre todo en las cargas).

## 2026.11.29-2126
- Controles nuevos estilo GTA V: a pie y en vehiculo cambian solos al subir o bajar con F (si quedan al reves, Bloq Mayus).
- Las teclas se cambian ADENTRO del juego con F5 (se guardan solas). La guia esta en controles.txt.
- Click izquierdo y derecho juntos ahora funcionan (LT + RT, por ejemplo para centrarte).
- Mas hilos del procesador para preparar cada frame, segun tu PC.
- Agua sin bloques oscuros.
- Arreglos de texturas, terreno y sombreado.

## 2026.11.29-1643
- Un poco más de fps: menos trabajo del procesador en cada frame (copias de memoria más rápidas y menos consultas a Windows).
- Placas de 12 GB o más: usan hasta el 88% de su memoria antes de pasar datos a la RAM de la PC (menos bajones en el mundo abierto).
- Frame generation DLSS más limpio (menos errores en la imagen).
- Menos cierres del juego por falta de memoria, y deja de avisar falta de memoria cuando hay RAM libre.
- Las texturas de los interiores cargan antes (menos pantallas negras al entrar).
- Arena de las playas e islas bien dibujada.
- Cinemáticas más suaves.

## 2026.11.29-0138
- Arreglado un cierre del juego después de un rato de jugar (se apagaron dos ajustes que lo provocaban, sin perder fps).

## 2026.11.29-0137
- Si el juego se cierra enseguida o con un error, la ventana negra queda abierta con el mensaje: sacale una foto y mandásela a Chemikl.
- Aviso: no abrir game_scarlett_master.exe directamente (da errores de xmem.dll y d3d12_xs.dll). El juego se abre solo con JUGAR.

## 2026.11.28-1938
- El launcher ahora muestra estas novedades abajo de los botones.

## 2026.11.28-1934
- Los árboles y arbustos ya no desaparecen a lo lejos: ahora se ven en toda la distancia.
- Cálculos más exactos en los efectos visuales (menos detalles raros en la imagen).
- Arreglo en cómo se leen datos que vuelven de la placa de video.

## 2026.11.28-1759
- Frame generation x2 con DLSS (se ve mejor que FSR). En placas sin DLSS usa FSR x2.

## 2026.11.28-1710
- Primera versión del Chemikl Launcher: instalar, actualizar y jugar con pocos clics.
- Controles de PC con teclado y mouse.
- Arreglos visuales: agua bajo el mar, caras, transiciones de lejos/cerca (menos parpadeo, por ejemplo en los autos) y otros detalles de imagen.
