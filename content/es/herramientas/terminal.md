---
title: Terminal — tu computadora desde el teléfono
description: Abre una consola de tu propia máquina desde el navegador de otro aparato, cifrada de punta a punta.
---

# Terminal — tu computadora desde el teléfono

[`terminal.dotrino.com`](https://terminal.dotrino.com/) · repo
[`dotrino-terminal`](https://github.com/imdotrino/dotrino-terminal)

Terminal abre una consola **de tu propia computadora** desde el navegador de otro
aparato: el teléfono, una tablet, la laptop de la sala.

Entra **solo** un aparato que tú hayas enlazado, y todo lo que se escribe viaja
cifrado de punta a punta.

## Instalar

En la computadora a la que quieres entrar (Linux o macOS):

```
curl -fsSL https://install.dotrino.com/install.sh | sh -s -- @dotrino/terminal-agent
```

No pide permisos de administrador y, si no tienes Node, lo trae. Cuando termina, abre
una terminal nueva y arranca el agente con `dotrino-terminal-agent`. Qué más hace este
comando: [el instalador de Dotrino](/herramientas/instalar/).

**En Windows**, con [Node](https://nodejs.org/) instalado, en PowerShell:

Los paquetes `@dotrino/*` no están en npmjs: salen del registro de Dotrino. Díselo a npm una vez por máquina:

```bash
npm config set @dotrino:registry https://dotrino-deps.s3.amazonaws.com/npm/
```

```
npm install -g @dotrino/terminal-agent
dotrino-terminal-agent
```

Si PowerShell dice que «la ejecución de scripts está deshabilitada», usa `dotrino-terminal.cmd`
y `dotrino-terminal-agent.cmd`, que son los mismos comandos.

Las consolas que abras desde otro aparato son de **PowerShell**. En Windows está el agente,
no la app de escritorio.

## Qué hace falta

1. [La bóveda](/vault/instalacion/) instalada en alguna de tus computadoras. No tiene
   que ser la misma a la que quieres entrar.
2. El agente corriendo en la computadora a la que quieres entrar: `dotrino-terminal-agent`
   (lo dejó el comando de arriba). Si ya tienes Node, vale igual sin instalar nada:
   `npx @dotrino/terminal-agent`.

   La primera vez te pide **enlazarla** a tu bóveda: en la computadora de la bóveda
   corre `dotrino-vault pair`, pega la invitación en el agente y aprueba con
   `dotrino-vault approve <código>` el código que te muestra. Solo se hace una vez.

3. El aparato desde el que entras, [enlazado a tu bóveda](/vault/emparejar/).

## Cómo se entra

Abre [`terminal.dotrino.com/consoles`](https://terminal.dotrino.com/consoles) en el otro aparato. Tus computadoras con el agente
**encendido** aparecen solas en la lista, con el nombre que les pusiste al
aprobarlas: eliges una y ya estás dentro.

Si no aparece, lo más probable es que el agente no esté corriendo. Una computadora
apagada no sale en la lista hasta que el agente vuelve a arrancar.

## Que arranque sola al encender

Sin hacer nada, el agente arranca la primera vez que abres una ventana en esa computadora.
Para que arranque solo, sin que nadie se siente delante:

```bash
dotrino-terminal service install
```

- **Linux:** queda como un servicio de tu usuario, sin contraseña de administrador. Arranca al
  encender la máquina. Si el sistema no lo permite sin administrador, arranca al iniciar
  sesión, y la orden te dice qué correr para cambiarlo.
- **macOS:** arranca al iniciar sesión.
- **Windows:** arranca al iniciar sesión, sin ventana y sin contraseña de administrador.
- Con varios perfiles, cada uno tiene el suyo: `dotrino-terminal service install --name trabajo`.
- Si ya hay un agente corriendo no se toca, para no cerrar tus consolas: el servicio toma el
  relevo cuando ese termine o al próximo arranque.
- `dotrino-terminal service status` dice si está puesto y si está corriendo.
- `dotrino-terminal service uninstall` lo quita. Para el agente, así que cierra sus consolas;
  si hay alguna abierta, pregunta antes. El perfil y su enlace no se tocan.
- Si cambias de versión de Node, vuelve a correr `service install`.

## Cerrar el navegador no cierra la consola

Lo que dejes corriendo sigue corriendo: si recargas, cierras el navegador o se te va la
conexión, la consola sigue viva en tu computadora. Al volver, las pestañas se abren solas
(si solo recargaste) o la app te ofrece **retomar** las consolas que siguen abiertas, desde
este aparato o desde otro. Las ves tal como estaban.

Para cerrar una consola de verdad, pulsa la **×** de su pestaña. Si el agente se reinicia,
las consolas se pierden.

## Adjuntar una imagen

Para enseñarle una foto o una captura a lo que corre en la consola, pulsa el botón de la imagen
(arriba a la derecha de la consola) y elige una. También puedes pegarla o arrastrarla encima.
En las apps del teléfono es la tecla **Imagen**, en la fila de teclas sobre el teclado. En
Android también vale el botón de imágenes del propio teclado (su portapapeles, un GIF).

La imagen se envía cifrada a tu computadora, se guarda allí y su ubicación queda escrita en la
consola, lista para que la uses (Claude Code la muestra como `[Image #1]`). Las fotos grandes se reducen antes de salir del aparato. En tu
computadora se borran solas a los 7 días.

Si la computadora tiene una versión anterior de la terminal, la app te avisa de que hay que
actualizarla.

## Las ventanas de tu computadora

Dotrino Terminal también es la terminal de la propia computadora (Linux y macOS): cada ventana
que abres ahí la puedes retomar desde aquí. Cómo se instala la app, los perfiles y cómo se
enrola uno: [Terminal en tu computadora](/herramientas/terminal-escritorio/). En la lista,
esas consolas salen como «ventana abierta en la máquina».

## Más de un agente en la misma computadora

Cada agente tiene un **nombre** y su propio enlace. Si no le das ninguno se llama
`default`, y es lo normal. Para tener otro en la misma computadora, dale su nombre;
se enlaza una vez y aparece aparte en la lista:

```
npx @dotrino/terminal-agent --name casa
npx @dotrino/terminal-agent list      # los que hay en esta computadora
```

Lanzar dos veces el mismo agente no se puede: el segundo se para y te lo dice.

Los enlaces se guardan en `~/.dotrino/agent/terminal-agent/<nombre>/`. Ahí está la
llave de esa computadora: cuídala como una llave SSH.

## Ponerle una clave a una computadora

Por defecto, cualquier aparato de tu cuenta abre consolas en tu computadora. Si quieres
que además haya que escribir una clave (un PIN o una contraseña), se pone **en la propia
computadora**:

```bash
dotrino-terminal lock            # la pone o la cambia
dotrino-terminal lock --off      # la quita
dotrino-terminal lock --status   # dice si hay
```

En la app de escritorio está en el menú **Perfil → Poner o cambiar la clave… / Quitar la
clave**. Con varios perfiles, añade `--name <nombre>`.

- La clave es del perfil: todas sus consolas la comparten.
- La piden solo los otros aparatos (el teléfono, el navegador). Las ventanas de la propia
  computadora no.
- Vale al momento, sin reiniciar nada.
- El teléfono y el navegador la recuerdan mientras sigan abiertos; al cerrarlos, se olvida.
- Tras tres fallos seguidos hay que esperar, cada vez más. Es un freno de esa computadora,
  nada más.
- Y si un mismo aparato falla tres veces seguidas, **tu bóveda avisa a los aparatos que
  aprueban** (el teléfono, el navegador con avisos): ven quién fue y eligen **Bloquear** o
  **Ignorar**. Bloqueado, ese aparato deja de entrar en tu bóveda y en tus computadoras
  hasta que lo desbloquees en la bóveda (`dotrino-vault unblock <ID>`) o desde su consola
  de administración. No se borra de la cuenta: solo queda fuera.

Hace falta la versión 0.19.0 del agente (`npm install -g @dotrino/terminal-agent`) y la
0.8.9 de la app o de la web.

## La otra vía: este aparato es la bóveda

Si todavía no tienes bóveda instalada, la propia computadora puede hacer de
bóveda para esto: la app te muestra un **código QR y un código de emparejamiento**
que confirmas desde el otro aparato. Es el mismo patrón de todo el ecosistema —
[el aparato cumple el rol cuando no hay una pieza dedicada](/empezar/identidad/)—
y la bóveda instalada solo añade que siga disponible con la app cerrada.
