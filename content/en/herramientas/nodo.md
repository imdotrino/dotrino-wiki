---
title: The node — help the Dotrino network from your computer
description: A program that passes messages between devices that cannot reach each other directly, so they don't have to go around through the server.
---

# The node

Repo `dotrino-node`.

When two devices cannot talk directly, what they send goes around through Dotrino's server. The
node is a program you run on your computer so those messages go through it instead.

- **It cannot read what passes through.** Each message is encrypted for whoever receives it.
- **It cannot pretend to be anyone.** The sender signs each message, and the receiver checks it.
- **It is not part of your account.** The node has its own key, stored encrypted in its folder.

## Running it

You need Node 22 or newer.

```sh
npm ci
node bin/cli.js info     # the node's key
node bin/cli.js serve    # keeps it running
```

## Status

It is just starting. The node already runs and passes messages, and apps find it on their own. If
a node stops delivering, apps stop using it and send through the server. A window to set it up
comes later.
