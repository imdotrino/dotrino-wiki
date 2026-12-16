---
title: Los juegos
description: Ajedrez, Cuarenta, Cards, Sudoku, Offroad, Critters, Diamonds, Trivia y GridGame: qué es cada uno y cómo se juega.
---

# Los juegos

Todos se abren en el navegador, se pueden [instalar](/empezar/instalar-apps/),
funcionan sin conexión (los de un jugador) y **no piden cuenta**. Tu progreso
vive en tu aparato.

## De dos o más jugadores

### Ajedrez

[`chess.dotrino.com`](https://chess.dotrino.com/) · repo
[`dotrino-chess`](https://github.com/imdotrino/dotrino-chess)

Ajedrez en línea. Creas una partida **pública** (cualquiera la ve en el lobby y
entra) o **privada** (pasas el enlace a quien quieras) y se juega en tiempo real.

### Cuarenta

[`cuarenta.dotrino.com`](https://cuarenta.dotrino.com/) · repo
[`dotrino-cuarenta`](https://github.com/imdotrino/dotrino-cuarenta)

El juego de naipes tradicional del Ecuador, para **2 ó 4 jugadores**, con sus
reglas de siempre: caídas, ronda y las 40 piedras.

### Cards

[`cards.dotrino.com`](https://cards.dotrino.com/) · repo
[`dotrino-cards`](https://github.com/imdotrino/dotrino-cards)

Juegos de cartas cuyas **reglas escribes tú**: qué cartas hay, dónde se ponen, cómo va
el turno y qué hace cada carta. Trae tres para empezar: **Monstruos** (sacas criaturas
con tu energía y atacas al héroe rival), **Ocho locos** y **Cuarenta**.

- **Jugar**: eliges el juego y cuántos juegan. Se juega en un solo aparato, pasándolo de
  mano en mano; si el juego tiene cartas en la mano, la pantalla se tapa entre turnos y
  cada quien pulsa «Ver mi mano» cuando le toca. Tocas una carta para jugarla, o eliges
  la acción abajo y luego las cartas.
- **Cambiar las reglas**: «Copiar y editar» abre las reglas en un editor que te avisa
  al momento si algo no se puede jugar. «Probar» lo juega sin guardarlo.
- **Pedírselo a una IA**: «Copiar instrucciones para una IA» copia la explicación del
  formato con un ejemplo. La pegas en la IA que uses, describes el juego que quieres y
  pegas su respuesta en el editor. Cards no habla con ninguna IA.
- **Tus juegos** se guardan en tu almacén, con tu perfil, y llegan a tus otros aparatos.

### GridGame

[`gridgame.dotrino.com`](https://gridgame.dotrino.com/) · repo
[`dotrino-gridgame`](https://github.com/imdotrino/dotrino-gridgame)

**En desarrollo.** Un mundo cooperativo sobre una cuadrícula: cada jugador arma su
entorno y se explora un mundo infinito con objetos, personajes y enemigos
programables.

#### Tu directo de TikTok en la partida

Si transmites en TikTok, puedes ver el chat y los regalos de tu directo dentro de
GridGame, y quien juega contigo puede enlazar su cuenta de TikTok con su perfil de
Dotrino.

Hace falta un programa en tu computadora mientras transmites,
[`dotrino-tiktok-live`](https://github.com/imdotrino/dotrino-tiktok-live), emparejado
con tu cuenta como un aparato más:

```sh
npm ci
node bin/cli.js enroll '<invitación de tu bóveda>'
node bin/cli.js serve --user <tu usuario de TikTok>
```

- **Tú** abres GridGame con la misma cuenta y ves el chat y los regalos en un panel.
  Quien tiene su TikTok enlazado sale marcado.
- **Quien juega contigo** ve «Enlazar mi TikTok». Le sale un código, lo escribe en el
  chat de tu directo y queda enlazado. Con «Quitar el enlace» lo deshace cuando quiera.
- **Qué cuenta de TikTok es qué perfil** lo guarda solo ese programa, cifrado en tu
  computadora. En el perfil de la persona queda «verificado en TikTok», sin su usuario
  de TikTok.
- TikTok no tiene una forma oficial de leer un directo. El programa usa una librería
  que lee lo mismo que la web de TikTok, y la conexión la firma un servicio externo
  (Euler Stream), que ve a qué directo te conectas. Si TikTok cambia algo, puede
  dejar de funcionar.

## De un jugador

### Sudoku

[`sudoku.dotrino.com`](https://sudoku.dotrino.com/) · repo
[`dotrino-sudoku`](https://github.com/imdotrino/dotrino-sudoku)

Sudoku con **aventura de niveles**: un mapa con caminos que se bifurcan y **jefes**
que se abren con **estrellas** (ganas de 1 a 3 por nivel según cómo lo resuelvas).
Cuatro dificultades, **reto diario** y notas a lápiz, deshacer y cronómetro.

Cada nivel es el **mismo para todos**, así que si compartes uno, tu amigo juega
exactamente ese reto — y compartirlo te da **una pista** para gastar.

### Offroad

[`offroad.dotrino.com`](https://offroad.dotrino.com/) · repo
[`dotrino-offroad`](https://github.com/imdotrino/dotrino-offroad)

Carreras de **camionetas todoterreno** con la pista entera en pantalla, vista en
perspectiva. Corres contra tres camionetas que lleva la máquina, por pistas anchas
con **rampas** que te hacen volar un buen trecho, **rocas** que hay que rodear,
montículos, lomas y charcos que te frenan. En la pista aparecen **nitros** y bolsas de dinero: el primero que pasa se
los lleva. Las camionetas chocan entre sí y rebotan.

- **Mandos**: en un teléfono hay un **volante** (cuanto más lejos del centro pones
  el dedo, más gira) y dos botones grandes: el pedal de gas y el nitro. Con
  teclado, `←` `→` para girar, `↑` para acelerar, `↓` para frenar y la barra
  espaciadora para el nitro. También sirve un mando de juego. La pista se ve más
  grande con el teléfono en horizontal.
- **Taller**: con el premio de cada carrera mejoras llantas, amortiguadores,
  aceleración y velocidad, sin tope (cada nivel cuesta más), y compras más nitros.
  Las mejoras también se notan en cómo se mueve la camioneta: con mejores
  amortiguadores rebota menos al aterrizar y con mejores llantas se ladea menos en
  las curvas.
- **Mapa**: 24 carreras en cuatro regiones (desierto, bosque, nieve y volcán), con
  caminos que se bifurcan y un **jefe** al final de cada una. Ganar da 3 estrellas,
  llegar segundo 2 y tercero 1; con el cuarto puesto la carrera no cuenta. Las
  estrellas abren a los jefes y las regiones.

- **Sin fin**: un botón del mapa que arma una pista nueva en cada ronda. Los rivales
  mejoran más rápido que tu taller: el podio pasa de ronda y el cuarto puesto te
  devuelve a la primera (se guarda tu mejor ronda). Da premio, que crece con la
  ronda, pero no estrellas.

Cada carrera es la **misma para todos**: si la compartes, tu amigo corre esa misma
pista, y a ti compartirla te da **3 nitros** (una vez por carrera).

### Critters

[`critters.dotrino.com`](https://critters.dotrino.com/) · repo
[`dotrino-critters`](https://github.com/imdotrino/dotrino-critters)

Monstruos coleccionables que pelean solos. Tú armas la alineación, das a cada
criatura su papel (ataque, defensa o apoyo) y a quién apuntar primero; la batalla
se resuelve sola. Gana la estrategia, no los reflejos. Puedes **fusionar** para
evolucionar, reforzar o devolver una criatura, y la campaña no se acaba.

### Diamonds

[`diamonds.dotrino.com`](https://diamonds.dotrino.com/) · repo
[`dotrino-diamonds`](https://github.com/imdotrino/dotrino-diamonds)

Juego de combinar: intercambias gemas vecinas para alinear tres o más del mismo
color y encadenas combos en cascada. Sencillo, para un rato de espera.

### Trivia

[`trivia.dotrino.com`](https://trivia.dotrino.com/) · repo
[`dotrino-trivia`](https://github.com/imdotrino/dotrino-trivia)

Trivia que **tú armas**. Pegas tus preguntas en un archivo `JSON` (la app trae un
texto listo para que te lo genere una IA si no quieres escribirlas), eliges un
color del que sale toda la paleta, pones tu logo y tu fondo, y publicas un enlace
limpio para que jueguen. Hay modo concurso con puntaje, verdadero/falso y fichas
de estudio.
