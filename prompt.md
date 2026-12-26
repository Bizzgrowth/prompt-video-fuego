# El prompt

Cópialo completo, cambia lo que está entre `[corchetes]` y pégalo en Claude Code, abierto en una carpeta vacía.

**Necesitas:** [Node.js](https://nodejs.org) 20 o superior, Google Chrome, [ffmpeg](https://ffmpeg.org/download.html) y una tarjeta gráfica que funcione con WebGL2 (casi cualquier computador de los últimos años la trae). Si te falta algún programa, el prompt le pide a la IA que te ayude a instalarlo. **Sale:** un storyboard, tres variantes para escoger y, con tu aprobación, un video MP4 vertical sin audio.

```text
Haz un video vertical donde el fuego cuenta la historia. Un fósforo se enciende y quema la pantalla; debajo aparece el problema. La llama se apaga por falta de atención. Otro fósforo quema la oscuridad y descubre mi producto, de noche, alumbrado solo por esa llama. Todo el fuego se simula con código y tiene que parecer de verdad.

MIS DATOS
- Marca: [nombre]. Logo: [logo.png con fondo transparente]. Cuenta: [@micuenta]
- Qué es la llama en mi historia: [un cliente interesado que espera respuesta]
- El comienzo: [9:40 P. M.] y [ALGUIEN TE ESCRIBIÓ]
- La espera: dos datos cortos [LEAD: INTERESADO / RESPUESTA: NINGUNA], una palabra [ESPERANDO] y lo que dice la caja de fósforos [TUS LEADS]
- El final malo: [SIN RESPUESTA] y [SE APAGÓ]
- Mi producto: [qué es], con [de 4 a 8] cosas que hace de verdad. Por cada una, dos líneas cortas y una captura: [Contesta / en segundos], [Agenda / la visita], [Recuerda / la cita]
- Palabra para comentar: [FUEGO] y remate: [y que no se te apague ningún lead.]
- Duración: [28,5 segundos]. 1080x1920, 30 cuadros por segundo.
Las pantallas se arman con mis capturas y con datos de ejemplo. Nunca muestres nombres, teléfonos ni mensajes reales de mis clientes. Si algo solo funciona cuando alguien lo activa, muéstralo activándose.

ANTES DE EMPEZAR
- Revisa si tengo Node.js 20 o superior, Google Chrome o Chromium, y ffmpeg con libx264. Si falta algo, muéstrame una sola lista: qué es, para qué sirve, cuánto pesa y si cuesta. Instálalo solo cuando te diga que sí (winget en Windows, Homebrew en Mac, el gestor de paquetes en Linux).
- Con mi permiso, instala en esta carpeta puppeteer-core y three y guarda en fuentes/ las letras en woff2, con licencia abierta. El video no debe depender de internet.
- Todo tiene que correr igual en Windows, Mac y Linux: arma las rutas con path.join y busca Chrome donde lo pone cada sistema.
- Si falta un dato de MIS DATOS, pregúntamelo en un solo mensaje. No inventes cifras, clientes, testimonios, funciones ni resultados. Lo que sea de ejemplo, dímelo.

LAS ESCENAS
1. 0,0-3,0 · SE ENCIENDE. Papel crema #F0ECE0. Un fósforo raspa en diagonal y deja una raya de fibras quemadas. A los 0,17 s estalla. El papel arde desde el fósforo y desde otros focos que nacen después. Detrás aparece una pared oscura, con luz dorada, y la primera frase.
2. 3,0-5,0 · LA ESPERA. Entra girando una caja de fósforos abierta, sobre crema, con uno encendido que se va gastando. Arriba, los dos datos se escriben; abajo, la palabra.
3. 5,0-7,2 · SE APAGA. La cámara se mete en esa llama y sale en la del fósforo grande: es la misma. La llama se encoge en 0,6 s, titubea y muere a los 6,2. Quedan un hilo de humo, una brasa roja que se enfría y casi todo en negro. Ahí cambia la frase.
4. 7,2-8,9 · SE VUELVE A ENCENDER. Fogonazo corto con chispas. Ahora arde el negro, y por los huecos ya se ve mi producto funcionando. El fósforo se retira hacia abajo cuando el producto se reconoce.
5. 8,9-25,5 · EL PRODUCTO, DE NOCHE. Una parada de 1,9 a 2,3 s por cada cosa que hace. La cámara vuela de una a otra. En cada parada pasa algo: un mensaje entra, una hora se elige con un toque, una cita cae en su casilla, un interruptor se enciende. La llama va encima del cliente, crece cuando lo atienden y se encoge cuando lo olvidan. Una parada muestra ese olvido, con un contador de días. La última enciende todas las llamas en fila.
6. 25,5-28,5 · EL CIERRE. La cámara entra en una llama y sale en el fósforo del comienzo, entero abajo a la derecha. Arriba: logo, «Comenta», la palabra enorme, el remate y mi cuenta. Todo puesto en 0,5 s. Solo la llama se mueve.
Si tengo menos de ocho cosas, acorta la escena 5; no la rellenes.

EL PAPEL QUE SE QUEMA
Míralo en un video real antes de empezar. Haz primero un clip de 2 segundos solo con esto y no sigas hasta que se vea de verdad.
- Calcula una sola vez a qué hora llega el fuego a cada punto, como una mancha que se expande desde varios focos (Dijkstra o fast marching, en una rejilla de 270 x 480). La velocidad es desigual, según un ruido de cuatro tamaños, y hacia arriba es el doble. Así salen bordes rotos y no círculos.
- Dale de siete a nueve focos: el primero junto a la cabeza del fósforo y los demás a 0,6, 1,0, 1,4 y 1,8 s, lejos de él. La primera quema tarda 2,15 s y la segunda 1,55.
- De afuera hacia el hueco: papel limpio; tostado, desde unos 150 px; marrón, desde 85; carbón negro con ceniza, en los últimos 45; una línea de brasa de 3 px, a tramos encendida y a tramos apagada; y el hueco. El ancho del carbón cambia de un punto a otro, de 3 a 40 px.
- El borde se encoge y se curva hacia la persona que mira: desplaza el papel hasta 30 px y dale relieve, con luz del fuego en los pliegues.
- Tuerce el borde con ruido de 11, 5 y 2 px, para que no se note la rejilla.
- Suben unas 60 pavesas: chispas finas, copos de ceniza que giran y unas pocas desenfocadas, cerca de la cámara.

EL FUEGO DEL BORDE
Simula un gas en WebGL2, con texturas flotantes: velocidad a 270 x 480 y combustible a 540 x 960, seis pasos por cuadro.
- El borde suelta combustible solo en algunos tramos, que cambian con el tiempo. El fuego parejo en todo el borde parece un marco.
- El combustible se mezcla con el aire, arde, deja hollín que brilla, sube por el calor, se arremolina y se gasta en 0,2 a 0,4 s. Conserva el volumen (unas 40 vueltas de presión por paso) y devuélvele los remolinos que la rejilla borra.
- El color sale del brillo: rojo naranja en el canto fino, naranja, amarillo y casi blanco adentro. Nunca un naranja parejo.
- La luz del fuego alumbra el papel cercano, en tres tamaños de desenfoque. El aire caliente tuerce apenas lo que se ve detrás.

LA LLAMA DEL FÓSFORO
No la simules: dibújala con una fórmula, para que sea estable y grande, de unos 770 px de alto y una cuarta parte de ancho.
- Base azul y transparente, zona oscura junto a la cabeza, cuerpo amarillo casi blanco y punta que se afina y a veces se suelta. Se mece despacio abajo y rápido arriba, con ruido que sube.
- Promedia cinco instantes muy juntos: sin eso, la punta tiembla.
- El fogonazo dura un cuarto de segundo: ancho, blanco y con unas 58 chispas que salen, frenan y caen.
- La cabeza queda negra y con grumos; el palo se tuesta cerca y se oscurece al alejarse de la luz.
- El humo son unas 36 líneas finas que suben juntas, ondulan y se abren arriba. La brasa es un punto rojo que se apaga en medio segundo.

EL PRODUCTO, ALUMBRADO POR LA LLAMA
- Rehaz mis pantallas como placas de verdad, con 16 px de grosor, cantos redondos y sombra que se abre al levantarse. Solo lo que importa en cada parada, ampliado: el texto más pequeño que haya que leer mide 56 px o más ya en cámara.
- La noche es azul muy oscura, de #0B1530 a #050A18. Hay una sola fuente: la llama. Luz ambiente fría y mínima; luz cálida que cae con la distancia, 1/(1 + r²/R²), con R entre 600 y 1.200 px. Lo cercano queda dorado y lo lejano, gris azulado.
- Comprime los brillos antes de llegar a blanco y pon un mínimo de luz a las placas con texto: tienen que leerse aunque la llama esté lejos.
- El fuego solo brilla alrededor de sí mismo. Ni neblina en todo el cuadro ni rayos.
- La cámara tiene 34 grados de campo e inclina las placas entre 10 y 16. Cada vuelo dura 0,47 s, arranca y frena fuerte; en la parada sigue acercándose un 5 %, casi sin notarse.
- Lo que cae pesa: acelera, toca, rebota una vez y su sombra se cierra.

LETRA
- Hubot Sans ancha (Expanded). En el fuego, mayúsculas de peso 480 con un degradado dorado de #B98647 a #FFEBC0, que llenan 876 px de ancho; sobre el humo, gris azulado. En el producto, 94 px y peso 640: primera línea crema #FFF3DC, segunda dorada #FFB65A.
- Hora, 58 px en una etiqueta dorada. Datos, 63. Contador, 128. «Comenta», 99. Remate y cuenta, 69.
- Los títulos entran cuando la cámara frena y salen cuando arranca. La frase que aparece detrás del papel empieza a contar su tiempo cuando ya ningún fuego la cruza.

QUE SE LEA, POR ENCIMA DE CUALQUIER EFECTO
- Tamaños mínimos en 1080 de ancho: frase 72 px, palabra suelta 150 px, texto de apoyo 56 px, llamada a comentar 66 px; peso 600 o más.
- Contraste mínimo con el fondo, medido en el peor cuadro: 4,5:1 en frases grandes y 7:1 en texto de apoyo.
- Cada frase queda entera y quieta 0,3 s por palabra, y nunca menos de 1 s. Mídelo con código, desde que termina de entrar hasta que empieza a salir. La escena se puede mover; la frase, no.
- En vertical, todo lo importante va entre los 270 y los 1440 px de alto y entre los 64 y los 940 px de ancho: el resto lo tapan los botones de la aplicación. Nada cruza por encima de un texto mientras se lee.
- Deja aire alrededor de cada letra en máscaras y recortes: las tildes, la ñ, la «g» y el «¿» son lo primero que se corta.
- El cierre queda completo y quieto al menos 2,5 s: logo, «Comenta», la palabra y mi cuenta.

CÓMO SE DIBUJA
- Una página con un solo lienzo <canvas> del tamaño final y una función dibuja(t) que pinta el segundo t completo, sin depender del cuadro anterior. El mismo t da siempre la misma imagen, en cualquier orden.
- Prohibido Math.random, Date, setTimeout y las animaciones de CSS. Para el azar, una función con semilla.
- Tres archivos: datos.js (textos, colores, logo y tiempos), efectos.js (piezas que se repiten) y escenas.js. Cambiar una frase no debe tocar el dibujo.
- Espera a que carguen letras e imágenes antes del primer cuadro. Lo que no cambia se dibuja una vez y se reutiliza.
- Las dos quemas son una simulación: cada cuadro sale del anterior. Es la única excepción. Avanza siempre en orden, con el mismo paso de tiempo; si te piden un cuadro anterior, empieza de cero. Al exportar por partes, corta donde empieza una quema o repite la simulación desde su primer cuadro: si no, el fuego salta en la unión.
- El fósforo, la caja y el producto van en three.js; el fuego, en WebGL2; los textos, planos, en el lienzo principal.
- Desenfoque de movimiento: promedia instantes repartidos en medio cuadro. 32 cuando la cámara entra en la llama, 16 en los vuelos, 8 cuando algo cae y 1 cuando está quieto.

CÓMO SE EXPORTA
- Un servidor local de Node en 127.0.0.1 y puppeteer-core abren Chrome sin ventana. No captures la pantalla: es lo más lento.
- La página pide dibuja(i/30) y codifica cada cuadro ahí mismo con VideoEncoder (WebCodecs): avc1.640029, 40 Mb/s variables, por procesador, formato annexb y un cuadro clave al empezar cada parte. Espera cuando haya más de 2 cuadros en cola y manda los trozos a Node en orden, con fetch.
- Trabaja por partes de 60 cuadros, cada una en su archivo. Si Chrome se cierra, ábrelo y sigue en la parte que falta.
- ffmpeg une las partes en orden (con -r 30 antes de la entrada, porque el H.264 suelto no trae tiempos) y deja el MP4: H.264 yuv420p, -crf 18, etiquetas bt709, 30 cuadros por segundo, faststart, sin audio.
- Compara un cuadro del MP4 con el mismo cuadro del lienzo. Si un color plano cambia más de 3 niveles de 255, o si Chrome no trae H.264, manda cada cuadro como PNG a ffmpeg con scale=out_color_matrix=bt709:out_range=tv.

TRES PASOS, SIN SALTAR NINGUNO
Primero escribe en una frase el propósito: quién mira, qué se lleva y qué hace después. Una escena que no le sirva a esa frase, sobra.
1. STORYBOARD. Dibuja con el mismo código del video un cuadro final por escena, a tamaño real, y júntalos en una hoja con el segundo, el texto y qué pasa. Muéstramela y detente hasta que la apruebe.
2. VARIANTES. Con el storyboard aprobado, dibuja las escenas 1, 3, 5 y el cierre en tres versiones que se distingan de verdad: A, el papel crema y la noche azul de aquí; B y C, con otro papel, otro color de noche, otra letra y otra altura de cámara. Ponlas lado a lado, con letra (A, B, C…). Puedes recomendar una; elijo yo, o te pido combinar.
3. VIDEO. Solo con el storyboard y la variante aprobados. Antes del final, saca un borrador a la mitad del tamaño para revisar el movimiento. Cada versión lleva número nuevo (video_v1.mp4, video_v2.mp4); nunca reemplaces una anterior.
El video va mudo. Pon sonido solo si te lo pido. Si pido que aparezca una persona, déjala como avatar en una capa aparte, con sus tiempos, para cambiarla después por mi grabación.

ANTES DE MOSTRARME ALGO
Mira tus propias imágenes; no respondas de memoria. Con un solo «no», corrige y vuelve a mirar.
1. A 200 px de ancho, ¿leo todas las frases sin esfuerzo? ¿Ninguna está tapada, cortada o montada sobre otra?
2. ¿Cada frase cumple tamaño, contraste, tiempo y zona segura, medidos?
3. ¿Hay un color que manda y puedo señalar de dónde viene la luz? ¿Las sombras le hacen caso?
4. ¿Alguien que no conoce la marca entiende sin sonido qué es y qué hacer?
5. ¿Ningún cuadro parece plantilla, diapositiva o calcomanía?
Con el video hecho, además:
6. Saca 6 cuadros por segundo y míralos todos. Mira de a uno los 6 anteriores y los 6 posteriores a cada corte: busca saltos, bordes sin pintar y destellos que no pusiste.
7. Dibuja el mismo segundo dos veces, con otros en medio: deben salir idénticos.
8. Comprueba con ffprobe tamaño, duración, 30 cuadros por segundo y que no haya audio.
9. Pon la quema junto a un video real de papel ardiendo. ¿El borde es irregular? ¿Se tuesta antes de romperse? ¿El fuego sube, se suelta y se acaba? Si parece un marco naranja o una mancha que crece, no está listo.
Al entregar, dime qué revisaste y qué quedó sin resolver.

LÍMITES
Usa solo mis imágenes y lo que dibujes con código. Nada de generadores de video, plantillas, logos ni pantallas de otras empresas, ni cuadros de videos ajenos.
```
