# Deadlock Counter

Te dice qué comprar en Deadlock según tu héroe, los enemigos y el minuto de partida. Para Windows 10 y 11.

**[Descargar el instalador](https://github.com/lMayol/deadlock-counter-descargas/releases/latest/download/Deadlock-Counter-instalador.exe)**

Te dice qué comprar en Deadlock según tu héroe, los enemigos y el minuto. Mira tu pantalla para saber cómo va la partida; no toca el juego.

### Instalar

1. Descarga **Deadlock-Counter-instalador.exe** (unos 65 MB) de
   https://github.com/lMayol/deadlock-counter-descargas/releases/latest
2. Ábrelo. Windows avisará con una ventana azul: **"Windows protegió su PC"**. Pulsa **Más información → Ejecutar de todas formas**.
   Sale porque el instalador no lleva firma de Microsoft, que se paga cada año. Descárgalo solo de ese enlace.
3. Siguiente, siguiente y listo. No pide permisos de administrador ni nada más.

### La primera vez

- Ábrelo con internet. Durante el primer minuto baja los iconos del juego.
- En "Partida" debe poner **"Companion conectado"** (el companion es la parte que lee la pantalla).
- Tu Steam ID, en Ajustes, es opcional: funciona sin él.

### En partida

- Pon el juego en **ventana sin bordes** y en el **monitor principal**.
- Abre el **marcador (Tab)** un par de segundos al empezar, y luego de vez en cuando: de ahí salen los enemigos y sus objetos.
- Al empezar, **marca tus dos rivales de línea** haciendo clic en ellos en la app: es lo único que no se ve en pantalla.
- La primera vez que abras el Tab con el juego en español tardará unos segundos: está detectando el idioma.
- ¿Un solo monitor? Mira el siguiente apartado.

Funciona a 1920x1080 y 2560x1440, con el juego en español o en inglés. Con otras resoluciones o idiomas puede fallar: si es tu caso, manda
un diagnóstico.

### ¿Una sola pantalla? Míralo en el móvil

No hay que instalar nada en el móvil. Solo hace falta que esté en **la misma Wi-Fi** que el PC.

1. En la app, pulsa **"Ver en el móvil"**.
2. La primera vez, Windows preguntará por el **Firewall**: marca **Redes privadas** y pulsa **Permitir**.
3. Escanea el código QR con la cámara del móvil y abre el enlace.
4. Toca la página una vez, para que la pantalla no se apague, y apoya el móvil junto al teclado.

Verás en grande qué comprar y qué habilidad subir. Los botones **Hecho**, **Saltar** y **Deshacer** hacen lo mismo que en el PC, y ahí también
puedes marcar a tus dos rivales de línea. Cuando cambia la compra, la página destella (en Android también vibra).

- **Como una app:** espera unos 5 segundos con la página abierta y, en el menú del navegador (o Compartir, en iPhone), elige **Añadir a
  pantalla de inicio**. El icono vale siempre, sin escanear otra vez. Mira antes la dirección de la página: si lleva el nombre de tu PC y
  `.local`, seguirá valiendo aunque el router le cambie la dirección al PC. Si son números (`192.168…`), tu móvil no encuentra el PC por su
  nombre: funciona igual, pero si un día no conecta, vuelve a escanear el código y a añadir el icono.
- **Si se apaga la pantalla:** en Android, Pantalla → Tiempo de espera. En iPhone, Pantalla y brillo → Bloqueo automático → Nunca, sin el modo de
  bajo consumo.
- **Si no abre la página:** mira que el móvil no esté con datos ni en la red de invitados, y que en Windows tu red sea **Privada**
  (Configuración → Red e Internet → Propiedades). Si cerraste la pregunta del Firewall, busca en Windows "Permitir una aplicación a través de
  Firewall" y marca **deadlock-companion** en Privada.
- **No pases el código ni el enlace del móvil:** quien los tenga y esté en tu Wi-Fi puede ver y tocar tu plan. Si se te escapa, pulsa **"Olvidar móviles
  emparejados"** y escanea de nuevo.

**¿No quieres mirar el móvil?** Usa la **voz**: te lee la siguiente compra y la habilidad cuando toca. Se enciende y se apaga con el botón
**"Voz"** de arriba, que al encenderla dice "Voz activada" para que compruebes que se oye.

**Ventanita encima del juego:** en Ajustes, activa **"Ventanita con la siguiente compra"**. Arrástrala donde no moleste. Solo se ve con el juego en
**ventana sin bordes**.

### Si algo va mal

1. Durante una partida, pulsa **"Enviar diagnóstico"** en la app. Si te lo pide, vuelve al juego 10 segundos.
2. Se abre una carpeta con un archivo **.zip**. Mándaselo a quien te pasó la app.
   Lleva una captura de tu pantalla (se ven los nombres de los jugadores) y el registro de lo que ha leído. No se manda solo.

Si pone todo el rato "Arrancando el lector de pantalla…", puede que tu antivirus haya bloqueado `deadlock-companion.exe`.

### Actualizaciones

Se actualiza sola al abrirla, tanto la app como los datos de cada parche. Ábrela antes de jugar: si hay versión nueva, se cierra y se vuelve
a abrir una vez. Con la partida en marcha espera a que acabe.

Los datos salen de [deadlock-api.com](https://deadlock-api.com). Proyecto de aficionados, sin relación con Valve.
