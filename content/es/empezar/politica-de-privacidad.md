---
title: Política de privacidad
description: Qué queda registrado cuando usas Dotrino, por cuánto tiempo y quién más lo toca. Sin cuentas, sin cookies y sin rastreo.
---

# Política de privacidad

Última revisión: **9 de noviembre de 2026**.

Esta página dice **qué queda registrado, por cuánto tiempo y quién más lo toca**. Si lo que
buscas es el porqué, está en [Cómo se protege lo tuyo](/empezar/privacidad/).

## En corto

**No tienes una cuenta con nosotros.** Tu identidad es una llave que vive en tu aparato, no
una fila en nuestra base de datos. No hay contraseña que nos confíes, ni correo que nos des,
ni perfil tuyo que podamos perder — porque no lo tenemos.

De lo poco que sí queda registrado, casi todo es para dos cosas: contar visitas de forma
agregada y evitar que alguien tire los servidores.

## Lo que NO recogemos

- **No hay cuentas ni contraseñas nuestras.** Ni correo, ni teléfono, ni nombre.
- **No usamos cookies.** Ninguna, ni siquiera de sesión.
- **No cargamos código de terceros.** Nada de Google Analytics, Meta, Hotjar ni redes de
  publicidad. Ninguna app carga JavaScript de una empresa ajena. La única pieza ajena es el
  servicio de avisos de Google dentro de la app de Android, y solo para eso
  ([ver abajo](#las-apps-de-android)).
- **No vendemos ni cedemos nada**, y no hay publicidad. El proyecto no vive de eso.
- **No cruzamos lo que haces entre apps.** No hay con qué: no existe un identificador tuyo
  que llegue a nuestros servidores.

## Lo que sí queda registrado, y por cuánto

### Cuando visitas una página

Usamos un contador propio, alojado en nuestro servidor. **No guarda tu dirección IP** — no
hay ni un solo sitio donde se escriba. Guarda:

| Qué | Detalle |
|---|---|
| Tu país | solo el país |
| Qué página se vio y de dónde llegó el enlace | sin nada que te identifique |
| Navegador, sistema, tamaño de pantalla, idioma | agregado, para saber qué hay que soportar |

Para no contar dos veces a la misma persona el mismo día se usa un código temporal que se
calcula al vuelo y **cambia solo**; no se puede volver atrás desde él.

**Cuánto se guarda:** la visita suelta, **un día**. Después queda solo el número de visitas
por día, que no señala a nadie.

### Cuando tus apps se hablan entre sí

Los mensajes pasan por un servidor de reenvío. Ahí:

- **Tu dirección IP se cuenta durante 30 días**, y solo para distinguir un ataque de una
  persona usando la app. Pasado ese plazo se olvida. No se escribe en ningún registro.
- **Si el otro está desconectado, el mensaje espera hasta 24 horas** y luego se borra.
- Ese servidor ve **que dos llaves se hablan y cuándo**, aunque no pueda leer lo que va
  sellado. Eso es inevitable en cualquier sistema que entregue mensajes.

### Cuando nos escribes

El formulario de contacto se **reenvía por correo y no se guarda** en ningún servidor
nuestro. Lo que nos cuentes queda en ese correo.

### Las apps de Android

Esto vale para **Dotrino** (`com.dotrino.app`) e **Identidad Dotrino**
(`com.dotrino.identity`). **Terminal** tiene su apartado justo debajo.

**Identidad Dotrino no se conecta a internet.** Ni siquiera tiene permiso para hacerlo (desde
la versión 0.2.7; tampoco usa la cámara). Guarda tus llaves en la caja fuerte del propio
teléfono y tu perfil en el teléfono, y solo se lo presta a las apps de Dotrino firmadas por
nosotros. Nada de lo que guarda sale del aparato por ella.

**Dotrino** muestra las mismas páginas que la web, así que para ellas vale todo lo de arriba.
Además:

- **Avisos en el teléfono.** Para que la bóveda pueda avisarte de que tienes algo que
  aprobar, la app usa el servicio de avisos de Google (Firebase Cloud Messaging). Google le da
  al teléfono un **código de avisos**, y la app lo registra en nuestro servidor de reenvío
  junto a la llave pública de tu teléfono. El aviso de la bóveda **no lleva contenido**: solo
  dice «hay algo nuevo», y el pedido en sí lo trae la app después, por el camino de siempre.
  El código se guarda mientras siga sirviendo. Google ve que a ese teléfono le
  llegó un aviso, y cuándo. No usamos Firebase para nada más: ni estadísticas ni informes de
  errores.
- **Cámara.** Solo si tú la abres, para leer un código QR (por ejemplo, al emparejar el
  teléfono). La imagen se procesa en el teléfono y no se guarda ni se envía.
- **Tu perfil y tus cuentas** (nombre, datos de contacto si los pones, las bóvedas con las
  que emparejaste el teléfono) se guardan en el teléfono, dentro de Identidad Dotrino. Si
  eliges copiarlos a tu propia bóveda, viajan cifrados y nosotros no podemos leerlos.

**Google Play** también sabe que instalaste la app, como con cualquier app de su tienda. Eso
lo rige [la política de privacidad de Google](https://policies.google.com/privacy), no esta.

**Para borrarlo todo:** desinstala las dos apps. Tus llaves y tu perfil se borran con
Identidad Dotrino. El código de avisos deja de servir al desinstalar Dotrino, y nuestro servidor
lo borra la siguiente vez que intenta avisarte y Google responde que ya no existe.

### Terminal (Android)

**Terminal** (`com.dotrino.terminal`) abre consolas en **tus propias máquinas**, las que tienen
instalado el agente de Terminal. Lo que escribes y lo que muestra la consola viaja **cerrado
entre tu teléfono y tu máquina**: va directo cuando se puede, y si no, por nuestro servidor de
reenvío, que no puede leerlo. No guardamos nada de tus consolas.

- **Imágenes.** Solo la que tú eliges adjuntar. Viaja cerrada a tu máquina, igual que lo que
  escribes. No pasa por ningún servidor nuestro en claro y no se guarda en él.
- **Cámara.** Solo si tú la abres, para leer un código QR. La imagen se procesa en el teléfono
  y no se guarda ni se envía.
- **Huella o cara.** Solo si lo activas, para confirmar que eres tú. Lo comprueba el teléfono:
  la app recibe un sí o un no.
- **Tus llaves y tu perfil** viven en Identidad Dotrino, como en las demás apps.
- **Sin avisos, sin estadísticas y sin informes de errores.** Terminal no usa Firebase ni
  ningún otro servicio de terceros.

**Para borrarlo todo:** desinstala la app. Las consolas siguen en tus máquinas, que son tuyas:
se cierran desde ahí o al parar el agente.

### Notas (Android y iPhone)

**Notas** (`com.dotrino.notes`) guarda tus notas **cifradas en el propio teléfono**. Funciona sin
conexión y no necesita cuenta.

- **Si enlazas el teléfono a tu bóveda**, tus notas se copian a ella **cerradas**, por el camino
  de siempre (directo cuando se puede, y si no, por nuestro servidor de reenvío, que no puede
  leerlas). Si no lo enlazas, no salen del teléfono.
- **Cámara.** Solo si tú la abres, para leer el código de emparejar con la bóveda. La imagen se
  procesa en el teléfono y no se guarda ni se envía.
- **Tus llaves y tu perfil** viven en Identidad Dotrino (Android) o en el espacio que comparten
  las apps de Dotrino (iPhone), como en las demás apps.
- **Sin avisos, sin estadísticas y sin informes de errores.** Notas no usa Firebase ni ningún
  otro servicio de terceros.

**Para borrarlo todo:** borra las notas desde la app (el borrado llega también a tu bóveda y a
tus otros aparatos) y desinstálala.

### Cancionero (Android y iPhone)

**Cancionero** (`com.dotrino.songbook`) guarda tus canciones **cifradas en el propio teléfono**.
Funciona sin conexión y no necesita cuenta.

- **Buscar en la web.** Cuando buscas o abres una canción de Cifra Club, Ultimate Guitar o
  LaCuerda, **tu teléfono** descarga la página directamente de ese sitio, sin pasar por Dotrino.
  Ese sitio ve la visita como cualquier otra (tu dirección de internet), sin cookies tuyas.
- **Si enlazas el teléfono a tu bóveda**, tus canciones se copian a ella **cerradas**, por el
  camino de siempre (directo cuando se puede, y si no, por nuestro servidor de reenvío, que no
  puede leerlas). Si no lo enlazas, no salen del teléfono.
- **Cámara.** Solo si tú la abres, para leer el código de emparejar con la bóveda. La imagen se
  procesa en el teléfono y no se guarda ni se envía.
- **Tus llaves y tu perfil** viven en Identidad Dotrino (Android) o en el espacio que comparten
  las apps de Dotrino (iPhone), como en las demás apps.
- **Sin avisos, sin estadísticas y sin informes de errores.** Cancionero no usa Firebase ni
  ningún otro servicio de terceros.

**Para borrarlo todo:** borra las canciones desde la app (el borrado llega también a tu bóveda y
a tus otros aparatos) y desinstálala.

### Las apps de iPhone y iPad

Esto vale para **Dotrino** (`com.dotrino.app`) en la App Store. En iPhone y iPad no hay app de
identidad aparte: tus llaves y tu perfil los guarda la propia app.

**Dotrino** muestra las mismas páginas que la web, así que para ellas vale todo lo de arriba.
Además:

- **Avisos en el teléfono.** Para que la bóveda pueda avisarte de que tienes algo que
  aprobar, la app usa el servicio de avisos de Apple, que viene con el teléfono. Apple le da
  al teléfono un **código de avisos**, y la app lo registra en nuestro servidor de reenvío
  junto a la llave pública de tu teléfono. El aviso **no lleva contenido**: solo dice «hay
  algo nuevo», y el texto que ves lo arma el teléfono después de traer el pedido por el
  camino de siempre. El código se guarda mientras siga sirviendo. Apple ve que a ese teléfono
  le llegó un aviso, y cuándo.
- **Cámara.** Solo si tú la abres, para leer un código QR (por ejemplo, al emparejar el
  teléfono). La imagen se procesa en el teléfono y no se guarda ni se envía.
- **Face ID o Touch ID.** Solo si lo activas, para confirmar que eres tú antes de aprobar. Lo
  comprueba el teléfono: la app recibe un sí o un no, nunca tu cara ni tu huella.
- **Tus llaves** se crean en el chip de seguridad del teléfono y no salen de él. **Tu perfil
  y tus cuentas** (nombre, datos de contacto si los pones, las bóvedas con las que
  emparejaste el teléfono) se guardan en el teléfono, en un espacio que solo comparten las
  apps de Dotrino. Si eliges copiarlos a tu propia bóveda, viajan cifrados y nosotros no
  podemos leerlos.

**La App Store** también sabe que instalaste la app, como con cualquier app de su tienda. Eso
lo rige [la política de privacidad de Apple](https://www.apple.com/legal/privacy/), no esta.

**Para borrarlo todo:** quita cada cuenta desde la pestaña Pedidos (mantén pulsado su nombre)
y desinstala la app. El código de avisos deja de servir al desinstalarla, y nuestro servidor
lo borra la siguiente vez que intenta avisarte y Apple responde que ya no existe.

## Quién más toca algo

Un proveedor de servidores, una red de distribución, el alojamiento de las páginas, el
servicio que envía los correos del formulario y, en las apps del teléfono, Google o Apple
(la tienda y el servicio de avisos). Los nombramos, con lo que ve cada uno, en la
[lista completa](https://github.com/imdotrino/dotrino-vault/blob/main/docs/flujos-de-datos.md)
— está en el mismo documento técnico que usamos nosotros, sin versión resumida.

Lo que **ninguno** de ellos ve: lo que viaja después del `#` de un enlace, porque el
navegador no se lo manda a nadie.

## Lo que compartes tú

Cuando compartes algo, lo compartible viaja **después del `#`** de la dirección: esa parte
no llega a ningún servidor. No se guarda ni se puede buscar en Google.

**El límite honesto:** ninguna app cuida lo que su dueño decide mostrar. A partir de que
compartes, manda tu decisión y no el código.

## Tus derechos

Como no tenemos una cuenta tuya, **no hay nada que pedirnos que borremos**: lo tuyo está en
tu aparato y lo borras tú. Si aun así quieres preguntar algo sobre esta política, escribe a
**info@dotrino.com**.

Si encuentras un fallo de seguridad, hay un canal aparte:
[cómo reportarlo](https://github.com/imdotrino/.github/blob/main/SECURITY.md).

## Menores

Las apps no piden datos personales, así que no se recogen de nadie — tenga la edad que
tenga. Tampoco hay perfiles publicitarios ni contenido dirigido.

## Si esto cambia

Esta página lleva su fecha de revisión arriba y vive en un repositorio público: **cada cambio
queda en el historial**, con lo que decía antes. No hace falta que nos creas.

## Se puede comprobar

Todo el código es abierto (MIT) en [`imdotrino`](https://github.com/imdotrino). Lo que aquí
se afirma sobre qué se guarda está sacado de mirar el código y las bases de datos, no de una
promesa: el detalle técnico está en el
[mapa de flujos de datos](https://github.com/imdotrino/dotrino-vault/blob/main/docs/flujos-de-datos.md).
