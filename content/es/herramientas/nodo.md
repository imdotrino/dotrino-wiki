---
title: El nodo — ayuda a la red de Dotrino desde tu computadora
description: Un programa que pasa mensajes entre los aparatos que no consiguen hablarse directo, para que no tengan que dar la vuelta por el servidor.
---

# El nodo

Repo `dotrino-node`.

Cuando dos aparatos no consiguen hablarse directo, lo que se mandan da la vuelta por el servidor
de Dotrino. El nodo es un programa que corres en tu computadora para que esos mensajes pasen por
él en vez de por el servidor.

- **No puede leer lo que pasa.** Cada mensaje va cifrado para quien lo recibe.
- **No puede hacerse pasar por nadie.** Quien manda firma cada mensaje, y quien lo recibe lo comprueba.
- **No es parte de tu cuenta.** El nodo tiene su propia llave, guardada cifrada en su carpeta.

## Correrlo

Hace falta Node 22 o más nuevo.

```sh
npm i -g --@dotrino:registry=https://dotrino-deps.s3.amazonaws.com/npm/ @dotrino/node
dotrino-node serve    # lo deja corriendo
dotrino-node claim    # con el nodo corriendo: el enlace para decir «este nodo es mío»
```

Abre ese enlace con tu cuenta y pulsa «Sí, es mío». Las apps solo usan un nodo que tenga cuenta.

## Se actualiza solo

En Linux, el nodo mira una vez al día si hay una versión nueva, comprueba que la firmó Dotrino, la
prueba aparte y la instala. Para empezar a usarla se reinicia cuando no está pasando nada por él; eso
necesita que algo lo vuelva a levantar, como un servicio de tu usuario.

- `dotrino-node info` dice qué versión corre y si hay una nueva.
- `dotrino-node update --approval on` hace que espere tu permiso. Se lo das con
  `dotrino-node update --now`.
- En Windows todavía no se instala sola: te avisa, y repites la primera orden de arriba.

## Estado

Está empezando. El nodo ya corre y pasa mensajes, y las apps lo encuentran solas. Si un nodo deja
de entregar, las apps dejan de usarlo y mandan por el servidor. Más adelante llega una ventana para
configurarlo.
