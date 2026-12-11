---
title: Terminal en tu computadora
description: La app de Dotrino Terminal para Linux, macOS y Windows. Cada ventana que abres se puede retomar desde el navegador de otro aparato tuyo.
---

# Terminal en tu computadora

Dotrino Terminal es también la terminal de tu propia computadora, en Linux, macOS y Windows. Se usa
como cualquier terminal, con una diferencia: **cada ventana que abres puedes retomarla desde
el navegador de otro aparato tuyo** (el teléfono, otra computadora), tal como la dejaste.
Para eso está [`terminal.dotrino.com`](https://terminal.dotrino.com/consoles).

Hay dos formas de usarla:

- **La app de escritorio**, con sus ventanas, su menú y sus perfiles. Es lo que explica esta
  página.
- **Dentro de la terminal que ya usas**: escribes `dotrino-terminal` y esa ventana pasa a ser
  una consola de Dotrino. Ver [Comandos](#comandos).

## Instalar

La app sola ya es una terminal normal. El programa de las consolas solo hace falta para usar
**perfiles**, que es lo que deja abrir tus ventanas desde otros aparatos.

**1. El programa de las consolas** (para los perfiles):

```
curl -fsSL https://install.dotrino.com/install.sh | sh -s -- @dotrino/terminal-agent
```

No pide permisos de administrador y, si no tienes Node, lo trae
([el instalador de Dotrino](/herramientas/instalar/)). Cuando termina, los perfiles,
«Enrolar…» y el panel de consolas de la app se activan solos.

Los paquetes `@dotrino/*` no están en npmjs: salen del registro de Dotrino. Díselo a npm una vez por máquina:

```bash
npm config set @dotrino:registry https://dotrino-deps.s3.amazonaws.com/npm/
```

En **Windows** ese instalador no sirve: con [Node](https://nodejs.org/) instalado, en PowerShell,
`npm install -g @dotrino/terminal-agent`. Las consolas son de PowerShell.

Otras dos formas de instalarlo, las dos con Node 22.12 o más reciente (o 20.19) ya puesto:

- Desde la propia app: **Herramientas → Instalar dotrino-terminal…** abre una ventana aparte que
  lo instala en el acto; el resultado se queda a la vista hasta que pulses Enter.
- A mano: `npm install -g @dotrino/terminal-agent`.

Cuando ya está instalado, la misma opción se llama **Actualizar dotrino-terminal…** y trae la
versión más nueva. El agente que ya estaba corriendo sigue con la versión anterior hasta que se
reinicia.

**Actualizar.** Al abrir, la app mira si hay versión nueva de `dotrino-terminal` o de la app.
Si la hay, te lo dice y eliges **Actualizar ahora** o **Después** (app 0.2.51 o más reciente).
También está en el menú **Herramientas → Actualizar dotrino-terminal y la app…**. Es una sola acción:
primero el programa de las consolas y, a continuación, la app, todo a la vista en la ventana.

- La firma de la app se comprueba antes de instalarla, sin instalar nada más (programa de las
  consolas 0.43.1 o más reciente; antes hacía falta GitHub CLI). Si no cuadra, la app no se
  instala, y lo dice.
- Si la instalaste con el `.deb` o el `.rpm`, pide tu contraseña de administrador.
- Al terminar, si la app cambió, aparece **Reiniciar la app**: se cierra y vuelve a abrir con
  la versión nueva, en las mismas consolas. Tus consolas no se cierran.
- El programa de las consolas que ya corría sigue con la versión anterior hasta que se reinicia.
  Después de lo anterior, la app te ofrece **Cerrar todas las terminales** para que arranque con
  la nueva (app 0.2.67 y programa de las consolas 0.45.0, o más recientes). Dice cuántas se
  cierran: las de las ventanas, las de tu editor y las que miran tus otros aparatos, con lo que
  esté corriendo en ellas. Las ventanas no se cierran: siguen con una consola nueva. Con
  **Después** todo sigue como estaba y lo vuelve a ofrecer al abrir la app.
- A mano: `dotrino-terminal updates` dice qué hay nuevo, `dotrino-terminal desktop update`
  actualiza la app, `dotrino-terminal agents` dice con qué versión corre cada perfil y
  `dotrino-terminal restart` lo reinicia (cierra sus consolas; pregunta antes).

**2. La app.** Bájala de la
[página de versiones](https://github.com/imdotrino/dotrino-terminal/releases/latest):

| Sistema | Archivo | Cómo se instala |
|---|---|---|
| Ubuntu, Debian | `dotrino-terminal-desktop_<versión>_amd64.deb` | `sudo apt install ./dotrino-terminal-desktop_*.deb` · aparece en el menú como «Dotrino Terminal» |
| Fedora, RHEL, openSUSE | `dotrino-terminal-desktop-<versión>-1.x86_64.rpm` | `sudo dnf install ./dotrino-terminal-desktop-*.x86_64.rpm` (en openSUSE: `sudo zypper install --allow-unsigned-rpm ./dotrino-terminal-desktop-*.x86_64.rpm`) · aparece en el menú como «Dotrino Terminal» |
| Otro Linux | `dotrino-terminal-desktop-<versión>-linux-x64.tar.gz` | descomprímelo y abre `dotrino-terminal-desktop` |
| macOS (Apple Silicon e Intel) | `dotrino-terminal-desktop-<versión>-macos-universal.zip` | descomprímelo y arrastra «Dotrino Terminal» a Aplicaciones |
| Windows 10 y 11 | `dotrino-terminal-desktop-<versión>-windows-x64.zip` | descomprímelo en una carpeta tuya (por ejemplo, `Documentos`) y abre `dotrino-terminal-desktop.exe` |

En macOS la app todavía no va firmada por Apple, así que la primera vez el sistema no la deja
abrir con doble clic. Ábrela con **clic derecho → Abrir** y confirma. Solo se hace una vez.

En Windows tampoco va firmada todavía: la primera vez sale «Windows protegió su PC». Pulsa **Más
información → Ejecutar de todas formas**. Para tenerla a mano, clic derecho sobre el `.exe` →
**Anclar a Inicio**. Si la dejas en una carpeta tuya, «Actualizar» la cambia sola por la nueva.

## Como terminal de tu escritorio (XFCE y Thunar)

En Linux con XFCE puedes hacer que Dotrino Terminal sea **tu terminal de siempre**:

1. Abre **Configuración → Aplicaciones preferidas → Utilidades**.
2. En **Emulador de terminal**, elige **Dotrino Terminal**.

Desde ese momento, **«Abrir terminal aquí»** en Thunar abre una ventana de Dotrino Terminal
**en esa carpeta**, con tu perfil. Lo mismo cualquier programa que pida «abrir en una
terminal».

Una ventana abre siempre en la carpeta desde la que se lanzó. Si esa carpeta ya no existe, la
ventana lo dice en vez de abrir en otra.

## Dentro de VS Code

La terminal del panel de VS Code también puede abrir consolas de Dotrino Terminal, para
retomarlas luego desde tu teléfono u otro aparato. Se configura con una orden:

```
dotrino-terminal vscode
```

Deja a Dotrino como terminal por defecto en VS Code, VS Code Insiders, VSCodium y Cursor, los
que tengas instalados. El resto de tu configuración queda como estaba. Las terminales que ya
tenías abiertas no cambian: abre una nueva.

Desde la app es lo mismo: **Herramientas → Usar en la terminal de VS Code** lo pone con el perfil de
esa ventana, y **Herramientas → Quitar de la terminal de VS Code** lo deshace.

- Para usar un perfil concreto: `dotrino-terminal vscode --name trabajo`.
- Para deshacerlo: `dotrino-terminal vscode --off`.
- Si actualizas o cambias de versión de Node, vuelve a correr la orden.

Si la misma consola está abierta en otra pantalla, la terminal de VS Code toma el tamaño en
cuanto tecleas en ella.

Cerrar la pestaña de la terminal **cierra su consola**, con lo que esté corriendo en ella
(programa de las consolas 0.43.2 o más reciente): VS Code no tiene panel de consolas para volver
a ella. Salir de VS Code cierra las de todas sus pestañas. En la app, en cambio, cerrar una
ventana deja su consola abierta.

## Con Claude Code

Claude Code puede mantener al día la tarjeta «de qué va» de la consola en la que corre: qué
está haciendo, qué terminó y qué espera. Se instala una vez por computadora:

- En la app: **Herramientas → Notas con Claude Code: instalar** (y **quitar** para deshacerlo).
- O con el comando `dotrino-terminal claude` (`--off` lo quita, `--status` dice si está puesto).

Hace falta el programa de las consolas 0.44.0 o más reciente y haber abierto Claude Code al menos
una vez. Vale para las sesiones nuevas; fuera de una consola de Dotrino Terminal no hace nada.
Tus notas personales no se tocan: Claude solo escribe la tarea y el título de la consola. En la
tarjeta, la **×** junto a tu nota la borra, igual que la de la tarea (app 0.2.69 o más reciente).

**Uso de red.** **Ayuda → Uso de red…** imprime, en la misma ventana, por dónde va cada
conexión con tus otros aparatos (directo, por TURN o por el proxy) y cuánto pasó por cada camino.
Es el mismo informe que el botón de red de las apps web (app 0.2.69 y programa de las consolas
0.46.0, o más recientes).

## Las ventanas

Abre la app y tienes una ventana con una consola. Arriba está el menú:

| Menú | Opción | Atajo (Linux) | Atajo (macOS) |
|---|---|---|---|
| Archivo | Nueva ventana | Ctrl+Shift+N | ⌘N |
| Archivo | Nueva ventana con consola nueva | Ctrl+Shift+T | ⌘T |
| Archivo | Cerrar ventana | Ctrl+Shift+W | ⌘W |
| Editar | Copiar | Ctrl+Shift+C | ⌘C |
| Editar | Pegar | Ctrl+Shift+V | ⌘V |
| Ver | Panel de consolas | Ctrl+Shift+B | ⌘B |
| Perfil | Sin perfil · la lista de perfiles · Renombrar · Poner o quitar la clave · Enrolar… | | |
| Herramientas | Reiniciar el agente… · Usar en la terminal de VS Code · Notas con Claude Code · Instalar dotrino-terminal… / Actualizar dotrino-terminal y la app… | | |
| Ayuda | Cómo se usa (esta página) · Uso de red… | | |

Una ventana nueva usa el mismo perfil que la ventana desde la que la abriste y **se engancha a una
consola que no esté abierta en ninguna ventana**, si la hay; si no, abre una nueva. Igual al
abrir la app. Para una consola nueva siempre: **Archivo → Nueva ventana con consola nueva**
(Ctrl+Shift+T).

**Cerrar la app no cierra ninguna consola**: siguen vivas y la próxima vez que la abras las
encuentras ahí.

### El panel de consolas

A la izquierda, cuando la ventana tiene perfil, sale **un botón por cada consola abierta** en ese
perfil, con su **número fijo**: si cierras la 1, la 2 sigue siendo la 2 y la próxima consola
nueva será la 1. Empieza **colapsado**: una franja estrecha con un número por consola (el título aparece al
pasar el ratón); **»** lo abre con los nombres y **«** lo vuelve a colapsar. Cada ventana tiene el
suyo. Abierto, enseña todas las consolas del perfil: las de esta ventana, las de tus otras ventanas y las que abriste desde otro aparato. Debajo
de cada una dice dónde está abierta, o si está suelta.

- **Clic en una consola**: la ventana pasa a ella al instante. La que tenías **no se cierra**: queda
  en la lista para volver.
- **Varias pantallas en la misma consola** (ventanas, el teléfono) ven lo mismo y escriben en lo
  mismo, a la vez. El **tamaño** lo tiene una sola: **la última en la que tecleaste** o, si nadie
  ha tecleado desde entonces, la última que se enganchó o lo eligió con ⤢. Las demás la ven a ese
  tamaño, con el resto de la ventana vacío. Esa pantalla se sigue al redimensionarla o girarla;
  dar foco a otra, o mover el ratón en ella, no lo cambia.
- **⤢ Usar el tamaño de esta pantalla.** Está en el panel, debajo de **+** (y en *Ver*), y actúa
  sobre **la consola que muestra esa ventana**. Cada computadora tiene el suyo bajo su **+**: está
  habilitado el de la computadora donde vive esa consola (app 0.2.65 o más reciente). Encendido se ve resaltado, y el panel desplegado
  dice de quién es el tamaño (*Tamaño de la 2: esta ventana (87×33) · elegido a propósito*). Si
  esa pantalla ya tenía el tamaño, no cambia nada a la vista: lo que cambia es que otra pantalla
  que llegue después ya no se lo quita. Teclear en otra pantalla sí se lo quita. La elección es **de la pantalla**: si pasas a otra consola
  y vuelves, la recupera. Mientras no está, manda la última que llegó. Se suelta pulsando ⤢ otra
  vez, cuando otra pantalla lo elige o cuando tecleas en otra.
- **+** abre una consola nueva en la ventana; **×** cierra esa consola (si era la de la ventana,
  la ventana pasa a otra, o queda sin consola si no hay ninguna).
- **Clic derecho sobre una consola** del panel (también colapsado): **Abrir aquí**, **Abrir en
  otra ventana** y **Cerrar consola**.
- **Ver → Panel de consolas** (Ctrl+Shift+B) lo esconde o lo muestra.
- Con un `dotrino-terminal` anterior a la 0.11 el panel sale deshabilitado y lo dice: actualízalo
  desde **Herramientas → Actualizar dotrino-terminal…**.

A la derecha, cuando hay historial, una **barra de desplazamiento** enseña dónde estás; se puede
arrastrar, y la rueda del ratón sube y baja de tres en tres líneas.

**Clic derecho** sobre la terminal: **Copiar** lo seleccionado y **Pegar**. Lo pegado queda en el
prompt y no se ejecuta hasta que pulses Enter, aunque traiga varias líneas (bash lo marca
resaltado hasta la siguiente tecla).

**Cerrar una ventana nunca cierra una consola.** La consola que mostraba sigue corriendo y
puedes volver a ella después, desde esta computadora o desde otro aparato. Una consola se cierra
con la **×** del panel, con **Cerrar consola**, o escribiendo `exit` en ella. (Una ventana «Sin
perfil» es la excepción: ahí no hay consola que guardar, y cerrarla termina lo que corría.)
En una consola de `dotrino-terminal`, **Ctrl+]** y **d** la suelta y cierra la ventana, y
**Ctrl+]** y **n** abre otra (soltando la actual).

**Dónde está abierta cada consola.** Un punto en la esquina de arriba a la derecha de una consola
del panel dice que está atendida en esta computadora: **verde** si está abierta en una ventana de
la app (esta u otra), **azul** si solo está en la terminal de VS Code (app 0.2.63 o más reciente).
Sin punto, no la está mostrando nadie aquí. Vale igual para las consolas de tus otras computadoras: el punto dice que una ventana
de **esta** computadora la muestra, no lo que tenga abierto la otra. Con clic derecho en una
consola del panel, de aquí o de otra computadora, puedes abrirla aquí, abrirla en otra ventana o
cerrarla. El punto **parpadea** cuando esa consola terminó y todavía no la has mirado; deja de parpadear en cuanto su ventana tiene el foco. En una consola que solo está en la terminal de VS Code el punto no parpadea.

**El aviso al terminar.** Al terminar, la consola solo pasa a verde. Si un minuto después nadie la ha atendido (ni mirado en su ventana), suena el trino de Dotrino, una vez aunque haya varias ventanas (app 0.2.61 o más reciente; antes sonaba al terminar). Suena en su versión baja; con la variable de entorno `DOTRINO_TERMINAL_RING=standard` o `high` al abrir la app suena más fuerte (app 0.2.60 o más reciente).

**Qué está haciendo cada consola.** En el panel, el número de una consola cambia de color:
**ámbar** si hay algo trabajando en ella y **verde** si terminó y todavía no la has mirado (el verde
se apaga al entrar a esa consola o al teclear en ella). Sirve para dejar un agente de IA trabajando
en una consola y seguir en otra. La regla es la misma para cualquier programa (Claude Code,
Codex, OpenCode, un comando): si el título o la pantalla de la consola cambian de seguido, está
trabajando; cuando llevan diez segundos sin cambiar, terminó. Ese tiempo se ajusta con la variable
`DOTRINO_TERMINAL_IDLE_SECONDS` al arrancar el agente: súbelo si usas comandos que pasan mucho rato
sin escribir nada.

**Y al revés: cerrar una consola nunca cierra la ventana.** Si se cierra la consola de una ventana
(con la **×**, escribiendo `exit` en ella, o desde **otra pantalla**: el teléfono, la web, el panel
de otra ventana), la ventana pasa a la primera consola que nadie tiene abierta; si
todas lo están, a la primera de ellas; y si no queda ninguna, la ventana **sigue abierta, sin
consola**, con su panel: el **+** abre una cuando quieras.

**Cuándo se crea una consola.** Solo con el **+**, o al abrir una ventana cuando no hay ninguna
consola sin abrir. Así no se acumulan consolas que nadie mira.

### Las consolas de tus otras computadoras

Debajo de las consolas de esta computadora, el panel enseña **tus otras computadoras que
están encendidas** con Dotrino Terminal, cada una con sus consolas. Salen solas: no hay nada
que configurar. Plegado, cada computadora es un botón con las dos primeras letras de su
nombre y, debajo, un número por consola.

- **Clic en una de sus consolas**: se abre en **esta misma ventana**, tal como estaba, igual
  que una consola de aquí (app 0.2.50 o más reciente). La que tenías queda suelta, no se cierra.
- **Nueva consola +** bajo el nombre (o el «+» bajo sus iniciales, con el panel plegado): abre una consola
  nueva en esa computadora, en esta ventana.
- **×** junto a una de sus consolas: la cierra.
- El panel no cambia: sigue enseñando las consolas de aquí y las de las otras, con la de la
  ventana marcada. Para volver, clic en una consola de aquí. El título de la ventana dice en
  qué computadora estás.
- Cerrar una consola de otra computadora o cambiarle el tamaño va por la red y puede tardar unos
  segundos: mientras, la ventana muestra abajo un aviso («Cerrando la consola…», «Aplicando el
  tamaño…») que se quita solo cuando la otra computadora lo confirma (app 0.2.66 o más reciente).
- Si esa computadora **pide su clave**, en el panel sale «pide su clave» y, debajo de su nombre,
  **Escribir la clave** (con el panel plegado, el botón «>» bajo sus iniciales). La ventana pasa a esa computadora y la
  clave se teclea en la terminal, donde dice «Clave de…»; no se ve mientras la escribes y se
  termina con Intro. Al entrar se abre una consola allí. Se recuerda
  mientras el programa de las consolas siga corriendo; no se guarda en el disco.

Hace falta que el perfil esté [enrolado](#enrolar-un-perfil) y la versión 0.38.0 del
programa de las consolas **en esta computadora** (las otras no necesitan actualizarse). Una
computadora apagada no sale.

**Si no ves tus otras computadoras**, el panel dice por qué debajo de tus consolas, en «Otras máquinas» (app 0.2.47 o más reciente): el perfil no está enlazado, `dotrino-terminal` es anterior a la 0.38.0, el programa de las consolas sigue corriendo la versión anterior, o no hay ninguna otra encendida. La orden `dotrino-terminal machines` dice lo mismo.

## Perfiles

**Cada ventana abre en un perfil**: el último que elegiste en el menú; si no, `default`; si no,
el primero enlazado. Una ventana nueva usa el perfil de la ventana desde la que la abriste.

**Sin perfil, la ventana es una terminal más**: tu shell de siempre, sin nada de Dotrino y sin
que nadie la vea desde fuera. Es lo que pasa cuando no tienes ningún perfil, o cuando falta el
programa de las consolas. El título de la ventana termina en «— sin perfil», para que se note.

Un perfil es una identidad de esta computadora para Dotrino Terminal. Cada uno puede estar
**enlazado a una cuenta** (a su bóveda) o ser **solo de esta computadora**:

- **Enlazado**: sus consolas se pueden abrir desde los aparatos de esa cuenta. En el menú sale
  con el código del aparato (por ejemplo `default · AB12-CD34`), el mismo que ves en
  `dotrino-vault members`.
- **Solo de esta computadora**: funciona igual, pero nadie entra desde fuera.

Puedes tener varios: uno para tu cuenta personal, otro para la del trabajo. **Cambiar de
perfil desde el menú (también a «Sin perfil») suelta la consola de esa ventana y pasa a una del otro** (una que nadie tenga
abierta; si no hay, una nueva). Lo que tenías en la consola anterior sigue corriendo en su perfil.

### Cambiarle el nombre a un perfil

El nombre de un perfil es solo tuyo, de esta computadora: no lo ve tu cuenta. Para cambiarlo,
**Perfil → Renombrar «…»…** te pide el nombre nuevo en la misma ventana, aparte de tu consola:
escríbelo y pulsa **Enter**. La ventana sigue, ya en el perfil con su nombre nuevo. Es el mismo aparato: no hace falta volver a enrolar.

Renombrarlo reinicia el programa de ese perfil, así que **se cierran sus consolas abiertas**.
Te dice cuántas son y te pregunta antes.

**Herramientas → Reiniciar el agente…** reinicia el programa de ese perfil cuando quieras (por
ejemplo, para que use una versión recién instalada). También **cierra sus consolas abiertas**:
te dice cuántas y te pregunta antes. En una terminal es `dotrino-terminal restart`.

## Enrolar un perfil

Enrolar es enlazar un perfil con tu bóveda, para que tus otros aparatos puedan abrir sus
consolas. Se hace una vez por perfil. Si no tienes la bóveda en otra computadora, mira
[un perfil con su propia bóveda](#un-perfil-con-su-propia-boveda-sin-otra-computadora).

1. En la app: **Perfil → Enrolar…**. La ventana pasa a pedirte los datos.
2. Escribe un **nombre** para el perfil (letras minúsculas, números y guiones: `casa`,
   `trabajo`). El primero se sugiere como `default`.
3. En la computadora de tu bóveda corre `dotrino-vault pair` y **pega la invitación** en la
   ventana.
4. La ventana te enseña un **código**. Apruébalo en la bóveda con
   `dotrino-vault approve <código>`.
5. Listo: la ventana pasa sola al perfil nuevo, ya enlazado.

Si cancelas o algo falla, la ventana vuelve al perfil que tenía. Si enrolas un perfil que ya
estaba en uso solo en esta computadora, sus consolas abiertas siguen vivas y pasan a verse
desde tus aparatos.

## Un perfil con su propia bóveda (sin otra computadora)

Desde la versión 0.67.0 un perfil puede ser **su propia bóveda**. No hace falta tener la bóveda
en otra computadora: el perfil guarda su llave aquí, cerrada con una contraseña, y desde aquí
dejas entrar a tu teléfono.

**1. Crear el perfil** (una vez):

```
dotrino-terminal link --own --name casa
```

Te pide una **contraseña de 12 caracteres o más**, dos veces. Guárdala: sin ella no puedes
añadir aparatos. El nombre que eliges (`casa`) es el que verán tus aparatos al entrar.

Un perfil que ya está enlazado con otra bóveda no se puede convertir: usa un nombre nuevo. Tus
otros perfiles no cambian.

**2. Dejar entrar al teléfono:**

```
dotrino-terminal pair --name casa
```

1. Te pide la contraseña del perfil.
2. Enseña un **código QR**. Escanéalo con la app Dotrino. Si el teléfono está cerca, también lo
   encuentra con **Descubrir**, por la red local o por Bluetooth.
3. El teléfono enseña un **código de 6 cifras**. Escríbelo en la terminal.
4. Listo: el teléfono ya ve esta computadora y abre sus consolas.

La invitación dura 5 minutos. Ctrl+C la cancela. La contraseña solo abre la llave mientras dura
la invitación: al terminar, la vuelve a cerrar.

**3. Que el perfil arranque solo al encender la computadora:**

```
dotrino-terminal service install --name casa
```

Sin esto, el perfil corre mientras la computadora está encendida y se apaga al reiniciarla.
`dotrino-terminal service status --name casa` dice si está instalado y `uninstall` lo quita.
Cada perfil tiene su propio servicio: para levantar otro, repite la orden con su nombre.

## Cuando alguien entra desde otro aparato

Si abres desde el teléfono una consola que tienes en una ventana de la computadora, **esa
ventana suena y lo dice en su título**. Las dos ven y escriben en la misma consola a la vez.
En `terminal.dotrino.com` esas consolas salen como «ventana abierta en la máquina».

## Comandos

Lo mismo sin la app, desde cualquier terminal:

```
dotrino-terminal                      # abre una consola en esta ventana, en la carpeta actual
dotrino-terminal --name trabajo       # en el perfil «trabajo»
dotrino-terminal ls                   # las consolas abiertas
dotrino-terminal attach <id>          # volver a una
dotrino-terminal kill <id>            # cerrar una
dotrino-terminal machines             # tus otras computadoras encendidas y sus consolas
dotrino-terminal --machine oficina    # abre una consola EN esa computadora (por su nombre o su id)
dotrino-terminal attach <id> --machine oficina   # volver a una de allí (ls y kill, igual)
dotrino-terminal run --machine oficina -- 'git status'   # corre una orden allí sin abrir consola: su salida y su código
dotrino-terminal profiles             # los perfiles de esta computadora
dotrino-terminal link                 # enrolar un perfil
dotrino-terminal link --own --name casa   # un perfil con su propia bóveda (contraseña)
dotrino-terminal pair --name casa     # dejar entrar a otro aparato en ese perfil (QR + código)
dotrino-terminal rename <perfil> <nuevo>   # cambiarle el nombre
dotrino-terminal vscode               # la terminal de VS Code abre consolas de aquí (--off lo deshace)
dotrino-terminal desktop update       # actualiza la app de escritorio (--check solo mira)
dotrino-terminal agents               # con qué versión corre el programa de las consolas en cada perfil
dotrino-terminal restart              # lo reinicia para usar la versión instalada (cierra sus consolas)
dotrino-terminal network              # por dónde va cada conexión con tus otros aparatos y cuánto pasó
dotrino-terminal service install      # el agente arranca solo al encender (uninstall lo quita; status lo dice)
dotrino-terminal service install --name casa   # lo mismo para un perfil concreto
```

Si el programa de las consolas no está corriendo, `dotrino-terminal` lo arranca solo.

## Si algo no funciona

- **«Enrolar…» en gris y la nota «Para usar perfiles, instala dotrino-terminal»** en el menú
  Perfil: falta el paso 1 de [Instalar](#instalar). Usa **Herramientas → Instalar dotrino-terminal…**.
  Sin él la app funciona igual, sin perfil.
- **La instalación dice EACCES**: tu npm instala en una carpeta del sistema. Usa
  [nvm](https://github.com/nvm-sh/nvm), o instálalo con `sudo` desde otra terminal.
- **«No encuentro npm»**: falta Node. Instala Node 22.12 o más reciente desde
  [nodejs.org](https://nodejs.org).
- **«Hay un agente corriendo que no acepta ventanas»**: tienes corriendo una versión anterior
  a la 0.6.0 (por ejemplo, como servicio). Detenla y vuelve a arrancarla con la nueva:
  `npx @dotrino/terminal-agent@latest`.
- **Un error en la ventana que no se cierra**: la app espera a que pulses una tecla, para que
  puedas leerlo. Pulsa cualquiera.

Para entrar a tus computadoras desde el navegador, ve [Terminal — tu computadora desde el
teléfono](/herramientas/terminal/).
