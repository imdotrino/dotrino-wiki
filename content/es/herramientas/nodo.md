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
npm ci
node bin/cli.js info     # la llave del nodo
node bin/cli.js serve    # lo deja corriendo
```

## Estado

Está empezando. El nodo ya corre y pasa mensajes, y las apps lo encuentran solas. Si un nodo deja
de entregar, las apps dejan de usarlo y mandan por el servidor. Más adelante llega una ventana para
configurarlo.
