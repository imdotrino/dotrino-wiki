---
title: El túnel — abrir tu máquina al exterior sin abrir puertos
description: Expón un puerto o un servicio local en una dirección pública e inspecciona las peticiones en vivo.
---

# El túnel

[`r.dotrino.com`](https://r.dotrino.com/) · repo
[`dotrino-tunnel`](https://github.com/imdotrino/dotrino-tunnel)

El túnel deja que algo que corre en tu computadora sea alcanzable desde internet
**sin abrir puertos en el router** y sin contratar nada. Sirve para enseñarle a
alguien lo que estás haciendo, para que un servicio ajeno te avise de algo
(*webhooks*), o para que un bot te encuentre.

## Con un comando

Los paquetes `@dotrino/*` no están en npmjs: salen del registro de Dotrino. Díselo a npm una vez por máquina:

```bash
npm config set @dotrino:registry https://dotrino-deps.s3.amazonaws.com/npm/
```

```
npx @dotrino/tunnel 3000
```

Te devuelve una dirección `https://r.dotrino.com/<llave>/…` que apunta a tu puerto
local. **No necesitas bóveda**: la primera vez el túnel se crea su propia identidad, y
con ella se presenta.

Si después quieres que forme parte de tu cuenta, **emparéjalo con tu bóveda**:

```
npx @dotrino/tunnel enroll
```

Pegas la invitación de tu bóveda y escribes en ella el código que te enseña para
aprobarlo. **La dirección cambia**: el túnel entra a tu cuenta con una llave nueva,
porque cada llave pertenece a una sola cuenta.

> **La dirección es de ese túnel y de nadie más.** Sale de la llave del propio túnel, y
> solo él puede atenderla: nadie puede quedarse con tu dirección ni hacerse pasar por
> tu túnel. Quien tenga la dirección sí puede mandarle peticiones, así que compártela
> con cuidado y corta el túnel cuando dejes de necesitarlo.

**Cada túnel es un aparato.** Para tener otro, ponle otro nombre
(`npx @dotrino/tunnel 8080 --name api`). Si lo emparejas, aparece como un aparato más en
tu bóveda, y desde ahí lo quitas cuando quieras. `npx @dotrino/tunnel info` te dice cuál
es y si ya está en tu cuenta.

## Como librería

El paquete `@dotrino/tunnel` también se usa desde tu propio programa, para exponer
un manejador en vez de un puerto. Su README tiene la API.

## El probador

La página `r.dotrino.com` no es solo una presentación: es un **probador**. Puedes
ver en vivo las peticiones que llegan al túnel y responderlas a mano, que es la
forma rápida de entender qué te está mandando el servicio del otro lado. Ahí el
aparato es tu navegador: hace falta tener un perfil de Dotrino en él, y la dirección
sale de su llave.

Límites: **50 MB** por petición o respuesta. Si pasan 30 segundos sin que llegue nada, se corta.
